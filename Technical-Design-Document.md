# Index
- [Introduction](https://github.com/alexgesti/PROYECTO-2/wiki/Technical-Design-Document#introduction)
  - [Game Concept](https://github.com/alexgesti/PROYECTO-2/wiki/Technical-Design-Document#game-concept)
  - [Development Team](https://github.com/alexgesti/PROYECTO-2/wiki/Technical-Design-Document#development-team)
- [Technical Goals](https://github.com/alexgesti/PROYECTO-2/wiki/Technical-Design-Document#technical-goals)
- [Code Style](https://github.com/alexgesti/PROYECTO-2/wiki/Technical-Design-Document#code-style)
  - [Naming Conventions](https://github.com/alexgesti/PROYECTO-2/wiki/Technical-Design-Document#naming-conventions)
  - [Folder Management](https://github.com/alexgesti/PROYECTO-2/wiki/Technical-Design-Document#folder-management)
- [Third Party Tools](https://github.com/alexgesti/PROYECTO-2/wiki/Technical-Design-Document#third-party-tools)
- [External Libraries](https://github.com/alexgesti/PROYECTO-2/wiki/Technical-Design-Document#external-libraries)
- [Performance Budget](https://github.com/alexgesti/PROYECTO-2/wiki/Technical-Design-Document#performance-budget)
- [Build Delivery Method](https://github.com/alexgesti/PROYECTO-2/wiki/Technical-Design-Document#build-delivery-method)
- [Version List](https://github.com/alexgesti/PROYECTO-2/wiki/Technical-Design-Document#version-list)


# Introduction
The technical design document we specify the technical guidelines and procedures of our project.

- Code Editor: [Microsoft Visual Studio 2019](https://visualstudio.microsoft.com/es/)
- Programming Language: C, C++, XML
- Target Platform: PC
- Management Platform: [HacknPlan](https://app.hacknplan.com/) 
- Repository Platform: [GitHub](https://github.com/)
- [Project Repository](https://github.com/alexgesti/PROYECTO-2)

## Game Concept
Odd Space is an RPG with a top down view, where our protagonist has to go through some adventures in which he will face off some enemies in turn based combat, and make friends through them.

## Development Team
- Lead: [Alex Gesti](https://github.com/alexgesti)
- Manager: [Denis Deconinck](https://github.com/Denisdrk6)
- Designer: [Pol Pallarés](https://github.com/Zeta115)
- Artist: [Carles Garriga](https://github.com/FireAlfa), [Alex Gesti](https://github.com/alexgesti)
- Programmer: [Òscar Canales](https://github.com/Osvak), [Raul Cano](https://github.com/ercanon), [Carles Garriga](https://github.com/FireAlfa), [Pol Pallarés](https://github.com/Zeta115)

# Technical Goals
- ### Top-Down Tile maps
- ### Turn based combat
- ### Friendly UI
- ### Basic AI
- ### Different worlds to explore
- ### Animated Cutscenes
- ### Dungeons with mini challenges
- ### Particle System
- ### Scripted Dialogs
- ### Inventory System
- ### Scripted Battles
- ### Random Encounters
  To ensure that anyone can enjoy Odd Space, without being too difficult, we had the idea of having random encounters in specific locations so the player can grind levels if they can not progress in the game  properly. It also solves the problem of players going straight forward to finish the game, creating an artificial obstacle in the path. This is the logic behind the loop of this type of combats:


![Random Encounters](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/Wiki_Resources/TDD/RNG_encounters.png)


- ### Artificial Intelligence
For the enemies we developed a basic AI loop depending on their health

![AI](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/Wiki_Resources/TDD/Enem_%20ai.png)

# Code Style

## Naming Conventions

## Folder Management

# Third Party Tools

 ### Code Editor
 - [Microsoft Visual Studio 2019](https://visualstudio.microsoft.com/es/)
 - [Beyond Compare](https://www.scootersoftware.com/)

 ### Repository Platform
 - [GitHub](https://github.com/)

 ### Map Editor
 - [Tiled](https://www.mapeditor.org/)

 ### Sprite Editor
 - [Aseprite](https://www.aseprite.org/]

 ### Audio Editor
 - [rFXGen](https://raylibtech.itch.io/rfxgen)
 - [Adobe Audition CC 2019](https://www.adobe.com/es/products/audition.html)


# External Libraries
 - [Simple DirectMedia Layer](https://www.libsdl.org/)
 - [Electronic Arts Standard Template Library](https://github.com/electronicarts/EASTL)
 - [pugixml](https://pugixml.org/)

# Performance Budget
The game must not use more than 256 Mb of RAM and run at constant 60fps at a resolution of 1280x720px. This performance should be achieved by the Hardware Baseline.

## Hardware Baseline
Odd Space is PC exclusive at the moment.

### Minimum System Requirements
| Hardware      | Requirements  |
| ------------- |:-------------:|
|**Operating System**    | Windows 10 64-bit |
|**Processor**     | Intel Pentium N2840    |
|**Memory** | 256 MB     |
|**Graphics** | Intel HD Graphics      |
|**Storage**| 1GB   |
 
# Build Delivery Method
Builds will be available in our [GitHub Releases](https://github.com/alexgesti/PROYECTO-2/releases) page.
They will be ready some days before the official delivery so we can do some QA on the game.
The game will be updated as the team progressively improves it.


# Version List

## 0.5 Vertical Slice
- God mode
- Battle system
- Logo and title screen
- Save/Load states
- Main game menu
- Canteen screen

## 0.8 Alpha
- Screens transitions
- The states of all controls
- Options screen
- Dungeon screen
- Information menu
- Victory/Lose screens

## 1.0 Gold
- Game installer
- Gamepad configuration
- Pause menu
- The information menu is interactive
- Lose menu

