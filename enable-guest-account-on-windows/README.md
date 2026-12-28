# Enable guest account on Windows

## Why Bother?

Windows still includes a built-in guest account, **but activating it still keeps it hidden from the sign-in screen**. Windows settings also block you from creating a **Guest** account directly. Instead, creating a custom passwordless account and adding it to the **Guests** group lets you:
* **Sign in from the lock screen:** Show a clickable guest tile at login
* **Lend your PC safely:** Keep visitors from viewing your files, changing settings, or installing apps
* **Skip passwords:** Let guests log in with one click and no Microsoft account

## Where to Look

* **Service:** Windows 10 / Windows 11
* **Click Path:** `Start > cmd > Run as administrator`
* **Last Verified:** 28 Dec 2026

> **Note:** Use your localized group names (`Guests` and `Users` on English Windows, `"Goście"` and `"Użytkownicy"` on Polish Windows).

## Steps

### 1. Open Command Prompt as Administrator and try activating `guest`
Press the **Windows key**, type **cmd**, right-click **Command Prompt**, and select **Run as administrator**. Running `net user guest /active:yes` fails because the built-in account uses a localized name.  
<img width="985" height="515" alt="user-not-found" src="https://github.com/user-attachments/assets/43dc3247-e11e-49e8-845c-7a8973d0135b" />  
  

### 2. List local accounts with `net user`
Run `net user` to find the localized built-in Guest account (`Gość` on Polish Windows).  
<img width="985" height="515" alt="guest-user-found" src="https://github.com/user-attachments/assets/270fad47-3d51-4397-b775-48d523dc0f93" />  
> Windows automatically truncates Microsoft account email addresses to their first 5 characters when creating local user profiles.


### 3. Activating Guest (`Gość`) still hides it from the login screen
Running `net user "Gość" /active:yes` succeeds, but Windows 10 and 11 still block the built-in account from appearing at sign-in.  
<img width="985" height="515" alt="guest-activated" src="https://github.com/user-attachments/assets/36037d81-fca4-4443-bfed-395cc5426b07" />  


### 4. Set up a custom account in the Guests group
Create a new account and move it out of the standard **Users** (`Użytkownicy`) group into the **Guests** (`Goście`) group.  
<img width="985" height="515" alt="guest-renamed" src="https://github.com/user-attachments/assets/36644142-7de9-4cd4-b483-d7c881138ffb" />  


### 5. Run the straight-up commands
To create the account directly without any extra steps, run these commands in **Command Prompt** as Administrator, then press **Win + L** to verify it on your lock screen.
```cmd
net user Guest /add /active:yes
net localgroup "Guests" Guest /add
net localgroup "Users" Guest /delete
```
> Replace `Guest` with your preferred account name. `net user Guest /add` works here because **Guest** is not listed as a built-in account on Polish Windows (it is named `Gość` instead). On English Windows, **Guest** is already reserved, so use a different account name.
```cmd
net user <name> /add /active:yes
net localgroup "Guests" <name> /add
net localgroup "Users" <name> /delete
```
> You can still display **Guest** on the lock screen by running `net user <name> /fullname:"Guest"`: this changes only the display name, not the internal username (which Windows requires to be unique).
