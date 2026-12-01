# OpenFront Autopilot (Tampermonkey userscript)

A fully hands-off autopilot and intel HUD for [OpenFront.io](https://openfront.io). It can start solo games by itself, spawn, grab land, wage war, build an economy, defend, launch nukes, and then requeue when each game ends. It works on a paced decision loop, so it doesn't spam actions.

## Install

1. Install the **Tampermonkey** extension in Chrome.
2. Open Tampermonkey → *Create a new script*, delete the template, paste the contents of [`openfront-autopilot.user.js`](openfront-autopilot.user.js), and save (Ctrl+S).
   - You can also open the file's **Raw** view on GitHub and Tampermonkey will offer to install it.
3. Chrome may require **Developer mode** for userscripts (`chrome://extensions` → toggle top-right), and on newer versions you also need to turn on *Allow user scripts* in Tampermonkey's extension details.
4. Reload openfront.io. A panel called **OpenFront Autopilot** appears on the right.

## Android app

The `android/` folder holds an Android app (Android 8+). It opens openfront.io full-screen and runs the same autopilot inside it. The panel, settings and solo mode all work as on desktop, with a touch-friendly layout.

**Install:** on your phone, open the repository's **Releases** → **OpenFront Autopilot – Android (latest build)**. Download `OpenFrontAutopilot.apk` and open it. When Android asks, allow *Install unknown apps* for your browser. GitHub Actions rebuilds the APK every time the script or the app changes, and new versions install over the old one.

**Notes:**
- The app keeps the screen on while it's open. Leaving the app (home button, another app) no longer ends the game: a notification keeps it running in the background, even with the screen off. Back no longer leaves a game; it asks before quitting. Leave the phone on a charger.
- The app doesn't use an accessibility service. It reads the game state directly, which is much more precise than tapping on the screen.
- Discord sign-in happens inside the app, and the account stays signed in after the app is closed.
- Google sign-in doesn't work inside apps like this (Google blocks it), so the app says so instead of opening the browser. Play as a guest or sign in with Discord.
- To build it yourself: `cd android && ./gradlew assembleDebug` (needs the Android SDK).

## Fully AFK solo mode

1. In the panel, tick **Play solo games back-to-back** and pick a difficulty and a map (random or World).
2. Click **START AUTOPILOT** (or press **Shift+B**).

From then on the bot:
- starts a solo game from the homepage,
- plays it to the end,
- records whether it won or lost,
- goes back to the menu and starts the next game.

The panel tracks games, wins, losses, win rate and the best share of the map it ever reached. Keep the tab open; you can minimise the window.

## Normal use

Join any game and press **START AUTOPILOT**. **Shift+H** hides or shows the panel. With the autopilot off, the panel still works as an intel display.

## The brain

**Stance.** Every second it reads the situation and picks a stance: *Opening*, *Build-up*, *War*, *Defense* or *Endgame*. When **Adaptive aggression** is on, the stance raises or lowers your aggression setting. It turns more careful under attack or when a neighbour is massing troops, and more ruthless when it's dominant.

| Area | Behaviour |
| --- | --- |
| **Spawn** | Scores map spots by free land nearby, distance from other players and a bit of coastline. |
| **Opening** | Grabs free land every second during the first minutes, down to 10% of its troop cap like the game's nations, and hunts tribes in the same second. Nations still touching free land always expand before attacking a player, so they don't count as threats yet. |
| **Troops** | Troop growth peaks around 40% of your cap, so the bot keeps the army in that band. It attacks above a *trigger* % and sends only enough to drop back to a *reserve* %. Near the cap it always finds a use for the troops so growth isn't wasted. On Hard and Impossible it never lets its army drop under 15-18% of its cap while a nation borders it: those nations attack a "very weak" player before almost anything else. |
| **Target choice** | Rates each neighbour on your odds, how thinly spread their troops are, border length and type (tribes are easy). It prefers traitors (they defend worse), players already fighting someone else, nearly dead players it can finish off, and enemies that are still massing troops. Players with many defense posts score lower. It prefers nations drained under 20% of their cap, before other nations pile on. It sticks to one war at a time and won't poke a giant that's busy elsewhere. |
| **Counter-attack** | When a neighbour sends its army at you and leaves home empty, it hits back. |
| **Retreat** | When home is in real danger, it calls back offensive attacks to defend, free-land attacks first (calling back an attack on a player costs 25% of its troops). |
| **Naval** | When no good land targets are left, it sends transport boats at the weakest reachable coast. It builds warships to protect ports and trade. |
| **Economy** | Saves up for what its plan needs (the game refuses any purchase it can't pay for yet, so the bot keeps the price in mind instead of buying cheaper things). Builds cities, ports, and factories near cities. With no ocean coast it builds a factory per city before more cities: trains earn 10K gold per stop at its own cities and ports (25K at other players', 35K at allies'). Buildings are spread out so one nuke can't wipe out the economy. For each city it compares the price of a new city against an upgrade and picks the better deal. It saves for its plan instead of buying random things. |
| **Defense** | Defense posts make attacks on nearby land cost 5x the troops, so it covers the whole front under attack with them, and fortifies the border with strong or massing nations. Builds a first SAM near its cities at 5 cities, and more once enemies own silos or nukes are in the air, saving up for them when needed; it upgrades them over time. **MIRV shield:** nations only launch a MIRV when enough warheads would get past the SAMs (Medium 10%, Hard 20%, Impossible 25%). The bot estimates that share the same way they do and, when a nation is saving up for a MIRV at it and the shield is affordable, saves for SAMs and levels until MIRVs would no longer get through. With a solid shield it stops capping its cities. |
| **Diplomacy** | Accepts alliances with players who are strong or far away. Ignores alliance requests from weak neighbours it plans to conquer. Lets an alliance lapse once the ally has become prey. Asks for peace where the nation would accept, using the nations' own rules: they accept a player they see as a threat, or one about as strong as them that hasn't attacked them lately, and refuse a runaway leader or someone with too many allies. Attackers are asked first: an attack stops as soon as its sender becomes an ally. For a while after an alliance, allies attack whoever the bot marks as target, so it marks its attacker or its war target. It never betrays an ally, because traitors get a defense penalty. |
| **Island bunker** | Optional (*Island bunker* in Brain). Spawns on a small ocean island far from other land: nations pick random boat targets within ~150 tiles of their coast. Builds a port, its first city, then two warships that guard the ports; every warship after that raids the busiest enemy trade route in open water, away from enemy warships (trade ships near a coast can't be captured). Damaged warships are left to repair. Accepts and keeps no alliances, so every trade ship is fair game, except with a player who is a real danger right now (an army sailing to the island, an attack, a nuke, more warships at the ports than guards). Lands on players only in the breakout phase: after 35 minutes, or after 15 minutes once stronger than everyone. |
| **Nukes** | Only hits players it's actually fighting, players attacking it, or rivals in the endgame. It doesn't nuke someone it just asked for peace. Targets the biggest cluster of enemy buildings that no SAM covers, and never a spot close enough to splash its own land. Prefers MIRV (endgame only), then hydrogen bomb, then atom bomb, depending on budget. |

## How it hooks in

OpenFront's HUD uses Lit web components. The `<control-panel>` element holds the live `GameView` and the client `EventBus`. The script finds the game's own intent event classes on that bus, such as `SendAttackIntentEvent`, `BuildUnitIntentEvent` and `CancelAttackIntentEvent`, and emits them, so every action goes through the same path as a click and the game validates it normally. Solo mode calls the homepage's own `<single-player-modal>` to start games.

If an OpenFront update renames these internals, the panel status stays at "Game found, waiting for the connection…" or solo mode reports that it couldn't start a game. To debug, open the devtools console and inspect `window.ofAutopilot`.

## Fair play

Using automation in public multiplayer lobbies may break OpenFront's rules and spoils the game for other players. Solo mode plays only against the game's AI.
