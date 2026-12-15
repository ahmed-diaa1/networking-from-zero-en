# 4 Routing and NAT: how a private address reaches the world

Chapter two showed two addresses on the same machine: the interface address `172.20.134.216` and a different public address when you asked a service outside. The gap between them is this chapter, and it explains the thing people trip over most: why my machine is not on the internet.  

## The routing table

Every machine decides a packet's fate from its routing table. The rule is longest prefix match: when looking for a path, the system picks the most specific network that contains the destination. Not the first line and not the last, the most specific.  

In a table like this:  

```
default via 172.20.0.1 dev eth0
172.20.0.0/16 dev eth0 proto kernel scope link src 172.20.134.216
```

A destination of 172.20.5.9 sits inside 172.20.0.0/16, the second line is more specific, so it goes straight out of eth0 without a gateway. 8.8.8.8 is not inside any specific network, so `default` is used.  

`default` is shorthand for 0.0.0.0/0, everything in the world. It is the least specific route and it is only used when nothing else fits.  

## TTL

Every IP packet carries a TTL field starting at something like 64 or 128 and dropping by one at every router it crosses. At zero the packet is dropped and the sender is notified. The original purpose was to stop packets circling forever if the routing went wrong.  

In practice the difference between the original TTL and the one that reached you tells you how many routers are in the path. That is the idea behind traceroute: send packets with small TTL values and collect a reply from each router in order.  

## NAT

Your private address is not routable on the internet, so how do your packets reach a site outside?  

The router or gateway does address translation, NAT, and more precisely PAT or masquerading. When a packet leaves your machine:  

- it carries source address 172.20.134.216 and a source port, say 51234
- the gateway replaces the source address with its own public one and the source port with a port it picks, say 40001, and keeps a table entry: 40001 maps to 172.20.134.216:51234
- the reply comes back to the public address on port 40001, the gateway reads the table, rewrites the destination back to 172.20.134.216:51234 and delivers it to you

That is why twenty machines can share one public address. The port tells them apart, not the address.  

## NAT is not protection, and people get upset when I say it

This is the most repeated error in networking, and it comes up in every interview and every argument on a forum. NAT is not a firewall. It is address translation, invented to work around the shortage of IPv4 addresses, not for safety. Its side effect is that a direct inbound connection is impossible, which looks like protection but is not. It inspects nothing, it does not stop malicious traffic leaving from inside, and it protects you from nothing if the gateway itself is compromised.  

The people who object ask why their machine never gets attacked from outside. Because there is no address to route to, and that means not present, not protected. The difference shows the first time something inside opens a connection out, or the first time you set up port forwarding and find yourself exposed to the whole internet with no filter at all.  

There is a related belief: once IPv6 takes over every machine will be exposed. IPv6 does give every machine a routable address, but that does not mean every machine is open. The firewall decides. The idea that NAT was the protection collapses here, because safety lives in filtering and not in translation.  

## The lab

### Step 1: read the whole routing table

```
ip route
```

Real output.  

```
default via 172.20.0.1 dev eth0
172.20.0.0/16 dev eth0 proto kernel scope link src 172.20.134.216
```

Two lines only: a default route and a direct route to your own network. Every packet leaving your machine follows one of them.  

What this proves: the machine does not know about the internet. It knows routes. The default route is what makes everything else possible.  

What will differ on your machine: you may see lines for Docker networks, a VPN or IPv6. The shape is the same: a network and where it goes.  

### Step 2: ask where two different addresses go

```
ip route get 172.20.0.5
ip route get 1.1.1.1
```

Real output for the second one.  

```
1.1.1.1 via 172.20.0.1 dev eth0 src 172.20.134.216 uid 1000
```

The first gives a line with no `via` because the address is inside your network. The second has `via` because it is outside.  

What this proves: the routing decision is made per destination, and the rule is longest prefix match. The most specific network containing the destination wins.  

What will differ on your machine: the addresses. Try one inside your network and one outside.  

### Step 3: compare your local address with the public one

```
ip -br addr
curl -s https://api.ipify.org
```

The first shows your interface address, the second asks an outside service what it sees.  

The real result on my box: the interface is `172.20.134.216` and the world sees `54.202.130.16`.  

What this proves: translation happens on the way out. Your private address never appears outside, and what appears is the gateway's public address.  

What will differ on your machine: both addresses. If you sit behind carrier grade NAT at your provider you will see a public address shared with other subscribers, which is a very common reason a service on your machine cannot be reached from outside no matter what forwarding you set up.  

### Step 4: watch connections while they happen

```
curl -s https://example.com -o /dev/null &
ss -tan | head
```

The `&` runs the command in the background, so your prompt returns immediately and you can run the second command while the connection is open or just closed.  

Real output from the box.  

```
State     Recv-Q Send-Q  Local Address:Port        Peer Address:Port
LISTEN    0      4096              *:8080                   *:*
ESTAB     0      0   [::ffff:172.20.134.216]:8080 [::ffff:172.20.0.1]:50988
TIME-WAIT 0      0   [::ffff:172.20.134.216]:8080 [::ffff:172.20.0.1]:50972
```

The `ESTAB` line is an open connection and `TIME-WAIT` is one that closed recently. The local column is your address and port, the peer column is the other side.  

What this proves: every connection has a local port and a remote port. The service port, 443 for example, is fixed on the other side, and your port is picked from the ephemeral range. That is what lets NAT tell several machines apart behind one address: the port is the difference.  

What will differ on your machine: the numbers and the states. If the connection is fast you may not catch `ESTAB` and see only `TIME-WAIT`, which is normal.  

### Step 5: count the hops if the tool is there

```
traceroute example.com
```

`traceroute` sends packets with increasing TTL values and collects the address of each router on the path. The first line should be your gateway, which ties this chapter back to the routing table.  

If the tool is not installed, install it from your package manager: `sudo apt install traceroute` on Debian and Ubuntu. Some networks drop the TTL exceeded replies, so you see stars instead of addresses, and that means filtering, not a fault on your machine. I did not run this in my environment, so I have no real output to show you and I am not going to invent one.  

What this proves: the path is not one hop, and the hop count and the timings are real information about the network between you and the destination.  

## One practical thing

If you have a service at home and you want it reachable from outside, the answer is not NAT, it is port forwarding plus a filter. On a connection behind carrier grade NAT it usually will not work at all, and that is when people reach for a VPN or a tunnel. That is not this chapter, but know that the wall you hit is called NAT and the fix always sits above it, not inside it.  
