# 5 Ports and protocols: which program receives the data

An IP address delivers a packet to the machine. But the machine runs dozens of programs, so which one receives this packet? The answer is the port, a number from 0 to 65535 that identifies the program inside the machine.  

The relationship is an office building and an apartment number. IP gets you to the building, the port gets you to the apartment. In an old building with one apartment you would never need an apartment number, which is roughly how protocols worked before ports existed.  

## TCP

TCP provides a reliable connection. Before any data, a connection is opened with a three way handshake:  

- the client sends SYN to the server on a known port
- the server answers SYN-ACK
- the client answers ACK

After those three the connection is up and data starts. TCP handles resending what was lost, putting data back in order, stopping one side from flooding the other, and closing the connection cleanly.  

All of that has a cost: a bigger header, a delay at the start, and state that must be tracked on both sides. On a busy server that state is real memory per connection, which is why flooding a server with half open connections can take it down without sending a single byte of data.  

## UDP

UDP does none of that. It sends the packet and hopes. No connection, no ordering, no resending. That makes it faster and simpler, and it is used where delay matters more than guaranteed delivery: DNS, voice and video, games, and measurement protocols.  

Some protocols use both for the same service. DNS runs on UDP for short questions and on TCP for large answers and zone transfers. Seeing DNS on UDP and running on TCP is not a contradiction.  

## Well known ports

| Port | Protocol | Use |
|---|---|---|
| 22 | TCP | SSH |
| 53 | UDP | Ordinary DNS questions |
| 53 | TCP | Zone transfers and large answers |
| 80 | TCP | HTTP |
| 443 | TCP | HTTPS |
| 3306 | TCP | MySQL |

Ports 0 to 1023 are well known and need administrative rights to bind. 1024 to 49151 are registered. Above that are ephemeral, and those are what your system uses as a source port when it starts a connection.  

That permission rule is not a detail. It means a program running as a normal user cannot listen on 443, which protects you from a program pretending to be a site. It is why nginx and apache start as root and drop to another user as soon as they hold the port.  

## Connection states

TCP has states, and the ones that matter are:  

- `LISTEN`, a program waiting for connections on a port
- `ESTAB`, an open connection exchanging data
- `TIME-WAIT`, a connection that closed recently and is held for a while to catch late packets
- `CLOSE-WAIT`, the other side closed and your program did not, and a pile of these means the program is leaking connections

People ask about TIME-WAIT a lot when they see thousands of lines of it on a server. It is normal, it clears by itself in minutes, and it is not why the server fell over. What deserves attention is a growing CLOSE-WAIT, because that is a program leaving its connections open.  

## Three wrong ideas

An open port means a service working correctly. An open port means something is listening. It could be a broken program, an old version, or a test service someone forgot about two years ago. The real test is talking to it, not seeing it open.  

TCP is faster than UDP. The opposite is usually true. TCP is slower because of the handshake and the resending. UDP is faster but guarantees nothing. The choice depends on what you need, not on raw speed.  

netstat is enough to see everything. netstat is old and slow on modern systems, and ss is faster and shows more. If a tutorial teaches netstat, it is dated, and you can still use it at your own risk.  

## The lab

### Step 1: show everything listening on your machine

```
ss -tulpn
```

Each letter means something: `-t` for TCP, `-u` for UDP, `-l` for listening only, `-p` for the program, `-n` for numbers without names.  

Real output from the box.  

```
Netid State  Recv-Q Send-Q Local Address:Port Peer Address:Port Process
tcp   LISTEN 0      4096   *:8080            *:*   users:(("agent-exec-serv",pid=870,fd=3))
```

Read the line: TCP, state LISTEN, both queues at zero so nothing is waiting, listening on every address on port 8080, and the program is `agent-exec-serv` with process id 870.  

What this proves: every service has a program behind it and `-p` tells you which. Without sudo you may not see other users' programs, which is a common reason a dash appears in the process column.  

What will differ on your machine: your list will be longer or shorter. What matters is knowing that every line is a listening service and every service can be an entry point.  

### Step 2: show connection states

```
ss -tan
```

`-a` means all, listening and connected, and `-n` means numbers.  

```
State     Recv-Q Send-Q  Local Address:Port        Peer Address:Port
LISTEN    0      4096              *:8080                   *:*
ESTAB     0      0   [::ffff:172.20.134.216]:8080 [::ffff:172.20.0.1]:50988
TIME-WAIT 0      0   [::ffff:172.20.134.216]:8080 [::ffff:172.20.0.1]:50972
```

The three states mean three different things: a service waiting, a connection working now, and a connection that closed a moment ago.  

What this proves: the state is not cosmetic. Accumulated CLOSE-WAIT means a program not closing its connections, and accumulated SYN-SENT means a destination that is not answering.  

What will differ on your machine: the numbers. On a desktop you will see many connections to 443, on a server several service ports.  

### Step 3: test a port without sending data

```
nc -vz example.com 443
```

`nc` is a general connection tool, `-v` tells you what is happening and `-z` probes without sending data.  

```
Connection to example.com (104.20.23.154) 443 port [tcp/https] succeeded!
```

What this proves: the port is open and reachable. This separates the network not reaching from the service not running. If nc succeeds the path is fine and the problem is above.  

What will differ on your machine: the destination address. A blocked port gives you connection refused or a timeout, and the difference matters: refused means you reached the machine and nothing is listening, a timeout means packets are dropped on the way.  

### Step 4: tie the port to the program

```
sudo ss -tulpn | grep 8080
```

`grep` filters the lines containing the text. The result gives you the whole line with the program name and the process id.  

The real result on my box is a single line, the same one from step 1, because the only service is 8080.  

What this proves: you can go from port 8080 is open to process 870 opened it, and that is the first step in any security investigation. The first question anyone auditing a machine asks is who is listening on this port.  

What will differ on your machine: the program name and the port. On your machine you will see things like 22 for SSH and 631 for printing.  

### Step 5: open a connection and watch its state

```
curl -s https://example.com -o /dev/null &
ss -tan | grep 443
```

The first starts a connection in the background, the second filters connections on 443.  

What this proves: a connection passes through states and what you see in ss is a snapshot of those states. That is why the result differs between two runs in a row, and it is not a fault in the command.  

## One thing that matters at work

When someone says the service is down, the first command you type is `ss -tulpn`, not `ping`. Ping tells you the machine is there, ss tells you the service is there. If the service is the problem, ping will lie to you and say everything is fine.  
