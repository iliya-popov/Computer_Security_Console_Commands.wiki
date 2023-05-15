# **Netstat**

> Applies To: Windows Server 2008, Windows Server 2008 R2, Windows Server 2012, Windows 8

## **Syntax**

``Netstat [-a] [-e] [-n] [-o] [-p <Protocol>] [-r] [-s] [<Interval>]``

### **Parameters**

| Parameter | Description
| :-- | :--: |
|``-a`` | Displays all active TCP connections and the TCP and UDP ports on which the computer is listening.|
|``-e ``| Displays Ethernet statistics, such as the number of bytes and packets sent and received. This parameter can be combined with -s.|
|``-n`` | Displays active TCP connections, however, addresses and port numbers are expressed numerically and no attempt is made to determine names.|
|``-o`` | Displays active TCP connections and includes the process ID (PID) for each connection. You can find the application based on the PID on the Processes tab in Windows Task Manager. This parameter can be combined with -a, -n, and -p.|
|``-p <Protocol>`` | Shows connections for the protocol specified by Protocol. In this case, the Protocol can be tcp, udp, tcpv6, or udpv6. If this parameter is used with -s to display statistics by protocol, Protocol can be tcp, udp, icmp, ip, tcpv6, udpv6, icmpv6, or ipv6.|
|``-s`` | Displays statistics by protocol. By default, statistics are shown for the TCP, UDP, ICMP, and IP protocols. If the IPv6 protocol is installed, statistics are shown for the TCP over IPv6, UDP over IPv6, ICMPv6, and IPv6 protocols. The -p parameter can be used to specify a set of protocols.|
|``-r ``| Displays the contents of the IP routing table. This is equivalent to the route print command.|
|``<Interval>`` | Redisplays the selected information every Interval seconds. Press CTRL+C to stop the redisplay. If this parameter is omitted, netstat prints the selected information only once.|
|``/? ``| Displays Help at the command prompt.|

[view example](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/ff961504(v=ws.11))