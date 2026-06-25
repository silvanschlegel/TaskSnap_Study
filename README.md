# TaskSnap — Setup Guide (macOS)

> Current release: **1.0.4**
> 

## 1. Install the app

- Download the correct version for your Mac: **`TaskSnap-x.x.x-arm64.dmg`** (Apple Silicon) or **`TaskSnap-x.x.x.dmg`** (Intel).
*(Not sure which? Apple menu → About This Mac — "Apple M1/M2/M3…" = Apple Silicon, "Intel" = Intel.)*
- Open the `.dmg` and drag **TaskSnap** into **/Applications**, then eject the disk image.

## 2. First launch

- Open TaskSnap normally from **Applications**.
- If macOS shows a one-time *"TaskSnap is an app downloaded from the Internet — are you sure you want to open it?"*, click **Open**.

## 3. Grant macOS permissions — *System Settings → Privacy & Security*

- **Screen Recording** → turn on **TaskSnap**, then **quit and reopen** the app. *(Required — without it, captured window and tab titles are blank.)*
- **Automation** → the first time you use the app, macOS asks *"TaskSnap wants to control Finder / System Events"* — click **OK** each time. *(Required for window tracking.)*
- **Full Disk Access** → turn on **TaskSnap**. *(Recommended — lets it track files opened in apps like Preview, Word, and Pages.)*

## 4. Connect the TimeBuzzer

- Plug it into a USB port before starting the app. Timebuzzer will not be seen by the app, if plugged in after starting the app.

## 5. Install the VS Code extension

- Download **`vscode extension.zip`** from the release page and unzip it. Inside you'll find a **`tasksnap-x.y.z.vsix`** file.
- Open **VS Code**.
- Open the **Extensions** view — click the squares icon in the left sidebar, or press **Cmd+Shift+X**.
- Click the **…** (three-dots) menu at the top-right of the Extensions panel.
- Choose **"Install from VSIX…"**.
- Select the **`tasksnap-x.y.z.vsix`** file you unzipped, then click **Install**.
- When prompted, click **"Reload"** / **"Restart Extensions"** (or just restart VS Code) so the extension activates.

## 6. Install the browser extension (Chrome)

- Download **`browser extension.zip`** from the release page and unzip it. You get a “dist” folder.
- Move the “dist” folder somewhere permanent — e.g. your **Documents** folder. **Don't delete or move it afterward.** Chrome loads the extension from this exact location every time it starts; if you move or delete the folder, the extension stops working.
- Open Chrome and go to **`chrome://extensions`** (type it in the address bar and press Enter).
- Turn on **Developer mode** using the toggle in the top-right corner.
- Click **"Load unpacked"** (top-left).
- Select the “dist” folder and click **Select / Open**.
- The TaskSnap extension now appears in your list and is active.

## 7. You're set — quick check

- Open a couple of apps and a browser tab, then trigger a snapshot in TaskSnap. You should see **real window/tab titles** (not blank).
    - Blank titles → Screen Recording isn't granted (step 3).
    - No browser tabs → the Chrome extension isn't loaded (step 6).

# TaskSnap — Setup Guide (Windows)

Download at: https://github.com/silvanschlegel/TaskSnap_Study/releases

> Current release: **1.0.2**. The `x.x.x` / `x.y.z` placeholders below let this guide survive future auto-updates.
> 

## 1. Install the app

- Download **`tasksnap-Setup-x.x.x.exe`** from the release page.
- Double-click it to run. Windows SmartScreen may show *"Windows protected your PC"* . Click **"More info"**, then **"Run anyway"**.
- The installer runs automatically and launches TaskSnap when it finishes. It installs for the current user (no install location to choose) and adds a TaskSnap shortcut to the Start menu.
- If **Windows Defender Firewall** asks whether to allow TaskSnap to communicate on the network, click **Allow**. *(TaskSnap uses a local connection to talk to the browser/VS Code extensions.)*

## 2. Connect the TimeBuzzer

- Plug it into a USB port before starting the app. Timebuzzer will not be seen by the app, if plugged in after starting the app.

## 3. Install the VS Code extension

- Download **`vscode extension.zip`** from the release page and unzip it. Inside you'll find a **`tasksnap-x.y.z.vsix`** file.
- Open **VS Code**.
- Open the **Extensions** view — click the squares icon in the left sidebar, or press **Ctrl+Shift+X**.
- Click the **…** (three-dots) menu at the top-right of the Extensions panel.
- Choose **"Install from VSIX…"**.
- Select the **`tasksnap-x.y.z.vsix`** file you unzipped, then click **Install**.
- When prompted, click **"Reload"** / **"Restart Extensions"** (or just restart VS Code) so the extension activates.

## 4. Install the browser extension (Chrome)

- Download **`browser extension.zip`** from the release page and unzip it. You get a “dist” folder.
- Move the “dist” folder somewhere permanent. e.g. your **Documents** folder. **Don't delete or move it afterward.** Chrome loads the extension from this exact location every time it starts; if you move or delete the folder, the extension stops working.
- Open Chrome and go to **`chrome://extensions`** (type it in the address bar and press Enter).
- Turn on **Developer mode** using the toggle in the top-right corner.
- Click **"Load unpacked"** (top-left).
- Select the unzipped folder (the one containing **`manifest.json`**) and click **Select / Open**.
- The TaskSnap extension now appears in your list and is active.

## 5. You're set — quick check

- Open a couple of apps and a browser tab, then trigger a snapshot in TaskSnap. You should see **real window/tab titles** (not blank).
    - No browser tabs → the Chrome extension isn't loaded (step 4)
