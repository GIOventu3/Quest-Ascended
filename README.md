# Orion Ascended
[![Version](https://img.shields.io/badge/v4.12.6-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://github.com/GIOventu3/Quest-Ascended/releases/tag/release-1.12.5)
[![License](https://img.shields.io/badge/MIT-green?style=for-the-badge)](LICENSE)

Completes Discord Quests without playing them. It reads the quests you're eligible for, tells Discord you're doing the thing the quest asks for, and waits for Discord to credit the progress.

It handles all five quest types: play a game, stream a game, watch a video, join an activity, and earn an achievement inside an activity. That last one is the reason this project exists, and none of the other tools listed at the bottom of this page do it.

Two ways to run it. A single userscript you paste into DevTools, or a Vencord plugin that starts with Discord. Same engine, kept in sync, in this repo.

> [!CAUTION]
> **Discord has been enforcing against quest automation since April 2026.** People have had system messages land on their account after running automation, any automation, USE at your own risk, If you wanna feel better, I've been using this without problems for almost a year

## Quick start/tutorials

1. Download [`vencord`](https://vencord.dev/), Compatible with Win, Linux & Mac
2. Restart Discord if opened after the install
3. `Ctrl + Shift + I`, Console tab.
4. Paste [`index.js`](index.js) and press Enter. IF it doesn't work, type allow pasting, it'll work after.
5. You'll see a UI on top right corner beside the console, click start and you're good to go. VERY fucking Easy

## Quick start, Phoenix

1. Install [Sunbird](https://github.com/sunbird-tools/sunbird#install) and open Discord through the shortcut it adds. Sunbird follows specific Discord builds and tells you when yours is newer than the one it knows.
2. In Discord, open Settings and pick Plugin Catalog under Sunbird Settings. Press the plus button (Add Repository) and type `nyxxbit/discord-quest-completer`. Sunbird warns that it does not review plugins from repositories: confirm, search for `orion-phoenix` and press Install. Sunbird updates it when Discord starts, and right away with Check for Updates and then Apply Updates on the Updater page.
3. In any chat, run `/orion` with `start`. `status` lists what is running and `stop` ends it.

<details>
<summary>Read More</summary>
Phoenix has no list of running games to put a fake one in, so there Orion sends the quest heartbeat itself, the same request Discord would send, once a minute. Game, video and activity quests run. Achievement quests are skipped, and hiding your activity, the completion sound and the play session tail have nothing to act on in that client.

Installing a downloaded `orion-phoenix.js` with Install from File, on the Plugins page, works too, without the updates. Keep the file name as it is: Sunbird names a plugin after its file, so `orion-phoenix (1).js` would run as a second Orion beside the first.
</details>
<details>
<summary>Enabling the console on Discord Stable</summary>

Close Discord, edit `%appdata%/discord/settings.json`:

```json
{ "DANGEROUS_ENABLE_DEVTOOLS_ONLY_ENABLE_IF_YOU_KNOW_WHAT_YOURE_DOING": true }
```

Restart Discord.
</details>

## Quest that work and Not Work

Normal Quest like playing games, watching stuff works well. However Achievement Quest can not be faked since they're client sided. Read the caution before use. Enjoy!

## Compatibility

Vanilla Discord **Stable** <br>
In a browser or on Mobile through a **script-injection extension**, e.g. [`InjectJS`](https://www.injectjs.net/), video and activity quests work. <br>
[`Equicord`](https://equicord.org/)<br>
[`Vesktop`](https://vesktop.dev/)<br>
[`Equibop`](https://equibop.org/)
  
## Contributing

Bug reports, PRs and docs all welcome. [`CONTRIBUTING.md`](CONTRIBUTING.md) has the checklist and the code style, and there are issue templates for bugs and feature requests. If you're reporting a bug, the Discord build number from the very bottom of Discord's settings saves a round trip. I do not own this code, i remade it how i want it to be.

---

## Changelog

### v4.12.5
- Made a fix fixes
- New ver
- 
---

## Disclaimer

This tool is for **educational and research purposes only**. Automating user actions violates Discord's [Terms of Service](https://discord.com/terms). The developer is not responsible for any account suspensions or bans. Use at your own risk.

---

<div align="center">

Built by [**syntt_**](https://discord.com/users/1419678867005767783)

If this helped you, drop a star &mdash; it keeps the project alive.

</div>
