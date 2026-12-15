# 1 Packets and layers: what actually happens when you open a site

The first person who explains networking to you usually draws seven layers on a whiteboard and tells you to memorise them. I am not going to do that, and I am not going to ask you to memorise anything. I have worked with networks for years and I have never once needed to recite the layers in a real situation. What you need is a picture in your head you can go back to when something breaks.  

The picture to throw away first is the one where the internet is a pipe between you and the server. There is no pipe. Your data is cut into small pieces called packets. Each piece travels on its own, may take a different path from the one next to it, may arrive out of order, and some of them get lost and are sent again.  

Send a two megabyte image and it does not travel as one block. It becomes hundreds or thousands of packets, each with a size limit, usually 1500 bytes on Ethernet, and that limit is called the MTU. The limit is practical: if one piece of a huge block is lost you resend the whole block, and with small packets you resend only the piece that went missing.  

## Layers, then

The network is split into layers. Each layer offers a service to the one above it and uses the one below. The model in actual use today is TCP/IP with four layers.  

| Layer | What it does | Examples |
|---|---|---|
| Application | What the program actually wants | HTTP, DNS, SSH |
| Transport | Delivers data between two specific programs | TCP, UDP |
| Internet | Connects two machines across different networks | IP |
| Link | Connects two machines on the same local network | Ethernet, Wi-Fi |

When data is sent, each layer puts its own header in front of it. That is encapsulation. An HTTP application produces the request text, TCP adds source and destination ports and a sequence number, IP adds source and destination addresses, and Ethernet adds MAC addresses. On receipt the reverse happens: each layer reads its own header, strips it, and passes the rest up.  

I like the envelope inside an envelope comparison. You write a page, put it in a small envelope, put that envelope in a bigger one with a street address, and drop the whole thing in a mail sack. The person handling the sack cannot see the page. The person reading the outer envelope cannot see inside the smaller one. Each of them only needs the part addressed to them.  

## The mistake I see every time

People assume the layers are programs running in order on the machine. They are not. The layers are agreements: rules that fix the shape and meaning of the headers. The kernel implements Transport and Internet, the application implements the top layer, and there is no layers program running in the middle.  

A second mistake costs more time: thinking a packet equals a message. A single message in something like HTTP can be hundreds of packets, can arrive scattered, and TCP is what puts them back in order before the application ever sees them. When a web response comes back truncated, do not start with lost packets. TCP does not allow that. The problem is somewhere else.  

## The lab

The lab is not a quiz you are hunting an answer for. It is steps you run one at a time and watch. Each step is written out: the command, what each part of it does, what you should see, and what that proves.  

### Step 1: show the interfaces and their addresses

```
ip -br addr
```

`ip` is the current tool for managing the network on Linux and it replaced the older `ifconfig`. The `-br` part is short for brief and gives one compact line per interface. The `addr` part means show the addresses.  

You should see something like this, and this is real output from a Linux box I ran it on.  

```
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0             UP             172.20.134.216/16
```

The first line is `lo`, the loopback interface, a virtual interface inside the machine itself with the address 127.0.0.1. Anything sent there never leaves the machine. Its state reads UNKNOWN, which is normal for it and not an error. Plenty of people start chasing a fault there that does not exist.  

The second line is `eth0`, the real network interface, state `UP` meaning it is working, address 172.20.134.216 with a /16 mask.  

What this proves: a machine has more than one interface, each has its own address, and loopback is always present even with the network cable out.  

What will differ on your machine: the interface name may be `eth0`, `enp0s3` or `wlan0`, the address will be different, and you may have more interfaces. The shape is what matters: a name, a state, an address and mask.  

### Step 2: show the routing table

```
ip route
```

`route` here is part of the same command and means show the routing table, the list of paths this machine knows.  

```
default via 172.20.0.1 dev eth0
172.20.0.0/16 dev eth0 proto kernel scope link src 172.20.134.216
```

The first line: `default` means anything I have no more specific route for. `via 172.20.0.1` means the packet is handed to that address, the gateway. `dev eth0` means it leaves through that interface.  

The second line: the network 172.20.0.0/16 is known directly on `eth0`, so any address inside it is sent without a gateway. `proto kernel` means the system added this line itself from the interface configuration, and `scope link` means the destination is on the same local link.  

What this proves: this machine has two paths only, a direct one to its own network and a default one for everything else.  

What will differ on your machine: the number of lines and their contents. You may see extra lines for virtual networks or a VPN, and you may have no `default` at all if you are not connected to anything.  

### Step 3: ask the system where a specific address goes

```
ip route get 1.1.1.1
```

`get` means tell me which path will be used for this exact address, instead of printing the whole table and leaving the arithmetic to me.  

```
1.1.1.1 via 172.20.0.1 dev eth0 src 172.20.134.216 uid 1000
```

Read it as one sentence: a packet to 1.1.1.1 goes via 172.20.0.1, leaves through `eth0`, and the source address written into it is 172.20.134.216. The `uid 1000` part means the question came from the user with id 1000, your normal user.  

What this proves: the system does not guess. It settles on one specific path per destination, and this command is the fastest way to see that decision before you start troubleshooting.  

What will differ on your machine: the source address and the gateway. On a home network you will see something like `via 192.168.1.1 dev wlan0 src 192.168.1.42`.  

### Step 4: open a connection and watch the first thing that happens

```
curl -sv https://example.com -o /dev/null
```

`curl` sends HTTP requests. `-s` means silent, no progress bar. `-v` means verbose, show the details. `-o /dev/null` means throw the response away, because we want the connection detail and not the page.  

The first two lines of the real output.  

```
*   Trying 172.66.147.243:443...
* Connected to example.com (172.66.147.243) port 443 (#0)
```

The first line means `curl` turned the name into an address and started a connection attempt. The second means the connection actually succeeded on port 443. Every line after it is TLS, a layer above that runs on a connection which already exists.  

What this proves: before any conversation about the site, there is a name turned into an address and then a TCP connection. A problem in either of those shows up here before anything else.  

What will differ on your machine: the address, the TLS version and the number of certificate lines. On a network that blocks 443 you will stop at the first line with a timeout instead of `Connected`.  

### Step 5: join what you just saw

Go back to step 3 and run `ip route get 172.66.147.243`. You will find that the address from step 4 has a path through the same gateway. That is the connection to make: the address `curl` asked for and the path the system chose are one thing, and you have now seen both with your own eyes in two commands.  

## One last thing

If you forget every layer by tomorrow, I do not mind. What I care about is that when you find something stuck you know how to ask: is this the name, the address, the connection, or the conversation on top of the connection. The next chapters answer those questions one at a time, and the last one puts them in a ladder.  
