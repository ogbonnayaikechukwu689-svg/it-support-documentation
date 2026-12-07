# Windows Activity Monitoring with Sysmon

## Goal
Install Sysmon on Windows, run simple actions, and show how each one appears in the logs.

## Tools used
- Sysmon (Sysinternals)
- SwiftOnSecurity sysmon-config
- Event Viewer
- PowerShell and Command Prompt

## Video walkthrough
[![Watch the Sysmon walkthrough](https://img.youtube.com/vi/d470dAlnL44/hqdefault.jpg)](https://www.youtube.com/watch?v=d470dAlnL44)

If the picture does not show, [watch the video on YouTube](https://www.youtube.com/watch?v=d470dAlnL44).

## What I did
1. Downloaded Sysmon and the SwiftOnSecurity config file into `C:\Sysmon`
2. Installed Sysmon in PowerShell (as administrator):
   `.\Sysmon64.exe -accepteula -i sysmonconfig-export.xml`
3. Checked that the service was running: `Get-Service Sysmon64`
4. Opened the log in Event Viewer: Applications and Services Logs > Microsoft > Windows > Sysmon > Operational
5. Ran safe tests and found each one in the log by filtering on Event ID and time

## Results

| Test | Event ID | What Sysmon showed |
|---|---|---|
| Opened Notepad | 1 | Notepad.exe, started by explorer.exe |
| `ping wikipedia.org` | 22 | PING.EXE looked up wikipedia.org |
| Web request from PowerShell | 3 | powershell.exe connected to a website on port 443 |
| `whoami` in Command Prompt | 1 | whoami.exe, started by cmd.exe |
| Encoded PowerShell command | 1 | The scrambled command line, which I decoded back to `whoami` |
| Created a file in Downloads | 11 | powershell.exe created sysmon-test.bat, caught by the Downloads rule |

## Problems I hit and how I handled them
- `nslookup` did not appear in Event ID 22, but `ping` did.
- `curl.exe` was not logged as a network connection, but `powershell.exe` was. Sysmon only records what its config file asks for.

## What I learned
- How to read an event: what ran, what exactly ran, who ran it, what started it, and whether that makes sense together.
- Parent and child processes show how one program starts another.
- Encoded PowerShell hides a command from a quick glance, but Sysmon still records it.
- The config file decides what gets logged.

## Commands used
```
Get-Service Sysmon64
ping wikipedia.org
Invoke-WebRequest https://example.com -UseBasicParsing | Out-Null
whoami
powershell -enc dwBoAG8AYQBtAGkA
Set-Content -Path "$env:USERPROFILE\Downloads\sysmon-test.bat" -Value "echo hello"
Remove-Item "$env:USERPROFILE\Downloads\sysmon-test.bat"
```

## Next step
Send these logs to Wazuh for central monitoring.
