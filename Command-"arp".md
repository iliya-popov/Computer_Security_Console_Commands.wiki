# **Arp**

>Applies To: Windows 7, Windows Server 2008 R2, Windows Server 2012, Windows 8

## **Syntax**
``arp [/a [<InetAddr>] [/n <IfaceAddr>]] [/g [<InetAddr>] [-n <IfaceAddr>]] [/d <InetAddr> [<IfaceAddr>]] [/s <InetAddr> <EtherAddr> [<IfaceAddr>]]``

### **Parameters**

|Parameter | Description|
| :-- | :--: |
|``/a [<InetAddr>] [/n <IfaceAddr>] ``| Displays current ARP cache tables for all interfaces. The /n parameter is case-sensitive.To display the ARP cache entry for a specific IP address, use arp /a with the InetAddr parameter, where InetAddr is an IP address. If InetAddr is not specified, the first applicable interface is used.To display the ARP cache table for a specific interface, use the /n IfaceAddr parameter in conjunction with the /a parameter where IfaceAddr is the IP address assigned to the interface.|
|``/g [<InetAddr>] [/n <IfaceAddr>]`` | Identical to /a.|
|``[/d <InetAddr> [<IfaceAddr>]`` | Deletes an entry with a specific IP address, where InetAddr is the IP address.To delete an entry in a table for a specific interface, use the IfaceAddr parameter where IfaceAddr is the IP address assigned to the interface.To delete all entries, use the asterisk (*) wildcard character in place of InetAddr.|
|``/s <InetAddr> <EtherAddr> [<IfaceAddr>]`` | Adds a static entry to the ARP cache that resolves the IP address InetAddr to the physical address EtherAddr.To add a static ARP cache entry to the table for a specific interface, use the IfaceAddr parameter where IfaceAddr is an IP address assigned to the interface.|
|``/?`` | Displays Help at the command prompt.|

[view exaple](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/cc754761(v=ws.11))