Welcome to the ComicRackAPIServer wiki!

**Mapped Network Drive Not Showing in the Elevated Apps**

`reg add "HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Policies\System" /v "EnableLinkedConnections" /t REG_DWORD /d 0x00000001 /f`


_**Running without Admin mode(Tried this and it works, but did not test it much)**_

Note that on Windows hosts a HttpListenerException may be thrown with an Access Denied message. To resolve this the URL has to be added to the ACL.

On Windows Vista/Server 2008 or later, execute the following in PowerShell or CMD running as administrator:

`netsh http add urlacl url=http://+:8080/ user=DOMAIN\username`

Replace DOMAIN\username with your domain and username or your computer name and username if you are not joined to a domain. See http://msdn.microsoft.com/en-us/library/ms733768.aspx for more information. You can find the user with whoami command.

You can remove the urlacl using the following command.

`netsh http delete urlacl url=http://+:8080/`

Also but the port may need to be opened on the machine or corporate firewall to allow access to the service.