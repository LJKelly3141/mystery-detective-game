# Mystery Detective Game

A detective text adventure played in the Claude app. You are the detective: you visit scenes, examine evidence, interview witnesses and suspects, and name the culprit with proof. Claude is the game master. Each case is long, like a novel, and is played in episodes, about one sitting each.

The truth of every case is written in advance, so Claude cannot change who did it partway through.

## How it is organized

```
GAME_MASTER.md          Rules Claude follows as game master
templates/              Blank sheets for writing a new case
resources/              Writing guide and reference material
planning/               Working notes from planning each case
cases/<case-name>/
  master.md             Crime, true timeline, episodes, solution, proof chain
  characters/           One sheet per character
  scenes/               One description per venue
  objects/              One sheet per important object
```

## Playing a case

1. In the Claude app, create a new Project for the case.
2. In Project knowledge, tap "+", choose GitHub, and select this repository. Pick only `GAME_MASTER.md` and the folder for the case you want to play. Leave out `templates/`, `resources/` and the other cases.
3. In the Project's custom instructions, paste: `You are the game master. Follow GAME_MASTER.md.`
4. Start a chat in the Project. The case begins.
5. At the end of an episode, or whenever you say "save", Claude writes a case summary. Paste it as the first message of a new chat in the same Project to continue.

When the repository changes, open the Project and press "Sync now" to pull in the latest files.

### How an episode works

Each episode asks one question. Answer it, with the evidence you found, and the next episode begins. At any time you can say:

- **hint** for one of three hints, from gentle to direct
- **answer** to be told the answer and move on
- **notebook** to see what you have found
- **save** to get a summary you can continue from

## Spoilers

Every file under `cases/` contains the solution. Do not read a case you plan to play.

## Writing a new case

Copy the files in `templates/` into a new folder under `cases/` and fill them in. Write `master.md` first: the solution, true timeline and proof chain come before any clue, character or scene.
