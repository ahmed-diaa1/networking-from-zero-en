# 8 Troubleshooting: from the bottom up

Everything so far pays off in one moment: when something stops working. The trouble is that people start at the top, restart the program, change DNS settings, try another network, and an hour later find the cable was never in. I have done that myself more times than I will admit.  

The method that works is the reverse. Start at the bottom, and each step settles a whole layer.  

## The ladder

Is the interface up?  

```
ip -br addr
```

If the interface is DOWN or has no address, nothing after this matters. The problem is the link or DHCP.  

Is there a route?  

```
ip route
```

Without a default route nothing leaves the local network. If it is there, check the gateway:  

```
ip route get 1.1.1.1
```

Is the neighbour answering?  

```
ip neigh
```

If the gateway is FAILED or missing, the problem is at the link layer: a cable, Wi-Fi, a switch, or a wrong address.  

Is DNS working?  

```
dig +short example.com
```

An address back means this layer is fine. If it fails, try another resolver:  

```
dig @1.1.1.1 example.com
```

Success on the second and failure on the first means your problem is the local resolver or `/etc/resolv.conf`, not the network.  

Is the port open?  

```
nc -vz example.com 443
```

Success means the path to the service is fine and something is listening. Failure means filtering on the way or a service that is not running. Note that nc tests TCP, and testing UDP needs `-u` and often gives no clear answer because UDP has no connection.  

Is the application working?  

```
curl -sv https://example.com -o /dev/null
```

This is where the detail appears: did the connection work and TLS fail, did the request go and a 500 come back, was the response empty. Each of those points somewhere different.  

## A full worked diagnosis

Suppose `curl https://example.com` is failing. Down the ladder.  

```
ip -br addr
```

The interface `eth0` is UP with an address. Layer one is fine.  

```
ip route
```

There is a `default via 172.20.0.1`. Layer three is fine.  

```
ip neigh
```

```
172.20.0.1 dev eth0 lladdr de:ad:be:ef:ba:be REACHABLE
```

The gateway answers. Layer two is fine.  

```
dig +short example.com
```

```
104.20.23.154
172.66.147.243
```

DNS works. The first three possibilities are gone.  

```
nc -vz example.com 443
```

```
Connection to example.com (104.20.23.154) 443 port [tcp/https] succeeded!
```

The port is open. Only the application layer is left, and that is where to look now. That is what the method gives you: after four commands you know the problem is not the network, and you stop poking at it.  

## Wrong ideas

The problem is always DNS. DNS is the usual suspect because it appears in every request, but replacing it with a guess wastes time. The fourth step in the ladder is what proves or disproves it, not instinct.  

Restarting fixes it. It may, but it destroys the evidence. Write down what you saw before the restart or the problem comes back with no explanation.  

The fault is on the server, not here. Sometimes true, but you cannot prove it until you have excluded your own layers. The ladder is what makes that exclusion possible.  

## The lab

This lab is a full diagnosis in order, step by step, against a site that works. The point is to watch each command settle a layer so the method becomes habit rather than theory.  

### Step 1: is the interface up

```
ip -br addr
```

`ip` is the network tool, `-br` the brief view, `addr` the addresses. Real output.  

```
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0             UP             172.20.134.216/16
```

You want `UP` on your main interface and an address after it. DOWN or no address means stop here, everything after is meaningless.  

What this proves: layer one is fine and the machine has an address.  

What will differ on your machine: the interface name and the address. On Wi-Fi you will see `wlan0`.  

### Step 2: is there a route out

```
ip route
```

```
default via 172.20.0.1 dev eth0
172.20.0.0/16 dev eth0 proto kernel scope link src 172.20.134.216
```

A `default` line is what you want. Without it the machine does not know where to send anything outside its own network, and the problem is configuration, not the site.  

What this proves: layer three, routing, is fine.  

### Step 3: is the neighbour answering

```
ip neigh
```

```
172.20.0.1 dev eth0 lladdr de:ad:be:ef:ba:be REACHABLE
```

You want the gateway REACHABLE. FAILED means the problem is at the link layer: cable, Wi-Fi, switch.  

What this proves: the first hop answers, so the local network works.  

What will differ on your machine: the neighbour address and the MAC.  

### Step 4: is DNS working

```
dig +short example.com
```

```
104.20.23.154
172.66.147.243
```

Addresses mean DNS works. Nothing means a DNS problem, and that is when you run the next one:  

```
dig @1.1.1.1 example.com A
```

If the second succeeds and the first fails, the problem is your local resolver or `/etc/resolv.conf`, not the network.  

What this proves: layer six is healthy or broken, and comparing resolvers tells you where exactly.  

### Step 5: is the port open

```
nc -vz example.com 443
```

```
Connection to example.com (104.20.23.154) 443 port [tcp/https] succeeded!
```

`-v` tells you what happens and `-z` probes without sending data. Succeeded means the path to the service is fine.  

Connection refused means you reached the machine and nothing is listening. A timeout means packets are dropped on the way, usually a firewall.  

What this proves: layer four is fine and the application is what is left.  

### Step 6: is the application working

```
curl -sv https://example.com -o /dev/null
```

The full detail appears here. Look for `Connected`, and if it is missing the problem is in the layers below and not HTTP. Look for the verification result in the TLS output, and if it failed the certificate is the problem. Look at the status code: 200 success, 404 wrong path, 500 the server is wrong.  

What this proves: when you get here with the earlier steps green, the problem is the application or the request itself, not the network.  

### Step 7: test a failure on purpose

```
dig nonexistent.example.com A
```

```
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN
```

Real output from the box. The difference between NOERROR and NXDOMAIN is the difference between the name exists but has no such record and the name does not exist at all.  

What this proves: you now know what real failure looks like, not what you expected failure to look like. That is what separates diagnosis from guessing.  

### Step 8: write your own sheet

Write a file with two columns: the command and what it proves. That file is what you use next time, not this chapter. Commands get forgotten, the order is what stays.  

## The last thing

If you take one thing from this chapter, take this: do not start at the top. Every time you start at the top you waste effort on a healthy layer, and every time you start at the bottom you settle a layer with one command. And if you forget every command, remember the order: interface, route, neighbour, name, port, application. That is the whole of it.  
