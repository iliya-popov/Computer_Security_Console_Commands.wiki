# **Net user**

> Applies To: Windows Server 2003, Windows Vista, Windows Server 2008, Windows Server 2003 R2,
> Windows Server 2000, Windows Server 2012, Windows Server 2003 with SP1, Windows 8

## **Syntax**
``net user [<UserName> {<Password> | *} [<Options>]] [/domain]
net user [<UserName> {<Password> | *} /add [<Options>] [/domain]]
net user [<UserName> [/delete] [/domain]]``

### **Parameters**

|Parameter | Description|
|:-- | :--:|
|``<UserName>`` | Specifies the name of the user account to add, delete, modify, or view. The name of the user account can have as many as 20 characters.
|``<Password>`` | Assigns or changes a password for the user's account. Type an asterisk (*) to produce a prompt for the password. The password is not displayed when the user types it at the password prompt.|
|``/domain`` | Performs the operation on the domain controller in the computer's primary domain.|
|``<Options>`` | Specifies a command-line option. Refer to the next table for descriptions of the command-line option syntax.|
|``net help <Command>`` | Displays help for the specified net command.|

[learn 
command-line option syntax and view example](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/cc771865(v=ws.11))
