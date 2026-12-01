<div align="center">

  <img src=".github/repo/logo/GameTitleHere.png" alt="The Rogue">

  <br/>

  ![Version](https://img.shields.io/badge/version-0.0-teal)&nbsp;
  ![LICENSE](https://img.shields.io/badge/license-apache-blue)&nbsp;
  ![Platform](https://img.shields.io/badge/platform-windows%20%7C%20macos-lightgrey)&nbsp;

</div>

<h4 align="center">

  [Manual](docs/man/README.md)&nbsp;&bull;&nbsp;[Changelog](docs/CHANGELOG.md)&nbsp;&bull;&nbsp;[Roadmap](docs/ROADMAP.md)&nbsp;&bull;&nbsp;[Known Issues](docs/KNOWN-ISSUES.md)&nbsp;&bull;&nbsp;
  [FAQ](docs/FAQ.md)&nbsp;&bull;&nbsp;[Notices](docs/NOTICES.md)

</h4>

**The Rogue** is a card battler, and the third game in a series that builds toward a complex card/RPG, after *The Knight* and *The Wizard*. It builds on *The Wizard's* engine and art. You face a campaign of opponents, each with its own 40-card deck: you cast creatures and spells with Mana, and your creatures attack and block.

---

## How it is built

The game is a MonoGame project (C#, .NET) in `src/`. The code is only the engine. All content is data in `src/AppData/` as PascalCase JSON: card sets, decks, characters and mobs, rules, the board's layout and words, and the order of the screens. Broken data shows an error box naming the file and line.

- **Cards** live in sets in `AppData/Set/`. A card can name a `"color"`, and a colored card is drawn on that color's frame from `AppData/Card/Frames/`, with its words placed by `AppData/Card/Frames.json`. A card with no color keeps the plain look. The Rats' cards are Purple.
- **Decks** are 40 cards with at most 4 copies of any card. Actors and mobs keep their decks in their JSON, and `AppData/Match.json` lists the opponents.

## Build and run

```bash
dotnet build src/TheRogue.csproj
dotnet test
```

## Publish

```bash
dotnet publish src/TheRogue.csproj -c Release -r win-x64
dotnet publish src/TheRogue.csproj -c Release -r osx-arm64
```

Publishing makes a self-contained executable and, beside it, `AppData.pak`. The first time the game runs it unpacks the pack to an `AppData/` folder beside itself. After that `AppData/` is never updated, so test a published build from a fresh copy of the publish folder (the executable and `AppData.pak` only).

## More

- [AGENT.md](AGENT.md): the series conventions and the instructions for AI coding agents.
- [The making of The Rogue](docs/making-of/README.md): the story of how the game gets built, chapter by chapter.
- [Lore](docs/lore/README.md): world-building, marked Canon, Proposed or Open.

---
