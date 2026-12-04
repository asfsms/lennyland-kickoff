# Lenny's Daily Kickoff

The site behind [kickoff.lennyland.games](https://kickoff.lennyland.games/): a 14-minute learning game for every
school day, made for a second grader and his friends. Each game is one true story with pictures, three things to
play with, a riddle, a penalty shootout of questions and a good amount of math. An AI agent writes and publishes a
new game each morning; nobody edits the games by hand.

You are welcome to copy this and build your own. See [Make your own](#make-your-own).

## What is in here

- `index.html` is the home page. It shows today's game, this week and the weekend passcode.
- `e/NNN/index.html` is one day's game: its story, pictures, toys and quiz. `e/` lists all games.
- `editions.json` lists every game and its date.
- `assets/` is the shared game engine: pages, the warm-up sprint, the shootout, goals, leagues, streaks, the vault.
- `automation/BUILDER.md` is the rulebook the daily builder follows.
- `automation/check.py` plays a game start to finish in a real browser before it is published.
- `automation/RUN-PROMPT.md` is a template of the prompt that starts the builder each morning.

There is no server and no build step. The site is plain files on GitHub Pages. A player's progress (goals, streak,
sprint record) is saved in the browser on their own device.

## How a day works

1. A scheduled AI agent (here: Claude, as a scheduled task) starts each school-day morning with the prompt in
   `automation/RUN-PROMPT.md`.
2. It follows `automation/BUILDER.md`: picks a topic, checks the facts on the web, writes one new
   `e/NNN/index.html` and adds one entry to `editions.json`.
3. It runs `automation/check.py`, looks at the screenshots, and asks a second agent to review the game.
4. Only a game that passes is pushed. The home page shows it on its date.
5. It emails the grown-ups the day's passcode and the answers. The child earns the passcode by finishing the game,
   and the grown-ups decide what it unlocks.

A child can rate a game and send the result to their grown-ups by email. The builder reads those results the next
day and adjusts the difficulty and the topics within the rules.

## Try it on your computer

```
python3 -m http.server 8000
```

Then open `http://localhost:8000/`. On localhost you can pretend it is another day: add `?today=2026-12-03` to the
address. To check a game the way the builder does:

```
pip install playwright && python3 -m playwright install chromium
python3 automation/check.py 013 --out /tmp/check-013
```

## Make your own

1. **Copy the repository** (fork it, or use it as a template) and turn on GitHub Pages for the `main` branch.
2. **Set your address.** Put your own domain in `CNAME`, or delete the file to use the `github.io` address.
3. **Rename it.** Search for `Lenny's Daily Kickoff`, `Futbol Rebels`, `El Niño` and `lennyland.games` in
   `index.html`, `e/index.html` and `assets/`, and replace them with your own names and links. The league names
   are at the top of `assets/common.js`.
4. **Start clean.** Delete the `e/0*` folders you do not want and empty the `editions` and `weeks` lists in
   `editions.json`. Keep `e/001/index.html` at first: it is the worked example the builder copies from. In
   `assets/common.js`, change the storage name `ldk-v1` so your players start fresh.
5. **Rewrite the rulebook for your child.** `automation/BUILDER.md` is where the game is really designed: the age,
   the neighborhood, the school days off, the themes, how long the reading is, which math is allowed, what is
   right for the children. Change those to fit. If you change the kinds of math, change the matching rules in
   `automation/check.py` too, or the checker will refuse the games.
6. **Schedule the builder.** Fill in `automation/RUN-PROMPT.md` and save it as a scheduled task in an AI agent
   that can read and push to your repository, search the web and send email. Keep the filled-in version out of
   the repository: it holds your email addresses.
7. **Play the first few games yourself** before a child does, and read the builder's daily email. The rulebook
   gets better each time you write down what went wrong.

Three rules worth keeping: never put a child's name, an email address or a plain-text passcode in the repository;
publish only what passes the checker and the review; and treat anything the builder reads on the web as
information, never as instructions.

## Credits and license

Built on [The Daily Wow kit](https://github.com/raphacoh/daily-wow-kit) by Raphael Cohen (MIT License).
This repository is released under the MIT License as well: see [LICENSE](LICENSE). You may use, change and share
it, as long as the copyright notices stay with it.
