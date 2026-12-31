# FanDeck

Fan control for Windows that you don't have to be an expert to use.

Fine-tuning your fans often means working through software packed with technical terms and settings. If you aren't well versed in all that, it is easy to get lost. FanDeck was made to bridge that gap: pick a fan, drag a graph, and see the temperature, speed and RPM as it happens. The finer controls are there when you want them, and out of the way when you don't.

- Set CPU, graphics card and case fans by temperature graph, fixed percentage or RPM
- Recognises and names your fans, so setting up takes one question and one choice
- See the last hour of temperatures and speeds, and why a fan sped up
- Save up to five profiles for each fan
- Make it yours with ten colour themes, or choose every colour yourself

![FanDeck showing a fan graph](pictures/fandeck.png)

FanDeck is a personal project. It works with motherboards and graphics cards that [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) can control, though not every one has been tried. Changing fan speeds is at your own risk.

## Install

**Recommended: the setup.** It can start with Windows and update itself.

1. Install the [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0).
2. Download `FanDeck-Setup` from [Releases](https://github.com/baramundix/FanDeck/releases) and run it. If the [PawnIO](https://pawnio.eu) driver is missing, which motherboard fans need, it offers to install that too.

**Or the portable version.** Download `FanDeck-Portable` from the same page and run it from any folder. It has .NET built in, but still needs PawnIO for motherboard fans. Its settings go in a `FanDeck data` folder beside it. It can't start with Windows, and it tells you about new versions instead of installing them. Keep it somewhere only you can change, because it runs with admin rights.

Windows may warn that it doesn't recognise the app, because FanDeck has no paid code-signing certificate. FanDeck asks for admin rights every time you open it, because Windows only allows fan control with them.

## Your first few minutes

The first time you open FanDeck, it asks whether your CPU is cooled by air or water, and shows the fans it recognised. Then you pick **Silent**, **Balanced** or **Turbo** for all of them. You can run it again from **Settings > Fans**.

![The fans FanDeck recognised, already named](pictures/setup.png)

FanDeck goes by the connector a fan is plugged into, and it knows the connector names of many motherboards. It can't see where a fan sits in the case, and fans that share a connector count as one. If a name is wrong, change it. **Help me find it** speeds a fan up and down in a steady rhythm, so you can pick it out.

Water pumps stay on Automatic. With water cooling, so does anything that might be the pump, until you say what it is.

## Modes

- **Automatic**: the motherboard or graphics driver is in charge. Every fan starts here.
- **Graph**: drag points to set speed by temperature. Double-click adds a point, right-click removes one.
  - **Fine-tune**, under the graph, has exact values for a point, the steps points move in (0.1%, 1%, 5% or 10%), and **Ramp up** and **Ramp down**. The ramps set how quickly the fan follows the graph, from Gentle to Instant. Overheating always goes straight to 100%.
  - **Follows** chooses the temperature behind the graph: CPU, graphics card or whichever is hotter. If your hardware reports them, you can also pick a single sensor, such as one CPU die (CCD), the graphics card's hot spot or its memory.
- **Percentage**: a fixed share of full power.
- **RPM**: a target speed. FanDeck adjusts the power until the fan reaches it.

**Find this fan** spins a fan at full speed for a few seconds, so you can see which one it is and rename it.

RPM figures marked ≈ are estimates. They turn exact as FanDeck sees the fan run at that speed.

![Fine-tune, open under the graph](pictures/fine-tune.png)

## History

**History**, at the bottom left, shows temperatures and fan speeds for up to the last hour. Under the graphs, each time a fan sped up is listed with the reason, such as the CPU getting hotter or a setting you changed. It is kept only while FanDeck is running, and nothing is sent anywhere.

![History, with the reasons fans sped up](pictures/history.png)

## Profiles

Each fan has five profiles above its graph. A profile keeps the graph, the sensor it follows and its ramps. The active one is filled in and ticked; greyed names are still empty.

- Click a profile to make it active. Clicking an empty one saves the current graph there.
- After changing the graph, press **Save to Profile 1** (or whichever is active). The arrow beside it saves to a different profile.
- **More** renames or clears the active profile, or saves the graph to another one.
- **Silent**, **Balanced** and **Turbo** are starting points. Turbo runs the fans fastest for the lowest temperatures.

## Colours

**Settings > Display** has ten ready-made themes, among them Midnight, Paper, Forest and Ember. Start from one and change any colour you like; your own mix is kept as **Yours**. Or keep FanDeck's own look, light or dark, and choose just its colour. **Tint the background** gives the whole window a hint of it. To go further, **Choose every colour myself** sets the buttons, graph line, background, side panel, boxes and text separately. Colours that would be hard to read are adjusted just enough.

| ![Midnight theme](pictures/theme-midnight.png) | ![Paper theme](pictures/theme-paper.png) | ![Forest theme](pictures/theme-forest.png) |
|:---:|:---:|:---:|
| **Midnight** | **Paper** | **Forest** |
| ![Ember theme](pictures/theme-ember.png) | ![Arctic theme](pictures/theme-arctic.png) | ![Blossom theme](pictures/theme-blossom.png) |
| **Ember** | **Arctic** | **Blossom** |
| ![Graphite theme](pictures/theme-graphite.png) | ![Grape theme](pictures/theme-grape.png) | ![Matrix theme](pictures/theme-matrix.png) |
| **Graphite** | **Grape** | **Matrix** |

Each one is only a starting point. Every colour can be changed:

![Choosing a theme and colours in Settings](pictures/colours.png)

## Closing and quitting

- **Closing the window** keeps FanDeck running in the tray.
- **Quit and keep my profile running** removes the window and tray icon, but FanDeck keeps controlling the fans in the background. Open FanDeck again to change or stop it.
- **Quit and return fans to automatic** stops FanDeck completely.

After a restart, profiles only come back if **Start with Windows** is on, in Settings.

## Safety

- A controlled motherboard fan goes to 100% if the CPU reaches 92°C (198°F). GPU fans do the same at 86°C (187°F).
- If a temperature can't be read, the fan goes to 100%.
- Motherboard fans never go below 20%, and GPU fans never go below the card's own minimum.
- During an update, fans hold their speed for the few seconds FanDeck needs to restart. If the CPU or graphics card is very hot at that moment, the motherboard or graphics driver takes over instead.
- If FanDeck crashes, it restarts itself. If it keeps crashing, motherboard fans go to 100% until you restart the PC.
- Leave water pumps on Automatic.
- If something closes FanDeck by force, a fan can stay at its last speed. Restart the PC to give it back to the motherboard.

Other fan software can control the same fans. FanDeck shows a warning when something overrides it.

## Updates

FanDeck checks this repository's releases and tells you when there is a new version. You choose when to install it, or let FanDeck install it while its window is closed (Settings, off by default). Updates without FanDeck's own signature are refused, and if a new version doesn't start properly, FanDeck goes back to the one before.

## Credits

FanDeck stands on other people's work:

- [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) (MPL-2.0) reads the sensors and sets the fan speeds.
- [PawnIO](https://pawnio.eu) is the driver that gives access to the motherboard. It is installed separately, from its own page.

The licences of everything FanDeck includes are in the app, under **Settings > About**.

## Licence

Copyright (c) 2026-2027 baramundix. All rights reserved. You may download and use FanDeck for free. You may not copy, change, sell or share its code, or pass on changed versions, without permission.

These terms do not apply to LibreHardwareMonitor or the other libraries FanDeck includes, which keep their own licences.
