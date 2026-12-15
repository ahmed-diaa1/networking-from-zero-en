# 2 Addresses and masks: where the network ends and the machine begins

Most people learn subnetting as arithmetic and forget it within a week. It is not arithmetic. It is one question: which part of the address describes the network and which part describes the machine. Answer that and the numbers fall out on their own.  

An IPv4 address is 32 bits, usually written as four numbers between 0 and 255, each of them 8 bits. The address is split into two parts: one identifies the network, the other identifies the machine inside that network.  

Where the first ends and the second begins is set by the subnet mask.  

## How the mask works

The mask is 32 bits too: leading ones, trailing zeros. The number of one bits is the prefix length, written after the address like `192.168.1.50/24`. That means the first 24 bits are the network and the last 8 are the machine.  

A /24 mask means:  

- total addresses = 2^(32-24) = 256
- network address = the first one, where every machine bit is zero
- broadcast address = the last one, where every machine bit is one
- usable addresses = 256 - 2 = 254

The subtraction is not ceremony. The network and broadcast addresses are genuinely reserved and cannot sit on a machine, and the reason is in the next chapter when we get to ARP, because both are addresses with a special meaning at the link layer.  

## A worked example

Address `192.168.1.50/24`  

```
192.168.1.50      = 11000000.10101000.00000001.00110010
255.255.255.0     = 11111111.11111111.11111111.00000000
-----------------------------------------------------------
network (AND)     = 11000000.10101000.00000001.00000000 = 192.168.1.0
broadcast         = 11000000.10101000.00000001.11111111 = 192.168.1.255
```

Everything from 192.168.1.1 to 192.168.1.254 is on the same network. Anything outside needs a gateway.  

## A slightly harder one

Address `172.20.134.216/16`  

Here the first 16 bits are the network, the first two numbers: 172.20. What changes is the last 16 bits.  

```
network   = 172.20.0.0
broadcast = 172.20.255.255
range     = 172.20.0.1 to 172.20.255.254
usable hosts = 65534
```

That is the mask you saw in chapter one on `eth0`, `172.20.134.216/16`. This machine sits on a very wide network with more than 65 thousand addresses, all of them local to it, meaning none of them need a gateway. That is also why I say a /16 on a local network is usually a rushed choice: every new machine lands in the same enormous network and every broadcast reaches all of them. I have watched companies suffer with that for years because somebody picked /16 in a hurry.  

## Private ranges

A set of ranges is reserved for internal networks and never routed on the public internet.  

| CIDR | Range | Common use |
|---|---|---|
| 10.0.0.0/8 | 10.0.0.0 to 10.255.255.255 | Large company networks |
| 172.16.0.0/12 | 172.16.0.0 to 172.31.255.255 | Medium networks and clouds |
| 192.168.0.0/16 | 192.168.0.0 to 192.168.255.255 | Home networks |

These are called private addresses. A machine holding one cannot be reached directly from the internet because the address is not in the public routing tables. Chapter four covers how it gets out anyway.  

## Three things people get wrong

A private address is not safe because it is unroutable. Private only stops a direct inbound connection from outside. It does not stop the machine from being compromised, and it does not stop its services being exposed on the local network. Safety comes from controlling access, not from the kind of address. If private meant safe, nobody would ever have been breached from inside a corporate network.  

A /24 does not always mean 254 hosts. That is true for /24 only. A /25 gives 126, a /26 gives 62, a /30 gives two, and a /31 gives two with no network or broadcast address in some uses. The rule is 2^(32-prefix), minus two if the mask is shorter than /31.  

192.168.x.x does not mean one local network. Every /24 is its own network. 192.168.1.0/24 and 192.168.2.0/24 do not talk directly without a gateway even though the numbers look alike. What decides that is the mask, not the first two numbers.  

## The lab

### Step 1: read your address and mask

```
ip -br addr
```

`ip` is the network tool, `-br` is the brief view, `addr` shows addresses. Real output.  

```
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0             UP             172.20.134.216/16
```

Your address is `172.20.134.216` and your mask is `/16`. Write both on a piece of paper, because everything after this is arithmetic you do by hand and then check.  

### Step 2: work out the network and broadcast by hand

A /16 mask means the first 16 bits are the network, the first two numbers of the address: 172.20. The rest varies.  

```
network   = 172.20.0.0
broadcast = 172.20.255.255
first usable = 172.20.0.1
last usable  = 172.20.255.254
addresses = 65536, usable = 65534
```

How did we get there? Host bits are 32 - 16 = 16, and 2^16 is 65536 addresses. Subtract the network and broadcast addresses and 65534 remain.  

What this proves: the arithmetic is bit counting, not magic. All you need is 32 minus the prefix, then two to that power.  

What will differ on your machine: with a /24 mask the network would be 192.168.1.0, the broadcast 192.168.1.255, and the count 256. Change the arithmetic only, the method is the same.  

### Step 3: check your arithmetic with a command that does not guess

```
ip route
```

```
default via 172.20.0.1 dev eth0
172.20.0.0/16 dev eth0 proto kernel scope link src 172.20.134.216
```

The second line says the network the system knows directly is `172.20.0.0/16`. That matches your arithmetic. If it did not, your arithmetic would be the wrong one, not the system.  

What this proves: the local network is not a guess. The system knows it from the interface configuration (`proto kernel`) and shows it to you.  

What will differ on your machine: the network itself. On a home network you will see `192.168.1.0/24` for example.  

### Step 4: separate an address inside your network from one outside

```
ip route get 172.20.0.5
```

```
172.20.0.5 dev eth0 src 172.20.134.216 uid 1000
```

Look at what is missing: no `via`. That means the address is inside your own network, so the packet is delivered directly without a gateway. Now the other one.  

```
ip route get 8.8.8.8
```

```
8.8.8.8 via 172.20.0.1 dev eth0 src 172.20.134.216 uid 1000
```

Here `via 172.20.0.1` appears, because 8.8.8.8 is outside your network so the packet is handed to the gateway.  

What this proves: inside and outside are not a theoretical idea. They are a decision you can see in the output: a `via` or no `via`.  

What will differ on your machine: the addresses. Try an address in your own network and one outside it.  

### Step 5: compare your private address with the one the world sees

```
curl -s https://api.ipify.org
```

`curl` sends an HTTP request and `-s` suppresses the progress bar. The service `api.ipify.org` returns the address the request came from, as it saw it.  

The real result on my box.  

```
54.202.130.16
```

My interface address in step 1 was `172.20.134.216`. The two are completely different, and the reason is that the interface address is private and never leaves the network. The service saw the public address of the gateway after NAT.  

What this proves: your local address is not your identity on the internet. Any outside service sees a different one.  

What will differ on your machine: the public address. If you are on a VPN you will see the VPN address, which is a useful note for troubleshooting.  

## What I see in practice

Most of the tickets that say the network is down turn out to be a wrong mask. A machine set to /24 when it should be /25 believes half of its neighbours are local when they are not, tries to reach them directly without a gateway, and the packets go nowhere. The machine does not say my mask is wrong. It says no connection, and the difference between those two is the work.  
