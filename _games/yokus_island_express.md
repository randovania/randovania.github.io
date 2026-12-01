---
game-id: yokus_island_express
short-name: Yoku
long-name: Yoku's Island Express
randomize:
- All 249 locations
- Abilities, keys, quest items, trackers, wallet upgrades, Wickerlings and fruit
need-to-play:
- Yoku's Island Express for PC (GOG/Steam/Epic)
multiworld: false
development-state: staging
faq:
- question: Which versions of the game are supported?
  answer: The PC versions from Epic, GOG and Steam, each in its current version.
    Console versions are not supported.
- question: How do I play on Linux or the Steam Deck?
  answer: "Run the Windows version through Proton and tell it to load the mod's xinput9_1_0.dll
    instead of its own. On Steam, put this into the game's launch options: WINEDLLOVERRIDES=\"\
    xinput9_1_0=n,b\" %command%. In Heroic or Lutris, add the environment variable
    WINEDLLOVERRIDES with the value xinput9_1_0=n,b. Without it the game starts normally,
    but the mod is not loaded."
- question: How do I start a seed?
  answer: Export the seed to your game folder and launch the game. Pick an empty
    save slot and choose 'Start Randovania Seed'. The entry shows the seed's 
    hash, so you can check that it is the right one.
- question: What is the goal?
  answer: Beat the final boss. If the preset requires beacons, Nim only starts 
    the ceremony that leads to the final boss once that many Wickerling beacons 
    are lit. Each beacon takes 10 Wickerlings.
- question: Can I warp somewhere?
  answer: Open the pause menu and choose 'Warp to Start'. After you confirm, the
    game saves and takes you back to where the seed started. 'Warp to Village' 
    works the same way and takes you to the save point on the right side of the 
    village, below Rinri, once you have reached it. Your items, fruit and 
    collected locations are kept.
- question: How is this different from the game's own randomizer?
  answer: The game's own randomizer is the base, with some additions. Tunguska 
    rewards you for cleaning all six Sootlings, which adds one more location. 
    When an NPC gives you an item, they mention its category rather than the 
    item they would give in the original game. The Traitor Spirit quest is 
    shortened to 5 drains instead of 50. A preset can require a number of lit 
    beacons before the final boss. The pause menu gains 'Warp to Start' and 
    'Warp to Village'. Some NPC lines that no longer fit a randomized game are 
    fixed. A location can also hold Nothing, or in multiworld another player's 
    item. The game's text is always in English.
- question: How do I remove the mod?
  answer: Delete xinput9_1_0.dll and the open-yoku-rando folder from the game 
    folder. The game's own files are not changed.
---
