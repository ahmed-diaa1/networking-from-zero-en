# Networking from zero

Arabic version: [الشبكات من الصفر](https://github.com/ahmed-diaa1/networking-from-zero)  

A full path for someone starting from nothing in networking. The idea first, in full, then a lab you run on your own machine and watch happen.  

## Who this is for

Someone who can turn a machine on and has no idea why it works. It assumes you have never studied networking and that you do not know a single Linux command. It assumes one thing: you have a machine where you can open a terminal.  

## Chapters

- 1 [Packets and layers](01-layers.md): data travels as packets and every layer adds a header and strips it
- 2 [Addresses and masks](02-ip-and-subnets.md): work out the network and the broadcast range by hand and check your own arithmetic
- 3 [ARP](03-arp.md): how a machine finds the hardware address of its neighbour
- 4 [Routing and NAT](04-routing-and-nat.md): how a private address reaches the world, and why NAT is not protection
- 5 [Ports and protocols](05-tcp-udp-ports.md): read connection states and find out which program owns a port
- 6 [DNS](06-dns.md): the trip from a name to an address, record types and TTL
- 7 [HTTP and TLS](07-http-tls.md): what happens once the connection is open, and how to read a certificate
- 8 [Troubleshooting](08-troubleshooting.md): a bottom up ladder that settles one layer at a time

## How to use it

Read the chapter before you run the lab. The lab is not a quiz you are hunting an answer for. It is written out in full: the command, what each part of it does, the output you should see, and what that output proves.  

Every step is written so nothing is left for you to guess. Where output differs between machines there is a line telling you which part will differ on yours and why, so a different address or interface name does not read as a mistake you made.  

Commands are written as you would type them in a terminal on Linux or macOS. On Windows some of them work inside WSL and some have a different tool entirely. If you are on Windows, run the labs inside WSL so the names match the chapters.  

A few labs need administrative rights, and those have sudo in front of the command.  

## About the output in these chapters

Every command output shown here is real output from a Linux box I ran the labs on. None of it is written from imagination. Where I could not run something on that box, I described what you will see in prose and did not put invented output in a code block.  

The commands I could not run in my environment, ping and traceroute, appear in the labs as steps you run yourself with a description of what you should see. There is no copied output for them, and that gap is deliberate.  

That means numbers like an IP address or an interface name will differ on your machine, and that is normal. What matters is the shape of the output and what each field means, not matching my numbers.  

## What this path does not cover

This is a fundamentals path, not a configuration course. It does not cover configuring a router or a switch, dynamic routing such as OSPF and BGP, or packet analysis with Wireshark step by step. Those deserve their own path, and mentioning them here would be shallow.  

## After this path

If you finish the eight chapters and run the labs, you know how a packet gets from your machine to a site, and how to find out where it stopped when it does not. That is the ground everything else in networking and security is built on.  
