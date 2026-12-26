# Stop OneDrive from creating duplicate files

## Why Bother?

When OneDrive hits an authentication glitch or sync conflict across devices, it stops overwriting files and starts spawning copies tagged with `-Copy`, numbers, or `-ComputerName`. Clearing stale cached credentials forces OneDrive to refresh its sync token so you can:
* **Stop duplicate loops:** Prevent OneDrive from repeatedly creating new copies every time a file saves
* **Avoid version confusion:** Keep a single source of truth instead of guessing which copy has your latest edits
* **Keep folders clean:** Stop duplicate files from cluttering shared or multi-device folders

## Where to Look

* **Service:** Windows / OneDrive Desktop App
* **Click Path:** `Start > Credential Manager > Windows Credentials > Generic Credentials > MicrosoftAccount (or OneDrive Cached Credential) > Remove`
* **Last Verified:** 26 Dec 2026

> **Note:** If you only get `-Copy` files when editing the same Word, Excel, or PowerPoint file across multiple devices, open the file from your OneDrive folder and toggle **AutoSave** to **On** in the top-left title bar so changes merge in real time.

## Steps

### 1. Open Credential Manager
Press the **Windows key**, type **Credential Manager**, and press **Enter** (or click **Open**).  
<img width="784" height="680" alt="credential-manager" src="https://github.com/user-attachments/assets/a939c71d-0e19-42eb-ae96-7f574b1e6c48" />  


### 2. Select Windows Credentials and locate your Microsoft account entry
Click **Windows Credentials**, then scroll down to **Generic Credentials** and find your `MicrosoftAccount:user=...` entry (or `OneDrive Cached Credential`).  
<img width="960" height="1029" alt="windows-credentials" src="https://github.com/user-attachments/assets/38a7a348-a61f-441e-9c7a-4976056059a4" />  


### 3. Expand the entry, click Remove, and restart OneDrive
Click the down arrow on the right to expand the entry, click **Remove** (confirm **Yes**), and reopen **OneDrive** from the Start menu to sign back in with a fresh sync token.  
<img width="960" height="1029" alt="ms-account" src="https://github.com/user-attachments/assets/fd874518-99bf-47f2-82c9-6573c2aeaeee" />  
