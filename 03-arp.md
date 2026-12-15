# 3 ARP: how a machine finds the hardware address of its neighbour

You have an IP address for the other side, but the network card does not understand IP addresses. The layer that actually moves frames on the wire or through the air needs a different address: the MAC address, six bytes written like `a4:5e:60:1b:22:9c`, usually burned into the interface at the factory.  

So how does a machine get the MAC address of the address it wants?  

The answer is simple enough to be annoying the first time you hear it: it asks everyone. It sends a broadcast frame to every machine on the local network saying who owns 192.168.1.20, tell 192.168.1.50. The owner answers with its own frame, the asker learns the MAC and keeps it in a temporary table. That protocol is ARP.  

## The part that confuses people

ARP only works inside the local network. When you send to an address outside your network you never ask ARP about the final destination. You send the packet to the gateway and you ask ARP for the gateway's MAC. The gateway carries on from there.  

So a packet to 8.8.8.8 carries 8.8.8.8 as its destination IP, but the destination MAC on the frame is the router's MAC. The IP destination does not change along the way. The MAC changes at every hop.  

I explain it as an envelope and a hand. The IP address is written on the envelope and stays on it. The MAC is the hand that takes the envelope from you and passes it to the next person, and every person passes it with a different hand.  

## The ARP table

Every machine keeps a temporary table mapping IP to MAC, with a short lifetime measured in minutes. After that it asks again. The short lifetime is because machines move and change, and a table that never expired would send frames to a MAC whose owner left.  

## Three wrong ideas

ARP works across the internet. It does not. ARP is built on broadcast and broadcast does not cross routers. It is a local network protocol. No machine on the internet knows your MAC and none of them needs to.  

A MAC address is a stable identity you can rely on. It is easy to change on most systems and any filter built on it is easy to fool. I have watched machines change theirs in minutes and walk past allow lists.  

ARP is safe because it is local. The opposite is true. Because there is no authentication in it, any machine on the network can announce that it owns an address and receive the traffic. That is ARP spoofing and it is the base of man in the middle attacks on local networks. The defence sits on the switch, with something like Dynamic ARP Inspection, or in encryption at higher layers.  

One thing about this that irritates me: people learn ARP spoofing as a lab trick and never connect it to the real symptom. If you share a network with someone doing it you will see the connection drop and come back, odd speeds, and sometimes certificate errors. The first thing to look at is the neighbour table: a gateway with more than one MAC, or a MAC that keeps changing.  

## The lab

### Step 1: show the neighbour table before anything

```
ip neigh
```

`neigh` is short for neighbour. It shows the ARP table: which IP maps to which MAC, on which interface.  

You may find it completely empty if you have not talked to anything for a while, and that is normal. The table is temporary and built on demand.  

### Step 2: force the machine to talk outside

```
curl -s https://example.com -o /dev/null
```

`curl` opens an HTTPS connection, `-s` keeps it quiet and `-o /dev/null` throws the content away. The point is not the site, it is forcing the machine to send a packet out.  

### Step 3: show the table after the connection

```
ip neigh
```

```
172.20.0.1 dev eth0 lladdr de:ad:be:ef:ba:be REACHABLE
```

Read the fields. `172.20.0.1` is the neighbour, the gateway on this machine. `dev eth0` is the interface it will be handed over on. `lladdr de:ad:be:ef:ba:be` is the MAC the machine learned, and that value comes from a test environment so yours will be completely different. `REACHABLE` means the neighbour answered recently and the entry is valid.  

What this proves: the only address in the table is the gateway, not the site you visited. That shows ARP happened with the first hop only and the rest of the path has nothing to do with MAC addresses.  

What will differ on your machine: the neighbour address and the MAC. On a home network you will see `192.168.1.1` and a different MAC.  

### Step 4: look at the states of the table

```
ip neigh show 172.20.0.1
```

`show` asks for one neighbour. The states you will see are `REACHABLE`, meaning valid and recently confirmed, `STALE`, meaning present but not confirmed lately and it will be rechecked on next use, and `FAILED`, meaning it tried and got nothing, which points at the link layer.  

What this proves: the table is not fixed. It has states that express how much the machine trusts each entry.  

### Step 5: clear the table and build it again

```
sudo ip neigh flush all
ip neigh
```

`flush` clears the entries and `all` means all of them. The command needs sudo because it changes kernel network state.  

After the flush the table is empty. Run step 2 again and then step 3 and the same line comes back.  

What this proves: the table is built when needed and not kept forever. That is also why the first connection after a network comes back is slightly slower: it is the asking and answering.  

What will differ on your machine: the line may take a while to come back if the neighbour is not answering. In that case you will see `FAILED` or `INCOMPLETE`, which is a real signal of a local network problem.  

## Before you carry on

If your table holds more than one address for the same gateway, or the gateway MAC keeps changing, do not carry on with this chapter. Start there, because that is not how a healthy network behaves.  
