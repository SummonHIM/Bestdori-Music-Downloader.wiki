## PowerShell say: "Cannot be loaded because running scripts is disabled on this system."
You need to exec this command on PowerShell to unlock PowerShell scripts usage restrictions. Learn more on [https://go.microsoft.com/fwlink/?LinkID=135170](https://go.microsoft.com/fwlink/?LinkID=135170).
```PowerShell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

## Cannot run this script on Win7, Win8. The script prompts me that my PowerShell version is too low
You can go to https://docs.microsoft.com/powershell/scripting/windows-powershell/wmf/setup/install-configure?view=powershell-5.1 to download and upgrade your PowerShell version to 5.1.