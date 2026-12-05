# Windows SMB Share Permissions

I used a Windows 11 lab VM to compare local file access with access through a read-only SMB share. Both paths pointed to the same `Raport.txt` file and were tested from the domain user's session.

## Set Up the Test Share

In Command Prompt under a standard test account, create a folder and a sample file in the user's profile.

```cmd
cd /d "%USERPROFILE%"
md WinSec22
cd WinSec22
echo test>Raport.txt
```

In an elevated PowerShell window, substitute the actual folder path and test account. Create the share with `Read` access and check its permissions.

```powershell
$folder = 'C:\Users\<user>\WinSec22'
$account = '<domain>\<user>'
New-SmbShare -Name WinSec22 -Path $folder -ReadAccess $account
Get-SmbShareAccess -Name WinSec22
```

## Verify Local and SMB Access

From the standard user's Command Prompt in `WinSec22`, append a line locally, read the result over SMB, and attempt an append over SMB. `localhost` connects to the SMB share on the same VM.

```cmd
echo lokalny>>Raport.txt
type \\localhost\WinSec22\Raport.txt
echo smb>>\\localhost\WinSec22\Raport.txt
```

| Test | Observed result | Evidence |
|---|---|---|
| Local append and SMB read | The local append succeeded. Reading the file through the share showed the appended `lokalny` text. | [Successful append and read](../screenshots/11-smb-local-write-and-share-read-redacted.webp) |
| SMB append | Windows returned `Access is denied.` for the write through the share. | [Denied append](../screenshots/12-smb-share-write-denied-redacted.webp) |

Local access used the file's permissions. Access through the share also had to satisfy its `Read` permission, which allowed reading and blocked the append.

## Cleanup

From elevated PowerShell, remove the test share.

```powershell
Remove-SmbShare -Name WinSec22
```

[Back to Server Services and Infrastructure Validation](../README.md)
