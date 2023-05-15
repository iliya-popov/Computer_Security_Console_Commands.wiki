# **Net share**

>Applies To: Windows Server 2008, Windows 7, Windows Server 2008 R2, Windows Server 2012, Windows 8

## **Syntax**
``
net share <ShareName>
net share <ShareName>=<drive>:<DirectoryPath> [/grant:<user>,{read | change |full}] [/users:<number> | /unlimited] [/remark:<text>] [/cache:{manual | documents | programs | BranchCache |none} ]
net share [/users:<number> | /unlimited] [/remark:<text>] [/cache:{manual | documents | programs | BranchCache |none} ]
net share {<ShareName> | <DeviceName> | <drive>:<DirectoryPath>} /delete
net share <ShareName> \\<ComputerName> /delete``

### **Parameters**
|Parameter | Description|
|:-------- | :--------: |
|`<ShareName>` | Specifies the network name of the shared resource. Type net share with a ShareName to display information about that share only.|
|`<drive>:<DirectoryPath>` | Specifies the absolute path of the directory to be shared.|
|``/grant:<user>,{read \| change \|full}`` | Creates the share with a security descriptor that gives the requested permissions to the specified user. The permissions that can be granted to a user are: read, change or full. This option may be used more than once to give share permissions to multiple users.|
|``/users:<number> ``| Specifies the maximum number of users who can simultaneously access the shared resources.
|``/unlimited`` | Specifies an unlimited number of users can simultaneously access the shared resources.|
|``/remark: <text> ``| Adds a descriptive comment about the resource. Enclose the text in quotation marks.|
|``<DeviceName> ``| Specifies one or more printers (LPT1: through LPT9) shared by ShareName.|
|``/delete`` | Stops sharing the resource.|
|``/cache: manual`` | Enables manual client caching of programs and documents from this share.|
|``/cache: documents`` | Enables automatic caching of documents from this share.|
|``/cache: programs`` | Enables automatic caching of documents and programs from this share.|
|``/cache: BranchCache`` | Enables manual caching of documents with Branch Cache enabled from this share.|
|``/cache: none`` | Disables caching from this share.|
|``net help <command>`` | Displays help for the specified net command.|
