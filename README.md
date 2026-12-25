# Forge Game Night (the old app)

**This app has been replaced by [Game Night](https://github.com/drowsyprof/socket-forge.game-night.desktop), a new, open-source app. [Download it here](https://github.com/drowsyprof/socket-forge.game-night.desktop/releases/latest).**

Forge Game Night was a desktop app for playing Magic: The Gathering on [Forge](https://github.com/Card-Forge/forge)'s rules engine. Game Night was rebuilt from what we learned making it.

This repository holds the old app's releases, not its source. They stay up as a record of how it developed: [every version](https://github.com/drowsyprof/old.card-forge.game-night-releases/releases), from 0.1.0 in November 2026 to 0.10.10, the last one, in December. The installers for versions before 0.10.9 have been removed.

## If you still have the old app

Let it update to 0.10.10. In earlier versions, any website open on the same computer could connect to the running app as its host; 0.10.10 fixes that. Its next update is then Game Night, and it asks before installing it. Your decks and Adventure saves stay. The old app's settings and saved games aren't brought over.

## Where the project lives now

| Repository | What it is |
| --- | --- |
| [socket-forge](https://github.com/drowsyprof/socket-forge) | A server that runs Forge, for any app to play it |
| [socket-forge.js](https://github.com/drowsyprof/socket-forge.js) | The JavaScript library for talking to it |
| [socket-forge.game-night](https://github.com/drowsyprof/socket-forge.game-night) | Game Night: its pages, extensions and LLM players |
| [socket-forge.game-night.desktop](https://github.com/drowsyprof/socket-forge.game-night.desktop) | Game Night as a desktop app |

## Licence

The part of the old app that ran Forge is licensed under the [GPL-3.0-or-later](LICENSE). Each release attaches that part's source and names the Forge commit it used.

This project isn't part of Forge, and isn't affiliated with Wizards of the Coast.
