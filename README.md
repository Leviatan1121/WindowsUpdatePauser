# <div align="center">Windows Update Pauser</div>

<div align="center">

| <br><p align="center">**Windows Update Pauser** is a script to pause<br>automatic updates, you choose for how long.<br><br>Download the file, run it, choose your<br>preferred option and you are set!</p> | ![screenshot.png](screenshot.png) |
| :--- | :---: |

</div>

## How it works

The script uses Windows' built-in pause registry key. When enabled at startup, it runs every boot and reapplies a 7-day pause, so updates stay paused until you decide otherwise.

You can also pause for a custom duration (weeks, months, or years) from the menu without enabling at startup, or resume updates from the menu without disabling the script.

Need a one-off update? Use **Resume updates** in the menu or do it manually from Windows Update; the pause will be removed. If the script is enabled at startup, it will keep pausing on the next boot.

Want to stop pausing altogether? Disable the script from the menu; it won't run at startup, the pause will be removed and updates will resume.

## Features

- **Enable / Disable for current user** — Label depends on current state. Only your user is affected.
    - Enable: puts the script in your Startup folder so it runs every time you sign in.
    - Disable: removes the script from Startup.
- **Enable / Disable for all users** — Same, but for every user on the PC. Requires administrator rights.
- **Resume updates** — Resumes the updates by removing the current registry setting. The script stays in Startup if it was enabled (so it will reapply the pause on the next boot).
- **Pause updates for ...** — Submenu to pause for a custom duration: weeks, months, or even years! Applies the pause immediately; no need to enable at startup.

<div align="center">

|![screenshot-pausefor.png](screenshot-pausefor.png)|
|:--:|

</div>

<br>

*\* Options 1 and 2 show "Enable" or "Disable" depending on whether the script is already in that Startup folder.<br>Any disable removes the current pause (updates will resume). For "disable current user", updates only resume if the script is not also enabled for all users.*

## Usage

Download the [Latest Release](https://github.com/Leviatan1121/WindowsUpdatePauser/releases/latest/download/WindowsUpdatePauser.bat) and run the `.bat` file like any other executable file.<br>Double-click, choose your option, and you're done.

**Requirements:** Windows 10 or later. The "all users" option requires running as administrator when prompted.
