# 6 DNS: how a name becomes an address

You connect to `example.com` and packets do not understand names, only addresses. Turning one into the other is DNS.  

DNS is not one server, it is a distributed database. No machine on earth knows every name in the world. Responsibility is split: every domain has authoritative nameservers that are the final word on any question about it.  

## The trip a question makes

When your program asks for `example.com`:  

- the system reads `/etc/hosts` first, and if the name is there the whole thing ends without DNS
- it asks a local resolver, a service on your machine or on the network, usually listed in `/etc/resolv.conf`
- if the answer is not cached the resolver starts from the root servers, then the `.com` servers, then the server responsible for `example.com`
- the answer comes back to your program and is cached for the time set in the record's TTL

That trip is recursive resolution and the resolver doing it is a recursive resolver. Most people never see it because the resolver caches answers and replies immediately next time.  

The first step is the one that fools people most. `/etc/hosts` is read before DNS, so a wrong line there sends a site somewhere else while every DNS tool tells you the right answer, because they ask the servers and not that file. If dig says one thing and the browser does another, start there.  

## Record types

| Type | Meaning |
|---|---|
| A | IPv4 address |
| AAAA | IPv6 address |
| CNAME | an alias to another name |
| MX | the mail server for the domain |
| TXT | free text, used for verification and mail policy |
| NS | the nameservers responsible for the domain |
| SOA | administration data for the domain |

A name can have more than one A record and that is normal, not a fault: it means more than one address serves the same thing and the client picks one.  

## TTL

Every record has a TTL in seconds. A small TTL means changes spread quickly and the resolvers work harder. A large TTL means stability and less load, but a change takes a long time to reach everyone.  

That is the practical cause of a publishing mistake that repeats forever: you change your server address and assume everyone sees the new one immediately, while some resolvers hold the old one until the TTL expires. The fix is to lower the TTL a day before the change, not after it. Everyone who works with DNS says this and everyone forgets it the first time they publish.  

## Wrong ideas

DNS only turns names into addresses. DNS carries a lot more: where the mail for a domain goes, who is allowed to send mail as that domain, how others verify you own it, and where particular services live inside it. That is what makes DNS records raw material in any investigation.  

Flushing the cache fixes every DNS problem. Flushing it on your machine does not touch the resolver you use if it sits elsewhere, and it does not touch the domain's own servers. If the record itself is wrong nothing changes.  

If the site works from my machine it works for everyone. It may work for you because of an old cache, a different resolver, or because your internal domain returns a private address. That is why DNS is tested from more than one resolver.  

## The lab

### Step 1: ask for an IPv4 address with the detail

```
dig example.com A
```

`dig` is a DNS query tool. `example.com` is the name and `A` is the record type you want.  

Real output, trimmed to what matters.  

```
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 63697
;; flags: qr rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1

;; ANSWER SECTION:
example.com.		103	IN	A	172.66.147.243
example.com.		103	IN	A	104.20.23.154

;; Query time: 8 msec
;; SERVER: 172.21.0.1#53(172.21.0.1) (TCP)
```

Read the fields one at a time. `status: NOERROR` means the question succeeded, while NXDOMAIN means the name does not exist at all. `ANSWER: 2` means two addresses, both valid. `103` is the TTL left in seconds before the cache expires. `SERVER: 172.21.0.1#53` is the resolver that answered, and that is the most important field when troubleshooting.  

What this proves: the question reached a specific resolver and that resolver returned an A answer. Any problem after this is not DNS.  

What will differ on your machine: the addresses, the TTL and the server address. At home you will usually see `192.168.1.1#53` or `127.0.0.53#53` if systemd-resolved is running.  

### Step 2: ask for the short answer

```
dig +short example.com A
```

```
104.20.23.154
172.66.147.243
```

`+short` drops everything except the answer. Useful in scripts, but it hides the header you need when diagnosing.  

What this proves: same question, same answer, different presentation. What you lost is the ability to see status and server.  

What will differ on your machine: the order may change between runs, which is normal because the resolver returns addresses in an order that can vary.  

### Step 3: ask for a different record type

```
dig +noall +answer github.com MX
```

`+noall` hides every section and `+answer` shows the answer section only. Real result.  

```
github.com.		300	IN	MX	0 github-com.mail.protection.outlook.com.
```

The `0` is the preference, lowest tried first. A domain can have several MX records with different preferences.  

What this proves: DNS does not only serve website addresses. An MX record is completely independent of an A record and one can be healthy while the other is broken.  

What will differ on your machine: the mail server and the preference. Try a domain you actually use.  

### Step 4: use the simpler tool

```
host example.com
```

```
example.com has address 172.66.147.243
example.com has address 104.20.23.154
example.com has IPv6 address 2606:4700:10::ac42:93f3
example.com has IPv6 address 2606:4700:10::6814:179a
```

`host` is easier to read than dig and shows A and AAAA together without asking.  

What this proves: the domain has IPv4 and IPv6 addresses at the same time and the client picks based on its network.  

What will differ on your machine: the number of addresses. Some domains have IPv4 only.  

### Step 5: ask a different resolver and compare

```
dig @1.1.1.1 example.com A
```

The `@` sign picks the resolver you ask, bypassing your machine's settings. The result on my box matched step 1.  

What this proves: if the answer differs between your default resolver and 1.1.1.1, the problem is in the first one or in an old cache, not in the domain. That comparison is the first thing to do when DNS is suspect, and it separates your problem from the domain's problem.  

What will differ on your machine: your network may block direct queries to an outside resolver on port 53, in which case the command itself times out.  

## One thing that saves hours

Before you say DNS is broken, run `dig @1.1.1.1` and read `/etc/resolv.conf`. Those two tell you in three seconds whether the problem is on your side or the domain's. I have seen this more than once end at a single line somebody typed wrong in that file while everyone was digging through server configuration.  
