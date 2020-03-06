# Question
I found a strange problem during unit testing, [The PR](https://github.com/AlexStocks/getty/pull/29).

The strange thing is that I did unit test results in other system (go version1.13/darwin amd64/linux amd64) without problems, but I have problems in travis env. -,-!

When use the follow code to start UDP server's listener. The client can't be assigned a random addr.

## Server code
```go
// server code
srcAddr := &net.UDPAddr{IP: net.IPv4zero, Port: 0}
conn, err = net.ListenUDP("udp", srcAddr)
```

## Client code
```go
// client code
localAddr = &net.UDPAddr{IP: net.IPv4zero, Port: 0}
// c.addr is the server's srcAddr
peerAddr, _ = net.ResolveUDPAddr("udp", c.addr)
for {
	if c.IsClosed() {
		return nil
	}
	conn, err = net.DialUDP("udp", localAddr, peerAddr)
        // the conn.LocalAddr is 0.0.0.0:0. Means no `LocalAddr` assigned
```

### expect 
the conn.LocalAddr is a random addr: `[::1]:44733`

### actual
the conn.localAddr is: `0.0.0.0:0`

![](https://user-gold-cdn.xitu.io/2020/3/6/170ae5bceefb4691?w=789&h=154&f=png&s=57120)

## Method of fix
Assign IP to the server and client can be assigned a addr.

```go
// assign local ip
ip := net.ParseIP("127.0.0.1")
srcAddr := &net.UDPAddr{IP: ip, Port: 0}
conn, err = net.ListenUDP("udp", srcAddr)
```



