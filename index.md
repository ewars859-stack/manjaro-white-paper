# Installation, updating, and removal problems involving Python 3.11, OpenShot, and DaVinci Resolve account for eight of fourteen Manjaro Third-Party Software discussions, while loading and startup problems involving AppImage Launcher, PCSX2, and VSCodium account for eight of thirteen AppImage discussions. 

Given the limited time and resources available to Manjaro developers, identifying recurring technical issues within the Manjaro Third-Party Software forum is necessary for helping developers determine which software applications and technical problems warrant greater attention. This white paper examines discussion topics from the Manjaro Third-Party Software forum, delivered in the category and AppImage entity search tables (TAB1 and TAB2). The analysis identifies which technical problem categories occur most frequently in the sampled discussions and their associated named entities. Installation, updating, and removal issues are the largest problem category, accounting for eight of the fourteen discussions in the category search sample. The AppImage search sample revealed that loading and startup issues dominate eight of the thirteen discussions, with nine named entities in the corresponding logic tree.

> *Reply counts register discussion activity and may serve as provisional indicators of user interest or support demand. They do not independently establish the frequency, severity, or technical significance of reported problems. The priorities identified in this analysis are therefore candidates for further investigation, not recommendations for resource allocation. Engineering expertise and operational evidence are required to assess their significance and determine appropriate responses.*

---

## Installation, updating, and removal problems account for eight of fourteen Manjaro-Third Party Software discussions, involving Python 3.11, OpenShot, KWin, DaVinci Resolve, Manjaro Linux, ThermalRight, Sudo, Linuxtrack, and Wine-Bridge. 

To determine which technical issues warrant further investigation, Manjaro developers must identify which categories of technical problems recur most frequently in forum discussions. The Manjaro Third-Party Software category search sample contains fourteen discussion topics relating to application and technical problems. The sample represented in TAB1 raises the question of which technical problem category occurs most frequently among these discussion topics. Installation, updating, and removal problems were recorded as the most frequent problem category, appearing in eight discussions and involving nine named entities in DIA1.

| Sample Number | Topic | Replies | Views | Tags | Named Entity 1 | Named Entity 2 | Named Entity 3 | Problem |
|---|---|---|---|---|---|---|---|---|
| 49 | Appimage load error (Shotcut) | 38 | 638 | | AppImage | Shotcut | | Loading / startup |
| 49 | Is it possible to install and run Python 3.11 script in a virtual environment? | 17 | 3137 | plasma | Python 3.11 | | | Installation / updating / removal |
| 51 | Are there instructions for how to build from source when a package is not in the repository? | 15 | 834 | | | | | Installation / updating / removal |
| 2 | Freecad appimage fails to start after update | 13 | 227 | | FreeCAD | AppImage | | Loading / startup |
| 34 | Cannot build OpenShot | 12 | 487 | | OpenShot | | | Installation / updating / removal |
| 56 | How do I install the "debug package" of kwin? | 12 | 224 | plasma | KWin | | | Installation / updating / removal |
| 81 | Burn bootable Windows 10 ISO image to USB stick with dd? | 11 | 2681 | | Windows 10 | dd | | Incorrect output / behaviour |
| 39 | How do I install Davinci Resolve on Manjaro Linux? | 11 | 1038 | | DaVinci Resolve | Manjaro Linux | | Installation / updating / removal |
| 16 | Zombied programs refuse to close with SIGKILL/SIGCHLD | 11 | 195 | | SIGKILL | SIGCHLD | | Freezing / unresponsiveness |
| 50 | ThermalRight AIO .exe software | 10 | 3019 | | ThermalRight | | | Installation / updating / removal |
| 88 | Dropbox missing from package manager | 9 | 411 | | Dropbox | | | Recognition / detection |
| 18 | Sudo: timed out - how to install without rebuilding? | 9 | 254 | update; kernel; aur; gnome-shell; github | Sudo | | | Installation / updating / removal |
| 20 | Linuxtrack installation won't build Wine-Bridge | 7 | 872 | | Linuxtrack | Wine-Bridge | | Installation / updating / removal |
| 60 | Can't use ImageMagick from Ruby: uhdr lib problem | 7 | 218 | | ImageMagick | Ruby | uhdr | Incorrect output / behaviour |

  

> **TAB1: Third-Party Software category sample results ranked by number of replies, with named entities and problem states derived from subject lines.**

 
```
└── Third-Party Software Category Search Results/
    ├── Installation/Updating/Removal/
    │ ├── Python 3.11
    │ ├── OpenShot
    │ ├── KWin
    │ ├── DaVinci Resolve
    │ ├── Manjaro Linux
    │ ├── ThermalRight
    │ ├── Sudo
    │ ├── Linuxtrack
    │ └── Wine-Bridge
    ├── Loading/Startup/
    │ ├── AppImage
    │ ├── Shotcut
    │ └── FreeCAD
    ├── Incorrect Output/Behaviour/
    │ ├── Windows 10
    │ ├── dd
    │ ├── ImageMagick
    │ ├── Ruby
    │ └── uhdr
    ├── Freezing/Unresponsiveness/
    │ ├── SIGKILL
    │ └── SIGCHLD
    └── Recognition/Detection: Dropbox

```

> **DIA1: Relationships between named entities and problem states, derived from the third-party software category sample, organized according to the smaller of the two sets.**

 
---

## Loading and startup problems account for eight of thirteen sampled AppImage discussions, involving AppImage Launcher, PCSX2, VSCodium, Bauh, as well as technical components libwebkit2gtk-4.0.so.37, libgio, libicuuc.so.76, and kioslave5.

  
The variety of technical issues reported by AppImage users makes it difficult for Manjaro developers to determine which problems warrant further investigation. The Manjaro Third-Party Software AppImage entity search sample identified thirteen discussion topics related to software and technical problems. The sample presented in TAB2 raises the question of which technical problem category occurs most frequently among the AppImage entity search results. The findings reveal that loading and startup problems represent the most frequent problem category among the thirteen AppImage discussions.


| Sample Number | Topic | Replies | Views | Activity | Tags | Named Entity 1 | Named Entity 2 | Named Entity 3 | Problem |
|---|---|---|---|---|---|---|---|---|---|
| 7 | Appimage - error while loading shared libraries: libwebkit2gtk-4.0.so.37 | 16 | 9106 | 3/27/2024, 7:40:25 AM | appimage | AppImage | libwebkit2gtk-4.0.so.37 | | Loading / startup |
| 23 | Continuous coredumps from appimagelauncherd | 9 | 2617 | 12/18/2020, 8:50:21 PM | plasma; appimage | AppImage Launcher | | | Crashing |
| 11 | How do I start appimages from the terminal (shortcut in /usr/bin)? | 9 | 4136 | 8/7/2023, 8:22:18 PM | xfce | AppImage | /usr/bin | | Unclear / Unspecified |
| 14 | AppImage not working - App opens for around 2-3 seconds the closes | 4 | 4281 | 9/18/2022, 3:18:46 PM | appimage | AppImage | | | Crashing |
| 4 | Pcsx2 appimage (execv error: No such file or directory) | 2 | 944 | 11/19/2024, 3:52:51 AM | appimage | PCSX2 | AppImage | | Loading / startup |
| 9 | Many errors with musescore | 1 | 394 | 9/14/2023, 5:03:14 AM | appimage | MuseScore | | | Incorrect output / behaviour |
| 16 | VSCodium AppImage won't launch; symbol lookup error; libgio | 1 | 2617 | 9/28/2021, 11:57:17 AM | qt; appimage | VSCodium | AppImage | libgio | Loading / startup |
| 25 | Bauh seems to get hung up on Appimage "Checking symlinks" when starting up | 1 | 1023 | 9/9/2020, 3:02:09 PM | xfce; appimage | Bauh | AppImage | | Loading / startup |
| 2 | Appimage will not launch, missing "libicuuc.so.76" | 0 | 110 | 12/9/2025, 2:49:02 PM | appimage | AppImage | libicuuc.so.76 | | Loading / startup |
| 10 | AppImage can't find hicolor icon theme | 0 | 590 | 8/12/2023, 11:30:17 AM | appimage | AppImage | hicolor icon theme | | Crashing |
| 12 | Can't open appimage (memory violation or kioslave5 issues) | 0 | 608 | 7/31/2023, 4:33:44 AM | plasma; appimage | AppImage | kioslave5 | | Loading / startup |
| 19 | Appimagelauncher not starting | 0 | 2498 | 7/2/2021, 4:39:13 PM | gnome; appimage | AppImage Launcher | | | Loading / startup |
| 20 | Problem in running AppImages after uninstalling AppImageLauncher | 0 | 918 | 4/16/2021, 1:26:15 PM | appimage | AppImage | AppImage Launcher | | Loading / startup |

 
> **TAB2: Third-Party Software entity sample results ranked by number of replies, with named entities and problem states derived from subject lines.**

 
---

 
## Loading and startup problems are associated with nine distinct software and technical components, including AppImage, AppImage Launcher, PCSX2, VSCodium, Bauh, libwebkit2gtk-4.0.so.37, libgio, libicuuc.so.76, and kioslave5, exceeding all other problem categories in the AppImage sample.

 
To better understand the scope of reported AppImage problems, Manjaro developers must identify which software applications and technical components are associated with each problem category. The Manjaro Third-Party Software AppImage search results are organized into a logic tree (DIA2) that groups named entities by their respective problem categories. DIA2 introduces the question of which technical problem category contains the greatest number of named entities. The logic tree establishes loading and startup problems to be the largest category, containing nine named entities.

 
```
└── Third-Party Software Entity Search Results/
    ├── Loading/startup/
    │ ├── AppImage
    │ ├── AppImage Launcher
    │ ├── libwebkit2gtk-4.0.so.37
    │ ├── PCSX2
    │ ├── VSCodium
    │ ├── libgio
    │ ├── Bauh
    │ ├── libicuuc.so.76
    │ └── kioslave5
    ├── Crashing/
    │ ├── AppImage
    │ ├── AppImage Launcher
    │ └── Hicolor icon theme
    ├── Unclear/Unspecified/
    │ ├── AppImage
    │ └── /usr/bin
    └── Incorrect output/behaviour: MuseScore

```

> **DIA2: Relationships between named entities and problem states, derived from the third-party software AppImage entity search sample, organized according to the smaller of the two sets.**
