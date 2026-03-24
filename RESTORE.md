# Cursor Config Restore

Paste this into Claude Code to restore everything:

```
Clone https://github.com/Owensugiarto/cursorconfig.git into a temp folder, then:
1. Copy settings.json to %APPDATA%/Cursor/User/settings.json
2. Copy keybindings.json to %APPDATA%/Cursor/User/keybindings.json
3. Install all extensions from extensions.txt by running: cat extensions.txt | xargs -I {} cursor --install-extension {}
```

## Manual restore (if no Claude Code yet)

```powershell
# 1. Copy settings
Copy-Item settings.json "$env:APPDATA\Cursor\User\settings.json" -Force
Copy-Item keybindings.json "$env:APPDATA\Cursor\User\keybindings.json" -Force

# 2. Install extensions
Get-Content extensions.txt | ForEach-Object { cursor --install-extension $_ }
```
