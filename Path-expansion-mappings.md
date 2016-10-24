Commonly used path expansion mappings used by Artifacts (largely inherited from GRR).

Path expansion | Environment variable | Description
--- | --- | ---
environ_path | %PATH% or $PATH | 
environ_temp | %TEMP% or $TEMP |
environ_systemroot | %SystemRoot% | Windows system root typically "C:\Windows"
environ_windir | %WinDir% | Windows directory typically "C:\Windows"
environ_programfiles | %ProgramFiles% | Windows program files directory, typically "C:\Program Files"
environ_programfilesx86 | %ProgramFiles(x86)% | Windows program files directory, typically "C:\Program Files (X86)"
environ_systemdrive | %SystemDrive% | Windows system drive, typically "C:"
environ_allusersprofile | | "C:\Users\All Users" (TODO: check if this maps to %AllUsersProfile%)
environ_allusersappdata | %ProgramData% | "C:\ProgramData"


Environment variable | Path expansion
--- | ---
%CommonProgramFiles% | %%environ_programfiles%%\Common Files
%CommonProgramFiles(x86)% | %%environ_programfilesx86%%\Common Files

Also see:

* [Wikipedia: Environment variable](https://en.wikipedia.org/wiki/Environment_variable)