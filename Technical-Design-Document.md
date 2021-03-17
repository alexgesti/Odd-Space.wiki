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

***

# Introduction
The technical design document will specify the technical guidelines and procedures of our project.

- Code Editor: [Microsoft Visual Studio 2019](https://visualstudio.microsoft.com/es/)
- Programming Language: C, C++, XML
- Target Platform: PC
- Management Platform: [HacknPlan](https://app.hacknplan.com/) 
- Repository Platform: [GitHub](https://github.com/)
- [Project Repository](https://github.com/alexgesti/PROYECTO-2)

## Game Concept
Odd Space is an RPG with a top down view, where our protagonist has to go through some adventures in which he will face off some enemies in turn based combat, and make friends through them.

## Development Team
- Leader: [Alex Gesti](https://github.com/alexgesti)
- Manager: [Denis Deconinck](https://github.com/Denisdrk6)
- Designer: [Pol Pallarés](https://github.com/Zeta115)
- Artists: [Carles Garriga](https://github.com/FireAlfa), [Alex Gesti](https://github.com/alexgesti)
- Programmers: [Òscar Canales](https://github.com/Osvak), [Raul Cano](https://github.com/ercanon), [Carles Garriga](https://github.com/FireAlfa), [Pol Pallarés](https://github.com/Zeta115)

# Technical Goals
- #### Top-Down Tile maps
- #### Turn based combat
- #### Friendly UI
- #### Basic AI
- #### Different worlds to explore
- #### Animated Cutscenes
- #### Dungeons with mini challenges
- #### Particle System
- #### Scripted Dialogs
- #### Inventory System
- #### Scripted Battles
- #### Random Encounters
  To ensure that anyone can enjoy Odd Space, without it being too difficult, we had the idea of having random encounters in specific locations so that the player can grind levels if they can not progress through the game properly. It also solves the problem of players going straight forward to finish the game, creating an artificial obstacle in the path. This is the logic behind the loop of this type of combats:


![Random Encounters](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/TDD/RNG_encounters.png)


- #### Artificial Intelligence
For the enemies we developed a basic AI loop depending on their health:

![AI](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/TDD/enem_%20ai.png)

# Code Style
The programming languages used are C, C++ and XML.
## Naming Conventions
The names used expresses their purpose.

`int enemyHp` -> Expresses the health of an enemy

#### Define
The Screaming Snake case used for the defines is a variant of the Snake case where all letters are capital letters.

`#define WINDOW_H`

#### Variables
We used the Camel case, the most common style.

`int enemyHp`

#### Functions
The style used in the functions is the Pascal case, a cleaner variant of the Camel case. 
In this style, the first letter of the name is a capital letter. 

`void Draw();`

#### Struct
We used the Snake case: the words are separated by “_”.

```
struct pirate_enemy
{
}
```

#### Curly Brackets
The brackets should be under its respective part of the code.

```
 if (a < b)
{
something;
} 
```

## Folder Management
Files are organized in folders according to its function. 
Files and folders names express their purpose.

#### Project Folder
Folders use Camel case and files use Snake case.
```
-> characters
   -> mainCharacter
	-> spritesheet_main_character.png
   -> oldMan
        -> spritesheet_old_man.png
```

# Third Party Tools

### Code Editor
 - [Microsoft Visual Studio 2019](https://visualstudio.microsoft.com/es/)
    - Owner: Microsoft
    - Explanation of use: coding and creation of the project
    - File type: .sln, .dll, .lib, .c, .cpp, .h, .exe, ...

 - [Beyond Compare](https://www.scootersoftware.com/)
    - Owner: Scooter Software
    - Explanation of use: compare various folders or code files
    - File type: NONE

 ### Repository Platform
 - [GitHub](https://github.com/)
    - Owner: Microsoft
    - Explanation of use: project organization, working platform and repository management
    - File type: NONE

 ### Map Editor
 - [Tiled](https://www.mapeditor.org/)
    - Owner: Thorbjørn Lindeije
    - Explanation of use: map creation and edition
    - File type: .tmx, .xml

 ### Sprite Editor
 - [Aseprite](https://www.aseprite.org/)
    - Owner: David Capello
    - Explanation of use: creation, edition and animation of sprites
    - File type: .png

 ### Audio Editor
 - [rFXGen](https://raylibtech.itch.io/rfxgen)
    - Owner: Raylib Technologies
    - Explanation of use: creation of randomly generated FX
    - File type: .wav

 - [Adobe Audition CC 2019](https://www.adobe.com/es/products/audition.html)
    - Owner: Adobe Creative Cloud
    - Explanation of use: creation and modification of audio files
    - File type: .ogg, .wav

### Organization
- [HacknPlan](https://hacknplan.com/)
    - Owner: Christian Estévez López
    - Explanation of use: organize tasks individually with fully detailed information
    - File type: NONE

# External Libraries
 - [Simple DirectMedia Layer](https://www.libsdl.org/)
 - [Electronic Arts Standard Template Library](https://github.com/electronicarts/EASTL)
 - [pugixml](https://pugixml.org/)

# Performance Budget
The game must not use more than 256 MB of RAM and run at constant 60fps at a resolution of 1280x720px. This performance should be achieved by the Hardware Baseline.

## Hardware Baseline
Odd Space is PC exclusive at the moment.

### Minimum System Requirements
| Hardware      | Requirements  |
| ------------- |:-------------:|
|**Operating System**    | Windows 10 64-bit |
|**Processor**     | Intel Pentium N2830 / AMD A6-7000    |
|**Memory** | 256 MB     |
|**Graphics** | Intel HD Graphics / Radeon R4 series      |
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

***
Go [Up](https://github.com/alexgesti/PROYECTO-2/wiki/Technical-Design-Document) or return [Home](https://github.com/alexgesti/PROYECTO-2/wiki)