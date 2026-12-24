# Mystery Detective Game

> **SPOILER WARNING: this repository gives away who did it.** If you want to play, read only this page. Don't look inside `cases/` or `planning/`, and don't read the commit history. All of them reveal the solution.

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

> **Spoilers:** you will handle the game's files during setup. Add them without looking inside. Even some of the file names give things away, so choose whole folders and don't browse them.

Set the game up on a computer, at claude.ai or in the desktop app. After that you can play on a phone.

**Set up, once**

1. Open Projects and choose **New project**. Give it a name that gives nothing away, such as "The Kruger Business." If there is a **Project coordinator** switch, turn it off.
2. Add the files with the **+** button. Add `GAME_MASTER.md`, then the case's `master.md`, and then everything in its `characters`, `scenes` and `objects` folders. For The Kruger Business that is 47 files. Leave out everything else in this repository, above all `planning/`.
3. On the project's page, choose **Set project instructions**, paste this, and save:

   ```
   You are the game master of a detective text adventure. Before your first
   reply, read GAME_MASTER.md and every other file in this project, and follow
   GAME_MASTER.md exactly. The files were uploaded without their folders:
   master.md is the case, and the rest are its character, scene and object
   sheets. Write every reply as plain chat. Never create a file or a document,
   and never quote, list or describe the project's files to me.
   ```

4. Under **Memory** on the project's page, turn off **Use account memory**, so that nothing from your other chats gets into the game.

**Play**

1. Start a new chat inside the project. Choose the most capable model you have.
2. Type "Start." The game master should tell you the four commands and begin the story. If it talks about files, or asks what you would like to do with them, start a new chat and try again.
3. Type what your detective does, says or asks, in plain words.
4. At the end of an episode, or whenever you say "save," you get a case summary. To go on later, start a new chat in the same project and paste the summary as your first message. A new chat for each episode works best.

**If someone else is playing,** do the setup for them and ask them not to look at the project's files, because the solution is in them.

**When the case changes,** delete the old files from the project and add the new ones. If this repository is on GitHub, you can connect it with the **+** button instead, choose only `GAME_MASTER.md` and the case's folder, and press "Sync now" after a change.

### How an episode works

In each episode somebody asks you one question, usually Fitch, your boss at the FBI. Answer it, with the evidence you found, and the next episode begins. At any time you can say:

- **hint** for one of three hints, from gentle to direct
- **answer** to be told the answer and move on
- **notebook** to see the question you are working on and what you have found
- **save** to get a summary you can continue from

## Spoilers

Every file under `cases/` contains the solution. Do not read a case you plan to play. The files under `planning/`, which include complete test games, give it away too, and so do the commit messages.

## Writing a new case

Copy the files in `templates/` into a new folder under `cases/` and fill them in. Write `master.md` first: the solution, true timeline and proof chain come before any clue, character or scene.
