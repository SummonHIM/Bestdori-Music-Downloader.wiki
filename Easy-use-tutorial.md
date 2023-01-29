# Step 1
Open Bestdori Music Player, then create a new playlist, add music to list which you wanna download.

![Step1](https://user-images.githubusercontent.com/33192611/179349520-9b151883-e8ad-459a-b4fa-911c8bfdcd17.png)

# Step 2
Press `F12` to open the DevTools. You can click `Always match Chrome's language` to set DevTools language if you're using Chrome.

![Step2](https://user-images.githubusercontent.com/33192611/179349573-0533bc6a-8664-437e-95a0-3860933b1416.png)

# Step 3
Click `Application` → `Local Storage` → `https://bestdori.com` → `player/lists`. Right-click the playlist name you created, then click `Copy vaule`.

![Step3](https://user-images.githubusercontent.com/33192611/179349709-5481f50e-4c89-4706-ae74-77b0fd4067ba.png)

# Step 4
Create a new Text Document where the script is.

![Step4](https://user-images.githubusercontent.com/33192611/179349786-29cd1187-f9e7-4c44-84d5-6abe5a7a5554.png)

# Step 5
Paste the playlist values you just copied into the text document.

![Step5](https://user-images.githubusercontent.com/33192611/179349783-a2b4e0c4-c859-411a-a54a-a3c8d367a9a3.png)

# Step 6
Right-click the script and click `Run with PowerShell`.

> If PowerShell say `Cannot be loaded because running scripts is disabled on this system`. You might need to exec this command in PowerShell: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` to unlock PowerShell scripts usage restrictions.

> If you're using Windows 7 or 8, you might need to upgrade your PowerShell version to 5.1. Click [here](https://docs.microsoft.com/powershell/scripting/windows-powershell/wmf/setup/install-configure?view=powershell-5.1) to learn how to upgrade your powershell to 5.1.

![Step6](https://user-images.githubusercontent.com/33192611/179349815-5116b8b0-cee3-440f-8e17-ec48703420a9.png)

# Step 7
Enter the filename of the text document.

![Step7](https://user-images.githubusercontent.com/33192611/215315590-5ec42dba-a96d-414a-b079-5d52fbe9015e.png)

# Step 8
Press enter, then ok!

![Step8](https://user-images.githubusercontent.com/33192611/215315606-5a833a29-399b-4957-83ba-84fcb7a90283.png)

