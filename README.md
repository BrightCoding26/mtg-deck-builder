# MTG Deck Builder

Builds 100-card Brawl decks from the cards you own in MTG Arena. For 64-bit Windows 10 or 11. There is nothing to install.

**[Download the latest version](https://github.com/BrightCoding26/mtg-deck-builder/releases/latest)**: under "Assets", pick the file that starts with `MTG-Deck-Builder`. It is about 160 MB.

## Getting started

1. Extract the zip: right-click it and choose "Extract All". Do not run it from inside the zip.
2. Open the extracted folder and double-click **Start Deck Builder**. Windows may say it protected your PC, because the app is not signed. If you trust where you got it, choose "More info", then "Run anyway".
3. Start MTG Arena and log in.
4. In the page that opens, choose "Read my collection from Arena". You can also paste a card list instead.
5. Pick a commander, choose "Build deck", then "Copy for Arena".
6. In Arena, open Decks and choose Import.

Keep the black window open while you use the app. `READ ME FIRST.txt` in the zip covers common problems, updating and removing.

"Test this deck" plays 72 simulated games against 36 popular Brawl decks. The computer plays both sides, so use it to compare two of your decks, not to predict your win rate.

## What it does on your PC

It finds your cards by reading Arena's memory, the way deck trackers do. It never changes the game or sends anything to it. Your collection stays in the app's folder. The app goes online only when you choose "Update card data", which downloads card information from Scryfall.

Third-party tools are not supported by Wizards of the Coast. Use it at your own risk.

## Licences

The zip bundles separate programs, each under its own licence, listed in its `LICENSES.txt`. The simulated games use a modified version of [Forge](https://github.com/Card-Forge/forge) (GPL v3); the [complete source of the bundled build](https://github.com/BrightCoding26/forge/tree/9d07ab245874999806211c559cbe21a42883f44f) is public. The app's own Python source is in the zip under `src`, with the MIT License. Card data comes from [Scryfall](https://scryfall.com).

MTG Deck Builder is unofficial fan content, not approved or endorsed by Wizards of the Coast. Magic: The Gathering is a trademark of Wizards of the Coast LLC.
