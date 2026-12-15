# 7 HTTP and TLS: what happens once the connection is open

The earlier chapters got us to an open TCP connection on port 443. Now the conversation that runs on top of it.  

## HTTP

HTTP is a text protocol at heart. A request looks like this:  

```
GET /index.html HTTP/1.1
Host: example.com
User-Agent: curl/8.5.0
Accept: */*
```

And the response:  

```
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1256

<!doctype html>
...
```

Three things matter here.  

The first line carries the method, the path and the protocol version. The method is not decoration: GET should have no effect and POST may change something. A great many web bugs come from using GET for an operation that changes state, which lets any crawler or browser prefetch make the change without anyone intending it.  

The Host header is what picks the site you want when several sites share one address. Without it the server does not know which one you asked for.  

The status code tells you what happened: 200 success, 301 permanent move, 404 not found, 401 not authorised, 500 server error. Reading the code is the first step in any diagnosis.  

## TLS

TLS is the layer that protects the connection: encryption, integrity, and proof of who the server is. The handshake happens before any HTTP request, and the important steps are:  

- the client sends a Client Hello with the TLS versions it supports, the cipher suites, and the site name in the SNI extension
- the server answers with a Server Hello choosing version and cipher, then sends its certificate
- the client checks the certificate: signed by a trusted authority, name matches, dates valid
- both sides agree a session key and encryption starts

After those steps the HTTP request travels encrypted and cannot be read off the network.  

SNI deserves a pause. It is the name sent in the first message before encryption, because the server needs to know which certificate to send. That means the site you are visiting is normally visible to anyone watching the network unless ECH is in use, and ECH is not widespread yet. Every time I explain this someone is surprised, and it is why a VPN does not fully hide which sites you visit from the network you are on.  

## Wrong ideas

HTTPS hides everything. It hides the content, not everything. Someone watching the network sees the destination address, the site name in SNI, the size of the data and the timing. They do not see the path, the content or the headers.  

The padlock means the site is safe. The certificate proves you are talking to the site the certificate names, not that the site is honest or clean. Phishing sites get free certificates easily, and the padlock only means the connection is encrypted with whoever you think you reached.  

TLS runs on top of HTTP. The order is TCP first, then TLS, then HTTP inside it. That is why curl -v shows the connection line, then the handshake lines, then the request lines.  

## The lab

### Step 1: open a connection and show every stage

```
curl -sv https://example.com -o /dev/null
```

`-s` silent, `-v` verbose, `-o /dev/null` throws the content away. Real output, trimmed.  

```
*   Trying 172.66.147.243:443...
* Connected to example.com (172.66.147.243) port 443 (#0)
* ALPN, offering h2
* ALPN, offering http/1.1
* TLSv1.3 (OUT), TLS handshake, Client hello (1):
* TLSv1.3 (IN), TLS handshake, Server hello (2):
* TLSv1.3 (IN), TLS handshake, Encrypted Extensions (8):
* TLSv1.3 (IN), TLS handshake, Certificate (11):
```

Read it as stages in order. `Trying` then `Connected` is an address followed by a successful TCP connection on 443. `ALPN` is the agreement on the HTTP version, here `h2` meaning HTTP/2. Client hello then Server hello is each side greeting. `Certificate` is the certificate arriving.  

What this proves: HTTPS is not one layer. It is a TCP connection, then TLS, then HTTP inside it. A failure at a stage shows up at that stage's line, not at the end.  

What will differ on your machine: the TLS version, which can be 1.2 on older servers, the HTTP version in ALPN, and the address.  

### Step 2: show the certificate chain

```
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | head -20
```

`openssl s_client` opens a TLS connection by hand and `-servername` sets the SNI name the client asks for, which is what decides which certificate the server sends. The `echo |` closes the connection right after receiving, and `2>/dev/null` hides the noise on stderr.  

```
Certificate chain
 0 s:CN = example.com
   i:C = US, O = SSL Corporation, CN = Cloudflare TLS Issuing ECC CA 3
   a:PKEY: id-ecPublicKey, 256 (bit); sigalg: ecdsa-with-SHA256
   v:NotBefore: Nov 24 23:48:34 2026 GMT; NotAfter: Feb 22 23:53:08 2027 GMT
 1 s:C = US, O = SSL Corporation, CN = Cloudflare TLS Issuing ECC CA 3
   i:C = US, O = SSL Corporation, CN = SSL.com TLS Transit ECC CA R2
```

Line 0 is the site certificate and line 1 is the intermediate that signed it. `s` is subject, whose certificate it is, `i` is issuer, who signed it, and `v` is the validity window.  

What this proves: a certificate is not one thing, it is a chain. If an intermediate is missing on the server some clients fail even though the certificate itself is fine, and that is one of the most common deployment mistakes. Browsers sometimes fetch the missing intermediate themselves, so it works for you and fails for someone else and you spend a day wondering why.  

What will differ on your machine: the authority names and the dates. The shape is always the same.  

### Step 3: read the verification result

```
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | grep -E "Verify return code|subject=|issuer="
```

```
subject=CN = example.com
issuer=C = US, O = SSL Corporation, CN = Cloudflare TLS Issuing ECC CA 3
Verify return code: 0 (ok)
```

`Verify return code: 0` is success. Any other number is a problem and the message after it names it: expired, signed by an untrusted authority, or a name mismatch.  

What this proves: verification is a separate step from encryption. A connection can encrypt successfully while the certificate check fails at the same time.  

What will differ on your machine: you may get `20 (unable to get local issuer certificate)` if your trust store is incomplete, and that is a problem on your machine and not on the site.  

### Step 4: test a name that does not match the certificate

```
openssl s_client -connect example.com:443 -servername wrong.example.com </dev/null 2>&1 | grep -E "verify error|Verify return code"
```

`-servername` here asks the server for a certificate under a different name. The server may return its default certificate and the mismatch shows up.  

What this proves: the name asked for in SNI is what decides which certificate comes back, and verification compares the name against the certificate, not the other way round. That is the same mechanism that fails when you visit a site by raw address.  

What will differ on your machine: some servers refuse the connection outright for an unknown SNI, and then you get a close message instead of a verification error.  

## One note

If curl works in the terminal and the browser fails, the problem is usually in the browser: a proxy, a certificate installed wrong, or an old TLS version still enabled. The commands above give you the truth without a middleman, and they are the first thing to run when you suspect something is lying to you.  
