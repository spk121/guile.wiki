# Stuff I learned while developing on Windows

## Crash events in Event Viewer
Some information about crashes is in Event Viewer under
`Event Viewer (local)\Windows Logs\Application`

## Crash Dumps

To get crash dumps to appear in a useful place, need to edit registry:

`Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps`
* DumpFolder REG_EXPAND_SZ c:\users\micha\documents\CrashDumps
* DumpCount REG_DWORD 0x10
* DumpType REG_DWORD 0x1

## Diagnosing DLL loading problems
Probably because DLL's dependencies are not in PATH or executable's CWD. Use _Dependency Walker_ to find DLL dependencies.

## Application Verifier
Application Verifier can be used to check for compat problems.  Activate Application Verifier. Add path to guile executable under development. Run test suite using gdb as test runner

`./check-guile -i ./meta/gdb-uninstalled-guile`

Application Verifier will cause an error break when something violates the test rules.

Note that only 'Basics' Tests can be run. Note specifically that an error will be flagged when closing a socket.   This is because gnulib has an inappropriate way of testing if an fd is a socket fd.  It can be ignored.
