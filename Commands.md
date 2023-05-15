# Security testing MS Windows commands wiki!
|  №   | Command| Example|
|------| ------ | ------ |
|   1   | nslookup| `nslookup Server nameserver.google.com Set type=any ls -d anydomain.com`[] |
|   2   | net view| `net view`[]  |
|   3   | net share | `net share list="c:"`[]  |
|   4   | net use | `net use \\[targetIP] [password] /u:[user] ` `net use \\[targetIP]\[sharename] [password] /u:[user]`[]  |
|   5   | net user | `net user [UserName [Password | *] [options]] [/domain]`[]  |
|   6   | arp | `arp /a`[]  |
|   7   | route | `route print`[]  |
|   8   | netstat | `netstat -n -o`[]  |
|   9   | hostname | `c:/> hostname`[]  |
|   10  | wmic | `wmic process get caption, executablepath,commandline`[]  |

