# The Rougue: Roadmap (development)

## Goals

- Card colors
- Card Rarity
- Changes to mana generation




- Cards have only a cost, attack and defense. There are no abilities, card types or effects.
- A match has exactly two sides, one character against one. There is no campaign, map, progression or saving.
- The board needs a mouse. There is no sound, settings screen or way back to the title, and Escape quits at once.
- The window size is fixed.
- Rule numbers are not checked for sense, for example an opening hand larger than the deck.
- Publishing warns NETSDK1244, because .NET calls unpacking the game's files a legacy mode.

The series conventions say to move code into a common library only when a second game needs it. When The Wizard does, these are the candidates:

Ready: the scene interface, the AppData loader and colour converter, the text drawing and font script, the studio intro, and the input bindings.
After a second use shows the right shape: buttons and card drawing from the board, the title screen, and the battle rules.
Stays with each game: its AppData, art, lore and screens.
Some of these use TheKnight namespaces and internal types, so moving them means renaming and deciding what is public.

Settle early
How a card effect is described. Today a spell either damages or adds defense. A larger card game needs effects, targets and timing that data can express.
A deck builder will need somewhere to save the player's deck outside the shipped files.
Updating shipped data. An existing AppData folder is never touched, so a new version keeps old files until the player deletes it. A version number in the folder would let the game notice.
Card balance was only checked with the simple computer opponent playing both sides.
Art size. Most of the data is large PNG art, much of it for characters the game does not use yet.
Known limitations
No save, settings screen, way back to the title or music. Escape quits at once.
A battle needs a mouse.
The computer opponent is simple and plays spells poorly.
Only Windows has been tried.
The lore leaves open how the Rats and Zombies connect to the story, and where the Necroforest is. Most card names are proposals.
Several project documents are still empty templates: roadmap, FAQ, known issues, troubleshooting and notices.




- Engine name, gametitle.pak

- A good way to test new sets
- Colors (cards, actors)
- Colored circles
- compress .pak?




This is "The Rogue", game 3 in a series toward a complex card/RPG. It builds on The Wizard (game 2), which built on The Knight.

Repos (all on device "Raider"):
- D:\Repositories\SCG\TheRogue: the new game. Work only here.
- D:\Repositories\SCG\TheWizard: read-only reference. Never edit it. Start from its code, AGENT.md "Series conventions", and docs/making-of chapter 012 "What carries forward".
- D:\Repositories\SCG\TheKnight: read-only reference. Never edit it.

Standing rules:
- Follow AGENT.md series conventions: data-driven (all content in src/AppData as PascalCase JSON, C# is engine only), keep docs/making-of up to date, publish a self-contained exe plus AppData.pak that unpacks to AppData/ on first run only, and show an error box naming the file and line for broken data.
- Stay out of .github/.
- Never overwrite files I created. Check whether a file exists before writing it.
- I sometimes edit with another AI tool. Treat those changes as mine.
- When reviewing my content, only flag things that break.
- World-building goes in docs/lore/ with Canon / Proposed / Open markings. Only what I say is Canon.
- Always spell it "Sir Roderick".

Carry over from The Wizard: actors keep their decks in their Actor JSON, card sets live in AppData/Set/, the window is resizable with a 1200x700 minimum, and cards have rounded corners.

First step: set up TheRogue from The Wizard's engine. Then [describe the rogue's story, opponents and new mechanics].