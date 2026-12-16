# Connect a local folder to Claude Desktop

## Why Bother?

This setup is called **MCP** (Model Context Protocol): basically a universal USB-C plug that connects Claude directly to your hard drive. Unlike `File > Open Folder...` (a one-time snapshot inside Claude Code), linking folders here gives Claude a live bridge to your files so you can:
* **Work in regular chats & Projects:** Combine local files with chat history, web search, and other integrations
* **Skip setup per chat:** Claude remembers your folders across every new conversation
* **Use live, two-way access:** Claude reads, creates, and edits files directly as you work (no re-uploading)
* **Connect multiple folders at once:** Link several projects simultaneously so Claude can cross-reference them

## Where to Look

* **Service:** Claude Desktop (Windows)
* **Click Path:** `Menu (☰) > File > Settings > Desktop app > Extensions (Manage) > Edit config`
* **Last Verified:** 16 Dec 2026

> **Note:** `File > Open Folder...` opens a folder in Claude Code, not a persistent filesystem connection for regular Claude Desktop chats.

## Steps

### 1. Open the top-left menu and select File
Click the **☰** menu icon in the top-left corner, then hover over **File**.  
<img width="146" height="212" alt="1-file" src="https://github.com/user-attachments/assets/9cc07092-cf81-4881-95e6-3714472a129b" />


### 2. Open Settings
Click **Settings** (or press `Ctrl + ,`).  
<img width="247" height="360" alt="2-settings" src="https://github.com/user-attachments/assets/688aa3a2-9b24-4380-889f-ad734adca34c" />



### 3. Go to Desktop app > Extensions
In the left sidebar, click **Desktop app**, scroll to the bottom, and click **Manage** next to **Extensions**.  
<img width="1208" height="804" alt="3-desktop-app" src="https://github.com/user-attachments/assets/bad9a5a5-3b8d-432d-be60-d27937819f13" />

### 4. Click Edit config
Under **Local MCP servers**, click **Edit config**. This opens `claude_desktop_config.json` in your default text editor.  
<img width="1208" height="804" alt="4-manage-extensions" src="https://github.com/user-attachments/assets/559fd257-b006-4f4e-a7be-63efae5569d0" />

### 5. Add your folder path and save
Add the `@modelcontextprotocol/server-filesystem` entry with the full path to your folder (using double backslashes `\\` on Windows), save the file, and restart Claude Desktop.  
<img width="1115" height="864" alt="5-edit-claude-desktop-config json" src="https://github.com/user-attachments/assets/3928acd5-de7a-48e0-b4ad-bf7705469367" />


```json
{
  "mcpServers": {
    "[server-name]": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "[Path\\To\\Your\\Folder]"
      ]
    }
  }
}
```
*Placeholder brackets [ ] shown for clarity; leave them out in your actual config and swap in your server name and folder path.*
