Session Service compiled on Windows 7 SP1 or Windows 2008 R2 sp1 does not work on down-level operating systems.

*   This problem is referenced at Microsoft:  
    KB2517589: [http://support.microsoft.com/kb/2517589](http://support.microsoft.com/kb/2517589))
*   Connect ticket: [http://connect.microsoft.com/VisualStudio/feedback/details/646313/ado-programs-no-longer-work-on-customer-computers-after-recompiled-on-a-windows-7-sp1-machine#tabs](http://connect.microsoft.com/VisualStudio/feedback/details/646313/ado-programs-no-longer-work-on-customer-computers-after-recompiled-on-a-windows-7-sp1-machine#tabs)
*   The problem appear becasue Windows 7/2008 sp1 inlcudes KB983246: [http://support.microsoft.com/kb/983246](http://support.microsoft.com/kb/983246)

Solutions:

*   Compile Session service on pre Windows 7 sp1 computer to deploy it on down-level operating.
*   Install http://support.microsoft.com/kb/983246 on the computer that is running an earlier version of Windows.

**Note:**

*   **Binaries provided in the Download section may have been compiled with a Windows 7 SP1 operating system. I don't have anymore older version of Windows.**