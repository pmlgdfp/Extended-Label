# Extended Label

Everything about a flight in a black box.

**English** · [Português](README.pt.md) · [Download](https://github.com/pmlgdfp/Extended-Label/releases/latest) · [Manual in PDF](manual/Extended-Label-Manual-EN.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Extended-Label/total?label=downloads)

![Extended Label](images/extended-label.png)

## Install and use, in short

1. Download [`Extended-Label-Quick.exe`](https://github.com/pmlgdfp/Extended-Label/releases/latest/download/Extended-Label-Quick.exe), close EuroScope and double-click it. It installs everything by itself.
2. Open EuroScope: it is already on.
3. The window appears on the radar. Type `.LFREXT` and press <kbd>Enter</kbd> to close it or open it again.

There is also the normal installer, the `.zip` and the single files: see [Installation](#installation).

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

Everything is on the project page, in [Releases](https://github.com/pmlgdfp/Extended-Label/releases/latest). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`Extended-Label-Quick.exe`](https://github.com/pmlgdfp/Extended-Label/releases/latest/download/Extended-Label-Quick.exe) | Quick. Double-click it and it is done: it finds EuroScope, installs the tool and switches it on. Double-click it again to take it out. |
| [`Extended-Label-Setup.exe`](https://github.com/pmlgdfp/Extended-Label/releases/latest/download/Extended-Label-Setup.exe) | Normal. Installer where you choose the folder. |
| [`Extended-Label.zip`](https://github.com/pmlgdfp/Extended-Label/releases/latest/download/Extended-Label.zip) | The plug-in, this manual and the licences, to copy by hand. |
| [`Extended-Label.dll`](https://github.com/pmlgdfp/Extended-Label/releases/latest/download/Extended-Label.dll) | Only the plug-in. |

### The quick way

1. Close EuroScope.
2. Double-click **Extended-Label-Quick.exe** and accept the permission request of Windows. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. When it says **Done**, open EuroScope: **Extended Label** is already on in every profile of the package of your vACC.

> [!TIP]
> To take it out, open **Extended-Label-Quick.exe** again and answer **Yes**. If the vACC sends a new package and the tool no longer appears, open it too: it switches the tool on again.

### The normal way, with the installer

1. Close EuroScope.
2. Open **Extended-Label-Setup.exe**.
3. Choose the **Plugins** folder of the package of your vACC, inside the EuroScope folder (for example, `EuroScope\LPPC\Plugins`).
4. Press **Install** and wait until it ends. Then load the plug-in in EuroScope, as shown below.

### By hand

1. Close EuroScope.
2. Copy **Extended-Label.dll** to the **Plugins** folder of the package of your vACC. Do not rename the file: the name tells the plug-in which part to switch on.

### Loading the plug-in in EuroScope

Only for the normal way and by hand. The quick way already does this.

1. Open EuroScope and press **OTHER SET**, then **Plug-ins...**
2. Press **Load** and choose **Extended-Label.dll**.
3. Click **Extended Label** in the list at the top. Below it, move the displays where you want to see it (for example, **Standard ES radar screen**) from the list **Forbidden to draw on types** to the list **Allowed to draw on types**, with the **<<** button.
4. Press **Close**. When you close EuroScope, accept saving the profile.

> [!TIP]
> You can have several parts loaded at the same time: they join by themselves and do not disturb each other. If you want all of them at once, use the project **Radar-Tools**, which has everything in one file.

### Updating and removing

**To update:** open **Extended-Label-Quick.exe** of the new version, or close EuroScope and install over it. The positions of the windows are kept.

**To remove:** open **Extended-Label-Quick.exe** again and answer **Yes**. By hand: in **OTHER SET** > **Plug-ins...**, select **Extended Label**, press **Unload** and delete the file. EuroScope goes back to what it was.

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

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `core/parts.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh Extended-Label
```

The installers are in [`installer`](installer) (NSIS). [`plugon.cpp`](installer/plugon.cpp) is what switches the plug-ins on in the EuroScope profiles.

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
