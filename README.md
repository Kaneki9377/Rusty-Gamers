# Rusty Gamers

Helpers for the games our Discord group plays, all in one page. Open it, pick a game, and start.

**[Open the site](https://kaneki9377.github.io/Rusty-Gamers/)**, or download `index.html` and double-click it. Nothing to install, and it works offline.

### Pick a game

<!-- GAME BUTTONS: copy a line to add a game. The part after # is the section title in lowercase, with spaces as dashes. -->
<a href="#phasmophobia"><kbd>&nbsp; 👻 Phasmophobia &nbsp;</kbd></a>
<a href="#palworld"><kbd>&nbsp; 🌴 Palworld &nbsp;</kbd></a>
<a href="#aniimo"><kbd>&nbsp; 🥚 Aniimo &nbsp;</kbd></a>

### More

<a href="#your-progress"><kbd>&nbsp; Your progress &nbsp;</kbd></a>
<a href="#how-it-works"><kbd>&nbsp; How it works &nbsp;</kbd></a>
<a href="#credits"><kbd>&nbsp; Credits &nbsp;</kbd></a>

---

## Phasmophobia

**Helps you work out which ghost you're dealing with, mid-hunt.**

| What you need | What the page does |
|---|---|
| Identify the ghost | Mark each evidence as found or ruled out. The headline counts down, from "5 ghosts left" to "It's a Banshee". |
| Handle The Mimic | It always shows Ghost Orbs on top of its three evidences, and the page allows for that. |
| Tell similar ghosts apart | All 30 ghosts have their strengths, weaknesses and behavior listed. |
| Find a behavior | Search for something you noticed, such as "salt" or "breaker". |
| Remember the rules | Quick tips on smudging, hunts, movement, sanity and evidence by difficulty. |
| Track your finds | Count how many times you've found each ghost. |

<a href="#rusty-gamers"><kbd>&nbsp; Back to top &nbsp;</kbd></a>

---

## Palworld

**Helps you find the right Pal for a job, and keep track of what you've caught.**

| What you need | What the page does |
|---|---|
| Look up a Pal | 287 Pals in a compact list with their types. Click one for its stats, partner skill, base work and best passives. |
| Staff your base | Filter by work type and game stage, then sort by work level. |
| Build a team | Filter by type, attack Pals, mounts or partner skill, then sort by HP, attack or defense. |
| Choose passive skills | Search 114 passives by name, effect or tier, with drawbacks shown. |
| Choose active skills | Search 308 attacks by type, and sort them by power or cooldown. |
| Fill your Paldeck | Track up to five catches of each Pal, with a progress bar for the whole deck. |

<a href="#rusty-gamers"><kbd>&nbsp; Back to top &nbsp;</kbd></a>

---

## Aniimo

**Helps you plan your Homeland, fill your Aniilog and prepare for Egg Heist.**

<a href="#homeland"><kbd>&nbsp; Homeland &nbsp;</kbd></a>
<a href="#aniilog"><kbd>&nbsp; Aniilog &nbsp;</kbd></a>
<a href="#egg-heist"><kbd>&nbsp; Egg Heist &nbsp;</kbd></a>
<a href="#level-grind"><kbd>&nbsp; Level grind &nbsp;</kbd></a>

### Homeland

| What you need | What the page does |
|---|---|
| Upgrade your RV | Shows the coins, materials and time from your level to any goal up to RV 25, with a checklist for each level. |
| Know what you can make | Lists recipes by facility and RV level, and lets you tick off what's in your Home Index. |
| Earn more coins | The coin calculator works out what each facility should make for the most coins an hour. |
| Keep up with the event | Tracks Starfrost Ode (until 20 January 2027): stages, daily tasks, points, furniture and shop. Past events stay available. |

### Aniilog

| What you need | What the page does |
|---|---|
| Complete your collection | Lists 329 entries, including regional and Prismana forms, that you can tick as caught. |
| Find a certain kind | Filter by element, stage, role or form, or hide the ones you have. |

### Egg Heist

| What you need | What the page does |
|---|---|
| Pack for a run | Recommended gear, keys and costs for each difficulty, plus what changed in Season 2. |
| Know what to carry out | Shop prices, and 133 Season 1 collectibles sorted by value for their weight. |
| Plan a team | Suggested teams, and every wave of the Limited-Time Challenge. |
| Find your way | 23 Season 1 maps you pick by where the blue door is. Zoom in, filter the markers, and tick off nests and rooms as you go. |
| Watch the clock | A match timer that warns you before the next wave of Aniimo. |

### Level grind

| What you need | What the page does |
|---|---|
| Get from level 60 to 70 | Works out the EXP and Growth Fruits needed between any two levels. |
| Get promoted | A checklist of promotion steps, level caps and Ascension stones. |

**Not covered yet:** the ten new Egg Heist maps, talents, collectibles and recipes added in Season 2.

<a href="#rusty-gamers"><kbd>&nbsp; Back to top &nbsp;</kbd></a>

---

<!--
ADDING A NEW GAME
1. Copy the block below, take it out of this comment, and fill it in.
2. Add a button for it under "Pick a game" at the top.
3. Add its sources under "Credits".

## Game name

**Helps you ... (one sentence).**

| What you need | What the page does |
|---|---|
| ... | ... |

<a href="#rusty-gamers"><kbd>&nbsp; Back to top &nbsp;</kbd></a>

---
-->

## Your progress

Everything you tick or count is saved in your browser only and does not leave your device. There are no accounts.

That also means your progress doesn't follow you to another browser or device, and clearing your browser data clears it.

<a href="#rusty-gamers"><kbd>&nbsp; Back to top &nbsp;</kbd></a>

---

## How it works

The whole project is one HTML file with its styles, code, font and game data inside. It's plain JavaScript and doesn't load anything from other websites.

- **Coin calculator:** each recipe uses up facility time, workers and ingredients, and the goal is the most coins an hour. That's a linear programming problem, solved in the browser with the simplex method.
- **Maps:** the floor plans are stored in a compressed form and drawn on a canvas.
- **Looks:** all the games share one design, and each has its own color theme.

<a href="#rusty-gamers"><kbd>&nbsp; Back to top &nbsp;</kbd></a>

---

## Credits

Game data was checked on 23 December 2026. Patches can change it.

- **Phasmophobia:** outputlag.com, blueprintedgaming.com, Fextralife
- **Palworld:** paldb.cc, and the open datasets archorfight/palworld-1-0-breeding-dataset, ICSharperNow/palworld-breeding-calculator and beliarance/palworld-kb
- **Aniimo:** aniimotools.dev, metabot.gg, gamewith.ai, aniimoguide.com, aniimo.kr, games.gg, and the open datasets ae-bii/aniimax and Eisenrot/aniimo-homeland-optimizer
- **Font:** Schibsted Grotesk, under the SIL Open Font License

Made by Kaneki (Rusty Gamers). This is an unofficial fan project, and game names and content belong to their owners.

<a href="#rusty-gamers"><kbd>&nbsp; Back to top &nbsp;</kbd></a>
