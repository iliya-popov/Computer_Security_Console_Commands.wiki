# **Net view**

> Applies To: Windows Server 2003, Windows Vista, Windows XP, Windows Server 2008, Windows 7,
> Windows Server 2003 R2, Windows Server 2008 R2, Windows Server, 2000, Windows Server 2012, Windows 8

## **Syntax**
``net view [\\ComputerName [/CACHE] | [/ALL] | /DOMAIN[:DomainName]]``

### **Parameters**
<html>
<body>
<!--StartFragment-->

|Parameter | Definition|
|--- | :---:|
|\\ComputerName | Specifies the computer that contains the shared resources that you want to view.|
|/CACHE | Displays the offline client caching settings for the resources on the specified computer.|
|/ALL | Displays all the shares including the $ shares|
|/domain[:DomainName] | Specifies the domain for which you want to view the available computers. If you omit DomainName, /domain displays all of the domains in the network.|

