# TaskSnap_Study

- Download the correct version for your Mac: `TaskSnap-x.x.x-arm64.dmg` (Apple Silicon) or `TaskSnap-x.x.x.dmg` (Intel)
- Install by dragging TaskSnap to `/Applications`
- **First launch on Mac:** macOS will block the app because it's not signed. Open Terminal and run: `xattr -cr /Applications/TaskSnap.app` — then open TaskSnap normally.
- **Install the VSCode extension:**
    1. Download the `tasksnap-x.y.z.vsix` file from the release page and note where it saved (e.g. your Downloads folder).
    2. Open VS Code.
    3. Open the Extensions view — click the squares icon in the left sidebar, or press `Cmd+Shift+X` (Mac) / `Ctrl+Shift+X` (Windows).
    4. At the top of the Extensions panel, click the `…` (three dots) menu in the top-right corner.
    5. Choose "Install from VSIX…".
    6. In the file dialog, select the `tasksnap-x.y.z.vsix` file you downloaded, then click Install.
    7. When prompted, click "Reload" / "Restart Extensions" (or just restart VS Code) so the extension activates.
- **Install the browser extension (Chrome):**
    1. Download `tasksnap-extension.zip` from the release page and unzip it.
    2. Move the unzipped folder somewhere permanent — e.g. your Documents folder. ⚠️ Don't delete or move it afterward. Chrome loads the extension from this exact location every time it starts; if you move or delete the folder, the extension stops working.
    3. Open Chrome and go to `chrome://extensions` (type it in the address bar and press Enter).
    4. Turn on Developer mode using the toggle in the top-right corner.
    5. Click the "Load unpacked" button (top-left).
    6. Select the unzipped folder (the one containing `manifest.json`) and click Select / Open.
    7. The TaskSnap extension now appears in your list and is active.
