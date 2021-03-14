# Index
- [Introduction](https://github.com/alexgesti/PROYECTO-2/wiki/Audio-Bible#introduction)
- [Audio Style](https://github.com/alexgesti/PROYECTO-2/wiki/Audio-Bible#audio-style)
  - [References](https://github.com/alexgesti/PROYECTO-2/wiki/Audio-Bible#introduction)
- [Audio Assets](https://github.com/alexgesti/PROYECTO-2/wiki/Audio-Bible#audio-assets)
  - [Sound](https://github.com/alexgesti/PROYECTO-2/wiki/Audio-Bible#sound)
  - [Music](https://github.com/alexgesti/PROYECTO-2/wiki/Audio-Bible#dialoge)
  - [Dialoge](https://github.com/alexgesti/PROYECTO-2/wiki/Audio-Bible#introduction)
- [Technical Guideline](https://github.com/alexgesti/PROYECTO-2/wiki/Audio-Bible#technical-guideline)
  - [Sound](https://github.com/alexgesti/PROYECTO-2/wiki/Audio-Bible#sound-1)
  - [Music](https://github.com/alexgesti/PROYECTO-2/wiki/Audio-Bible#music-1)
  - [Dialoge](https://github.com/alexgesti/PROYECTO-2/wiki/Audio-Bible#dialoge-1)

# Introduction
Odd Space uses sound effects and music form the [Fresh Start Game Dev Assets Bundle](https://es.humblebundle.com/software/fresh-start-game-dev-assets-software) in [Humble Bundle](https://es.humblebundle.com/)
# Audio Style
The audios used are 8-bit style. The music is based on sea shanties and futuristic songs. 
Some instruments of the music are the ones old sailors used, like accordions, hurdy gurdies, drums, etc; and futuristic instruments like theremin and synthesizers. 

Dialogues are white noise adapted to the text that the character is speaking, like the dialogues in [Undertale](https://store.steampowered.com/app/391540/Undertale/)

## References
[Randy Dandy Oh](https://youtu.be/XriL1z1xElE)

[Drunken Sailor](https://youtu.be/QAmKqy-Vz6c)

[The Sims 2 - Edge of Town](https://youtu.be/1VslefyBAp4)

["The Mutineer" - Among Us Space Shanty](https://soundcloud.com/jt_musicteam/the-mutineer-among-us-space-shanty)

[Bojack Horseman - Opening Credits Theme Song](https://www.youtube.com/watch?v=rQvIR1oL1vE&ab_channel=Netflix)

[Futurama - Main Theme](https://www.youtube.com/watch?v=Tz8HmN2uvuk&ab_channel=ChristopherTyng-Topic)

[Accordion Secret Boss Theme](https://youtu.be/h5wwMf31Afg)

[Undertale Voice SFX](https://www.youtube.com/watch?v=-HEhl8kq1rA)

# Technical Guideline
## Sound
- Sounds (Fx) format: .wav 
- The files are in their respective folder inside “output/assets/audio/fx”
- The sounds will appear from time to time or as feedback of an action.

## Music
- Music format: .ogg 
- The files are inside “output/assets/audio/music”
- The music will be in loop at its respective scene or event.

# Audio Assets
## Sound

### Playable Character
| PROP | SUBTYPE | ACTION | DESCRIPTION | NAME |
| ---- | ------- | ------ | ----------- | ---- |
| PC | Metal | Steps | Steps in a metal surface | metal_steps |
| PC | Wood | Steps | Steps in a wood surface | wood_steps |
| PC | Stone | Steps | Steps in a stone surface | stone_steps |
| PC | Dirt | Steps | Steps in a dirt surface | dirt_steps |
| PC | Main Character | Death | Main character death | character_death |
| PC | Main Character | Attack | Main character attack cry | character_attack |
| PC | Old Man | Death | Old man death | old_man_death |
| PC | Old Man | Attack | Old man attack cry | old_man_attack |
| PC | Girl | Death | Girl death | girl_death |
| PC | Girl | Attack | Girl attack cry | girl_attack |
| PC | Character | Ability | All playable characters physical ability | characters_physical_ability |
| PC | Character | Ability | All playable characters spell ability | characters_spell_ability |
| PC | Character | Hit | All playable characters hit | characters_hit |
| PC | Character | Escape | All playable characters escape battle sound | characters_escape |

### Enemy
| PROP | SUBTYPE | ACTION | DESCRIPTION | NAME |
| ---- | ------- | ------ | ----------- | ---- |

| Rat | Enemy | Appear | Rat appear | rat_appear |
| Bat | Enemy | Appear | Bat appear | bat_appear |
| Drunk Customer | Enemy | Appear | Drunk customer appear | drunk_appear |
| Captain Rat-eye | Enemy | Appear | Captain Rat-eye appear | captain_rat_appear |
| Pirate | Enemy | Attack | Pirate attack cry | pirate_attack |
| Rat | Enemy | Attack | Rat attack cry | rat_attack |
| Bat | Enemy | Attack | Bat attack cry | bat_attack |
| Drunk Customer | Enemy | Attack cry | Drunk customer attack | drunk_attack |
| Captain Rat-eye | Enemy | Attack cry | Captain Rat-eye attack | captain_rat_attack |
| All enemies | Enemy | Death | All enemies death | enemy_death |
| All enemies | Enemy | Hit | All enemies hit | enemy_death |
| All enemies | Enemy | Ability | All enemies physical ability | enemy_physical_death |
| All enemies | Enemy | Ability | All enemies spell ability | enemy_spell_death |

### Interaction
| PROP | SUBTYPE | ACTION | DESCRIPTION | NAME |
| ---- | ------- | ------ | ----------- | ---- |
| UI | Menu | Hover Selection | Fx when you change between the options of the menu | hover_menu_fx |
| UI | Menu | Cancel | Fx when you cancel an action | cancelation_fx |
| UI | Menu | Selection | Fx when you select an action | selection_fx |
| Scene 1/2/4 | Action | Door | Metal door | metal_door |
| Scene 3/3.2 | Action | Door | Old wood door | wood_door |
| Scene 8/8.2 | Action | Lever | Fx of the lever | lever_sound |

### Environment
| PROP | SUBTYPE | ACTION | DESCRIPTION | NAME |
| ---- | ------- | ------ | ----------- | ---- |

## Music
| SCENE | SUBTYPE | ACTION | DESCRIPTION | NAME |
| ---- | ------- | ------ | ----------- | ---- |
| Scene 1/2 | Music | Big Boat | Big boat song | big_boat_theme |
| Scene 3/3.2 | Music | Small Boat | Small boat song | small_boat_theme |
| Scene 4/5 | Music | Canteen | Canteen/Bar song | canteen_theme |
| Scene 6 | Music | General Map | General map song | map_theme |
| Scene 7/8/8.2 | Music | Dungeon | Dungeon song | dungeon_theme |
| Scene 8 | Music | Boss | Boss song | boss_theme |
| Battle | Music | Encounter | Music that plays when you encounter an enemy | start_theme |
| Battle | Music | Music | Music that plays during the battles | battle_theme |
| Battle | Music | Win | Music that plays when you win a battle | win_theme |
| Battle | Music | Lose | Music that plays when you lose a battle | lose_theme |

