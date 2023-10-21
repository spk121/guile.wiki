# Stuff I learned while developing on Windows

## Crash Dumps

To get crash dumps to appear in a useful place, need to edit registry:

`Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps`
* DumpFolder REG_EXPAND_SZ c:\users\micha\documents\CrashDumps
* DumpCount REG_DWORD 0x10
* DumpType REG_DWORD 0x1

## Diagnosing DLL loading problems
Probably because DLL's dependencies are not in PATH or executable's CWD. Use _Dependency Walker_ to find DLL dependencies.


