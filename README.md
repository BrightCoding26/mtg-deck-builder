# MTG Deck Builder

Builds Brawl, Standard and Historic decks from the cards you own in MTG Arena. For 64-bit Windows 10 or 11. Nothing else needs to be installed.

**[Download the installer](https://github.com/BrightCoding26/mtg-deck-builder/releases/latest/download/MTG-Deck-Builder-Setup.exe)** (about 175 MB)

## Getting started

1. Run `MTG-Deck-Builder-Setup.exe`. Windows may say it protected your PC, because the app is not signed. If you trust where you got it, choose "More info", then "Run anyway".
2. The app opens when it is installed. Later, open **MTG Deck Builder** from the Start menu or the desktop.
3. Start MTG Arena and log in.
4. In the page that opens, choose "Read my collection from Arena". You can also paste a card list instead.
5. Choose Brawl, Standard or Historic, pick a commander or a deck type, choose "Build deck", then "Copy for Arena".
6. In Arena, open Decks and choose Import. Arena may label a 60-card deck as another format it also fits, such as Alchemy. If so, change the deck's format there.

Keep the small MTG Deck Builder window open while you use the app. Its Help link covers common problems.

"Find my best deck" does more: it builds many decks from your cards, plays them against popular decks, and keeps the best. Leave it running while you are away, or overnight. You can stop it at any time.

For Brawl, a small deck AI inside the app also changes up to 20 cards of each deck it builds, and shows you what it changed. It works without the internet.

To update, close the app and Claude, then run the newer setup file. Your decks and collection are kept. To remove the app, use Windows Settings, then Apps. Your decks and collection stay in `%LOCALAPPDATA%\MTGDeckBuilderData`; delete that folder to remove them too.

**Rather not install?** The [latest release](https://github.com/BrightCoding26/mtg-deck-builder/releases/latest) also has a zip. Extract it and double-click **Start Deck Builder** in the folder.

## Make it better with your own Claude (optional)

Claude can rebuild a deck around a plan, using cards you own, save each version, and play test games in this app to compare them. You need the Claude app for Windows, from [claude.com/download](https://claude.com/download), and a Claude account. A free account works, but has a message limit you may run into.

1. At the bottom of the app's page, choose "Make the Claude add-on". A folder opens with a file called MTG Deck Builder.
2. In Claude, open Settings, then Extensions. If you do not see it, choose Desktop app, then Manage next to Extensions. Drag the file onto that page and choose Install.
3. Back in the app, choose "Improve with Claude" on a deck. It copies a request to paste into a new chat.

After you update the app, make the add-on again and install the new file. Claude opens the app by itself when it needs it. To disconnect, remove MTG Deck Builder on the same Extensions page.

## Testing a deck

"Test this deck" plays simulated games against popular decks: 72 games against 36 decks in Brawl. The computer plays both sides, so use it to compare two of your decks, not to predict your win rate. In Standard and Historic, compare only versions of the same deck.

## What it does on your PC

It finds your cards by reading Arena's memory, the way deck trackers do. It never changes the game or sends anything to it. Your collection stays on your PC unless you use the Claude add-on. Then the cards and decks Claude looks at are sent to Anthropic, the company behind Claude, as part of your chat. The app itself goes online only when you choose "Update card data", which downloads card information from Scryfall.

Third-party tools are not supported by Wizards of the Coast. Use it at your own risk.

## Licences

The app bundles separate programs, each under its own licence, listed in its `LICENSES.txt`. The simulated games use a modified version of [Forge](https://github.com/Card-Forge/forge) (GPL v3); the [complete source of the bundled build](https://github.com/BrightCoding26/forge/tree/c8f6ab9c5320d5ababe82afd92c98ca3920f5652) is public. The app's own Python source is in the app's folder under `src`, with the MIT License. Card data comes from [Scryfall](https://scryfall.com). The Standard tournament decks come from [MTG Deck Matchup](https://huggingface.co/datasets/Bauxitiego/mtg-deck-matchup) by Bauxitiego ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). The Historic deck types are grouped from public deck lists on [Archidekt](https://archidekt.com).

MTG Deck Builder is unofficial fan content, not approved or endorsed by Wizards of the Coast. Magic: The Gathering is a trademark of Wizards of the Coast LLC.
