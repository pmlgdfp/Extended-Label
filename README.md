# Extended Label

Everything about a flight in a black box.

**English** · [Português](README.pt.md) · [Download](download) · [Manual in PDF](manual/Extended-Label-Manual-EN.pdf)

![Extended Label](images/extended-label.png)

## Install and use, in short

1. Download [`Extended-Label-Setup.exe`](download/Extended-Label-Setup.exe?raw=true), close EuroScope and open the installer. Choose the **Plugins** folder of the package of your vACC.
2. Open EuroScope: **OTHER SET** > **Plug-ins...** > **Load** > **Extended-Label.dll**. In the same window, move your displays to the list **Allowed to draw on types**.
3. The window appears on the radar. Type `.LFREXT` and press <kbd>Enter</kbd> to close it or open it again.

## Introduction

### What it is

The **Extended Label** opens when you click an aircraft and shows the plan, the levels, who has it and the route.

### What it is for

- See the whole flight without opening the flight plan.
- Write a text that appears in the lists.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.

## Installation

### What there is to download

Everything is on the project page, in the folder [`download`](download). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`Extended-Label-Setup.exe`](download/Extended-Label-Setup.exe?raw=true) | Installer. This is the easiest way. |
| [`Extended-Label.zip`](download/Extended-Label.zip?raw=true) | The plug-in, this manual and the licences, to copy by hand. |
| [`Extended-Label.dll`](download/Extended-Label.dll?raw=true) | Only the plug-in. |

### With the installer

1. Close EuroScope.
2. Open **Extended-Label-Setup.exe**. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. Choose the **Plugins** folder of the package of your vACC, inside the EuroScope folder (for example, `EuroScope\LPPC\Plugins`).
4. Press **Install** and wait until it ends.

### By hand

1. Close EuroScope.
2. Copy **Extended-Label.dll** to the **Plugins** folder of the package of your vACC. Do not rename the file: the name tells the plug-in which part to switch on.

### Loading the plug-in in EuroScope

1. Open EuroScope and press **OTHER SET**, then **Plug-ins...**
2. Press **Load** and choose **Extended-Label.dll**.
3. Click **Extended Label** in the list at the top. Below it, move the displays where you want to see it (for example, **Standard ES radar screen**) from the list **Forbidden to draw on types** to the list **Allowed to draw on types**, with the **<<** button.
4. Press **Close**. When you close EuroScope, accept saving the profile.

> [!TIP]
> You can have several parts loaded at the same time: they join by themselves and do not disturb each other. If you want all of them at once, use the project **Radar-Tools**, which has everything in one file.

### Updating and removing

**To update:** close EuroScope and install over it, or replace **Extended-Label.dll** with the new one. The positions of the windows are kept.

**To remove:** in **OTHER SET** > **Plug-ins...**, select **Extended Label**, press **Unload** and delete the file. EuroScope goes back to what it was: none of its files are changed.

## The window

### The lines of the box

![The lines of the box](images/extended-label-numbered.png)

| No. | What it is |
|---|---|
| **1** | Callsign, type and wake category, assigned squawk, received squawk and mode. |
| **2** | Level, arrow, cleared level, exit level, speed, exit point, destination and requested level. |
| **3** | Exit level, given heading and speed, and the state: **ASSU** and who has it, COOR, NOTI, TRAN, REDU or FREE. |
| **4** | Selected level, present heading, speed in tens, climb or descent, Mach and QNH. |
| **5** | Radio name of the airline. |
| **6** | Departure and time, destination and duration, route and RMK. |
| **7** | **OP_TEXT2**: click to write. |

## Step by step

### Opening the box

1. Click the aircraft on the map, or the callsign in a list.
2. To keep it open or closed, type `.LFREXT`.

### Writing a text

1. Click **OP_TEXT2**.
2. Type, for example `Q29`, and press <kbd>Enter</kbd>.
3. The text stays on that line, above the callsign and in the **TEXT2** column of the lists. To remove it, delete it and press <kbd>Enter</kbd>.

> [!NOTE]
> A field without a value shows its own name. **DBPS** means that the pilot's pressure setting is not known.

## Commands

| Command | What it does |
|---|---|
| `.LFREXT` | Opens or closes the box. |

## If something goes wrong

| Problem | What to do |
|---|---|
| Nothing appears on the radar. | In **OTHER SET** > **Plug-ins...** check that the display you are using is in the list **Allowed to draw on types**. |
| EuroScope says that it cannot load the plug-in. | Right-click the `.dll` file > **Properties** > tick **Unblock** > **OK**. Windows blocks files that come from the internet. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/Extended-Label/issues) with the EuroScope version, what you did and what appeared. A picture of the screen helps a lot.

## Source code

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `mod199.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh Extended-Label
```

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
