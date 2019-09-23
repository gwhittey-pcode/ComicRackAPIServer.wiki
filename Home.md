Welcome to the ComicRackAPIServer wiki!

**Mapped Network Drive Not Showing in the Elevated Apps**

`reg add "HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Policies\System" /v "EnableLinkedConnections" /t REG_DWORD /d 0x00000001 /f`