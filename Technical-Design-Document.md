# Index
- [Introduction](https://github.com/alexgesti/PROYECTO-2/wiki/Technical-Design-Document#introduction)
  - [Game Concept](https://github.com/alexgesti/PROYECTO-2/wiki/Technical-Design-Document/_edit#game-concept)
  - [Development Team](https://github.com/alexgesti/PROYECTO-2/wiki/Technical-Design-Document/_edit#development-team)
- [Technical Goals](https://github.com/alexgesti/PROYECTO-2/wiki/Technical-Design-Document/_edit#technical-goals)
- [Code Style](https://github.com/alexgesti/PROYECTO-2/wiki/Technical-Design-Document/_edit#code-style)
  - [Naming Conventions](https://github.com/alexgesti/PROYECTO-2/wiki/Technical-Design-Document/_edit#naming-conventions)
  - [Folder Management](https://github.com/alexgesti/PROYECTO-2/wiki/Technical-Design-Document/_edit#folder-management)
- [Third Party Tools](https://github.com/alexgesti/PROYECTO-2/wiki/Technical-Design-Document/_edit#third-party-tools)
- [External Libraries](https://github.com/alexgesti/PROYECTO-2/wiki/Technical-Design-Document/_edit#external-libraries)
- [Performance Budget](https://github.com/alexgesti/PROYECTO-2/wiki/Technical-Design-Document/_edit#performance-budget)
- [Build Delivery Method](https://github.com/alexgesti/PROYECTO-2/wiki/Technical-Design-Document/_edit#build-delivery-method)
- [Version List](https://github.com/alexgesti/PROYECTO-2/wiki/Technical-Design-Document/_edit#version-list)


# Introduction
The technical design document we specify the technical guidelines and procedures of our project.

- Code Editor: [Visual Studio 2019](https://visualstudio.microsoft.com/es/)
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

# External Libraries

# Performance Budget
 
# Build Delivery Method

# Version List