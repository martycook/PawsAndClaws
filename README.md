# Paws & Claws Vet Clinic

<p align="center">
  <a href="https://martycook.github.io/PawsAndClaws/"><img src="assets/play-button.svg" alt="Play Paws &amp; Claws now in your browser" width="400"></a>
</p>

<p align="center">Works in a desktop browser. Nothing to install.</p>

A tiny DOS-style vet clinic game with pixel art and chiptune music. Check pets in, hand them to your nurses, treat them, call the owners and send everyone home happy. Keep the clinic open, the pets alive and the bills paid.

It is a gentle game with a kids-game feel, so it is meant to be forgiving.

![The clinic at work](screenshots/clinic.png)

## Play it

There is nothing to install. [Play it online](https://martycook.github.io/PawsAndClaws/), or download `index.html` (or clone this repo) and open it in a modern desktop browser. The whole game is that one file: plain JavaScript on an HTML canvas, with no libraries and no build step. The music and sound effects are generated live in the browser, so there are no audio files either.

## How it works

1. A pet arrives at the front desk. Click it, then press **Check In**. It goes to a waiting pen.
2. Assign a nurse (or turn on **Auto-Assign** with `T`). The nurse takes the pet to a free exam room and treats it.
3. When treatment ends the pet rests in a kennel. When it says Ready, press **Call Owner**.
4. The owner arrives at the desk. Press **Check Out** to get paid and earn reputation.

Don't keep them waiting. Pets get worse the longer they wait, and owners lose patience and walk out.

![Setting up a new clinic](screenshots/setup.png)

Pick a game length to start: **Short** (4 weeks), **Medium** (8 weeks) or **Long** (16 weeks). A game day lasts 90 real seconds, so a Short game takes about 42 minutes. The week counter in the top bar moves on every seventh day, when the rent comes out.

## What you'll run into

- **Wages and rent.** Pay your nurses every day and the rent every week. A good reputation lowers the rent, and falling too far behind gets you evicted. You can hire a third nurse, Cara, who opens a third exam room.
- **Owner personalities.** Friendly, calm, hurried, generous and worrier owners each tip and react a little differently.
- **Naughty pets.** Some pets slip out of their pens and have to be caught before they bolt out the door. Others wriggle at the exam table and slow things down.

![A pet has escaped from its pen](screenshots/runaway.png)

- **Specialty clinics.** Tough cases (kidney disease, cancer) can be referred to the Nephrology and Oncology clinics, where you play a hands-on stay, round by round. Or you can treat them in-house and take your chances. The main clinic freezes while you visit a specialty clinic, so you never lose time.

![The nephrology clinic](screenshots/nephrology.png)

![The oncology clinic](screenshots/oncology.png)

- **End of day.** Every day closes with a summary of income, wages and rent.

![End of day summary](screenshots/end-of-day.png)

## Controls

| Key or action | What it does |
|---|---|
| Click | Select pets, owners, nurses and buttons |
| Drag, arrow keys or WASD | Pan the view |
| Mouse wheel or `Z` | Zoom |
| `Space` | Pause |
| `N` | Jump to whatever needs you most |
| `F` | Follow the selected pet |
| `T` | Auto-assign nurses |
| `Tab` | Switch clinic |
| `M` | Mute |
| `O` | Preferences (music and sound volume, save game) |
| `H` | How to play |

The game autosaves at the start of each day. There is one save slot, and you can continue it from the start page.

## License

Released under the MIT License. See [LICENSE](LICENSE). Copyright (c) 2026 Martin Cook.
