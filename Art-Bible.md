# Index
- [Introduction](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#introduction)
- [Format](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#format)
  - [Sprite Size](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#sprite-size)
  - [Naming Convention](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#naming-convention)
  - [Color options](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#color-options)
- [Art Style and Level of Detail](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#art-style-and-level-of-detail)
- [Camera Position](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#camera-position)
- [Color Palettes](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#color-palettes)
  - [Main Character](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#main-character)
  - [Space Pirates](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#space-pirates)
  - [Head Chef](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#head-chef)
  - [Old Captain](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#old-captain)
  - [Drunk Men](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#drunk-men)
  - [Bat](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#bat)
  - [Rat](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#rat)
  - [Giant Rat Boss](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#giant-rat-boss)
  - [Fancy Ship](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#fancy-ship)
  - [Rusty Ship](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#rusty-ship)
- [Character Design](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#character-design)
  - [Main Character](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#main-character-1)
  - [Old Captain](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#old-captain-1)
  - [Rat enemies](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#rat-enemies)
- [Environment Design](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#environment-design)
  - [Mood Boards](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#mood-boards)
    - [Ships](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#ships)
    - [Space Bar](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#space-bar)
    - [Dungeon](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#dungeon)
  - [Level Sketches](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible#level-sketches)

***

# Introduction
This document defines the Art Style for the game Odd Space and must be followed during the creation of assets and their design. 
A set of guidelines and pillars will be shown in this document to define the art for the characters, the environments and the UI.


# Format
## Sprite Size
- **Characters, NPCs, Enemies:** 64x64px or 48x48px
- **Weapons, Armor, Objects, Key objects:** 32x32px
- **Buildings, Vehicles, Props, Background:** 48x48px
## Naming Convention
“m” stands for “map”, it is used for sprites that will be used in the map.
“c” stands for “combat”, it is used for sprites that will be used during combat scenes.
“w” stands for “world”, it is used for sprites that will be used in the world.
“mn” stands for “menu”, it is used for sprites that will be used in menus like start or pause.
“XX” is the number of the current file version.

- **Characters:** char_name_vXX_w/c
- **NPCs:** npc_name_vXX_w/c
- **Enemies:** nme_name_vXX_w/c
- **Weapons:** wpn_name_vXX
- **Armor:** arm_name_vXX
- **Objects:** obj_name_vXX
- **Key objects:** kobj_name_vXX
- **Buildings:** bld_name_vXX
- **Vehicles:** vhe_name_vXX_m/w
- **Props:** prop_name_vXX_m/c/w
- **Background:** bg_name_vXX_m/c/w/mn
- **User Interface:** ui_name_vXX_m/c/w/mn

## Color options
RGB will be used for all digital content (sprites, textures, particles, logos, promotional art).
CMYK will be used for printable art (posters, promotional art).


# Art Style and Level of Detail
The game will have a 2D Pixel Art Style. To allow the development to advance at a decent speed, the target level of detail of the sprites we produce is going to be medium. Nonetheless, the asset packs we can obtain will allow the game to have a higher level of detail in things such as the environment or the props.

Below are examples of low level of detail and high level of detail, which we are going to try to avoid as much as possible to keep the consistency.

![Superbrothers](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/superbrothers.png)
>*Superbrothers: Sword and Sorcery (2011)*

![Coffee Talk](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/coffee_talk.png)
>*Coffee Talk (2020)*

Instead, we will use a point in the middle, such as the following examples:

![Starbound](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/starbound.png)
>*Starbound (2016)*

![Dead Cells](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/dead_cells.png)
>*Dead Cells (2018)*

![Skul: The Hero Slayer](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/skul_the_hero_slayer.png)
>*Skul: The Hero Slayer (2021)*

# Camera Position
The game will use a top-down view such as the ones from the following images.

![Stardew Valley](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/stardew_valley.png)
>*Stardew Valley (2016)*

![Eastward](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/eastward.png)
>*Eastward (to be released in 2021)*


# Color Palettes
## Main Character
The main character has a basic clothing with drapes and leather, apart from that, it will have two main accents that give detail to the character. There's two different versions of these accents for possible iterations of the character in different game loops.
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/colorPalettes/main_character_palette_1.png)
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/colorPalettes/main_character_palette_2.png)

## Space Pirates
The space pirates that appear in the first scene need to have a clean look and have a "sciency" appearance, that's why we use the blue cold colors with a pastel or white-ish tone.
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/colorPalettes/space_pirates_palette_.png)

## Head Chef
The Head Chef we encounter in the first Scene has to appear like a working man, but still denote cleanliness, we will do that by using white colors and the vivid color of the hair in combination with the stains colors.
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/colorPalettes/head_cheff_palette.png)

## Old Captain
This character has dark tones in his clothes and has a white (or blonde) beard, he has a pink skin typical of the classical drunk men skin.
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/colorPalettes/old_captain_palette_1.png)
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/colorPalettes/old_captain_palette_2.png)

## Drunk Men
The drunk men at the bar will have brown colors that are similar to the ale they drink, they are designed this way to signify they are basic enemies with nothing too special or crazy about them.
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/colorPalettes/drunk_man_palette.png)

## Bat
The bat will be the first enemy we find in the wild, we will give them bright colors in the red/purple scale that remind us of the blood sucking abilities.
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/colorPalettes/bat_palette.png)

## Rat
The small rats will be a smaller enemy in a space where we will also find a boss, that's why we keep the colors simple with minor red touches.
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/colorPalettes/rat_palette.png)

## Giant Rat Boss
This is the strong boss we fight, it follows the same color palette as the normal rat, but ads some clothing and will have more red accents.
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/colorPalettes/giant_rat_palette.png)

## Fancy Ship
This is the ship we find ourselves in at the beginning of the came, to show the contrast with the latter ship, it will have blue colors as well as the wood and the metal ones.
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/colorPalettes/ship_palette_1.png)

## Rusty Ship
This rusty ship will have used metal and rusty tones, along with dirty green.
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/colorPalettes/ship_palette_2.png)

# Character Design
## Main Character
The main character is a young adult that has a carefree personality, he is also witty and tries to make things go his way, although he is always shocked by the minor weird things that happen. He weilds an amazing spatula to attack his enemies as he is only a kitchen boy aspiring to be a pirate.
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/characterDesign/main_character_mood_board.png)

## Old Captain
He is a crazy man with crazy ideas and even crazier drinking. He looks like a grumpy old person who used to be somewhat important in the piracy world.
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/characterDesign/old_captain_mood_board.png)

## Rat enemies
The rats are the classic enemies that will annoy you. They look like they've fought a lot, maybe even between themselves, that's why the're scarred. Their leader will be a much bigger rat with a scar on it's eye.
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/characterDesign/giant_rat_mood_board.png)


# Environment Design
## Mood Boards
### Ships
The ships will have a bit of a steampunk style and draws inspiration from the Treasure Planet ship. Depending on the quality of the ship, they'll be more or less futuristic and have different levels of cleanliness.
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/environment/ships_mood_board.png)

### Space Bar
This will be a small base on an asteroid that will have a bar and a broken gas station on it. The bar tender could have a similar style to the one from the movie Passengers. The people there would be drunken grunts that are always ready for a brawl.
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/environment/bar_mood_board.png)

### Dungeon
The dungeon will be set on a remote, dark and cold planet. It will have old ruins with skeletons and broken structures.
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/environment/dungeon_mood_board.png)

## Level Sketches
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/environment/scene_1_sketch.png)
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/environment/scene_2_sketch.png)
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/environment/scene_3_sketch.png)
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/environment/scene_3_2_sketch.png)
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/environment/scene_4_sketch.png)
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/environment/scene_5_sketch.png)
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/environment/scene_6_sketch.png)
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/environment/scene_7_sketch.png)
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/environment/scene_8_sketch.png)
![](https://github.com/alexgesti/PROYECTO-2/blob/main/docs/wikiResources/artBible/environment/scene_8_2_sketch.png)


***
Go [Up](https://github.com/alexgesti/PROYECTO-2/wiki/Art-Bible) or return [Home](https://github.com/alexgesti/PROYECTO-2/wiki)