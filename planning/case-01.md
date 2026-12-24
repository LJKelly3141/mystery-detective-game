# Case 01 Planning Notes

Working notes for the first case: questions raised and Logan's answers. These feed the case sheets later. Not synced to the Claude Project.

## Principle

The author needs a world in their head they can walk around in, whatever ends up on the page. In a game, the player will walk around in it, so it has to hold up.

## Game design decisions (apply to all cases)

### Cutscenes are the detective telling the story

**Decided (replaces flashbacks):** the detective narrates the whole game in the first person, past tense (decided 2026-12-11; GAME_MASTER.md updated). Also: plot that has to be delivered rather than played comes as **the detective telling the story after the fact**, in a brisk, wry first-person voice in the manner of Rex Stout's Archie Goodwin. Logan hates flashbacks (and his mother did too); a narrator recounting what happened is a different, better device. It also frames the opening. Model: `planning/case-01-narrative.md`, approved by Logan as "perfect."

Earlier version, superseded: deliver it as flashbacks. The present is the open world, with no predefined plot; the past is fixed, so telling past events directly makes sense there.

Ideas to develop (not decided):
- Flashbacks are triggered by play: an object, a place or a remark that stirs a memory.
- They are the detective's own memories, so he can only remember what he saw or heard. Other people's accounts of the past come through interviews, where they can lie.
- Flashbacks can carry the relationship backstory (how they met, their last evening) and can hide fair-play clues: something she said that means more later.
- Noir voice-over suits them.

### Losing sends the player back to a checkpoint

**Decided 2026-12-23:** when the player fails at something the story can't survive, the game stops and the player goes back to a checkpoint. This applies throughout, in every case. Checkpoints are the case summaries the game already writes. Tom takes the loss back in his own voice ("No. That's how it would have gone if..."), so a lost version never happened. Rules are in `GAME_MASTER.md`, "Losing and checkpoints."

In Case 01:
- **Reaching the farmhouse too late:** Tom fails to save Greta. Back to a checkpoint.
- **Stone getting away with the letter:** back to a checkpoint.
- **Running out of time depends on key decisions, not a story clock (decided 2026-12-23).** They count only from event 6 onward, when Stone recognizes the portrait. Before that, the player explores without being rushed. Example: Tom has the coupon trail but stops to argue the confession with his superiors, and reaches the farmhouse too late.
- The list of key decisions, and any other points of failure, is still to be written.

This replaces the idea of lesser endings, and it means D-Day succeeds in every finished story.

### Genuine interactions, not rote NPCs

Avoid the old adventure-game feel of walking up to a character and getting a canned line. Characters should feel like real people as the player explores.

Ideas to develop (not decided):
- Each character sheet gives the character their own wants, fears and agenda in the conversation, not just facts to hand out.
- Characters react to how the detective treats them (pressure, charm, lies), remember earlier conversations, ask questions back, and volunteer, evade or change the subject.
- Characters have their own lives and schedules, and relationships with each other that color what they say.
- Rules in `GAME_MASTER.md` and the character template will need updating to support this.

## Step 1: The crime

### When and where

**Leaning toward:**
- 1920s to 1930s noir, or the 1940s, with a gumshoe detective. Appeal: no cell phones, no security cameras, little air travel, so technology can't paper over plot holes. The 1940s add a little technology but still no crutch.
- Science fiction, set in the future.
- Limited fantasy only: a world where magic follows strict rules, so it is effectively a world with slightly different physics.

**Ruled out:**
- Victorian or Edwardian: Logan enjoys reading it but isn't confident writing it, and the forensics are too thin.

**Firm requirement:** a post-Holmesian world. Scientific method in criminal investigation is accepted; the detective knows about fingerprints and other forensic evidence.

**Decided:** 1940s noir with a gumshoe detective, built around espionage. Inspiration: the stolen-secret-plans setup of Conan Doyle's "The Adventure of the Bruce-Partington Plans." The plot itself will be original.

### The shape of the crime (Logan's idea, works in either era)

- On the surface, a murder. Underneath, the real crime is espionage, and the motive slowly becomes clear.
- The detective has a personal, emotional connection to the victim. That makes the murder feel heinous to the player even though, in the grand scheme, others don't treat it as the main point. That gap is a source of tension.
- The detective is impeded twice over: by the murderer, and by the governments involved, who want to protect the secret more than they want the murder solved.

### Era

**Decided:** wartime. The secret is the Allied D-Day landing plans. Dramatic irony: the player knows what D-Day means and what it would have meant to the Germans; the characters only know something was stolen. The invasion date works as a ticking clock the player can see and the characters can't. That points to the months before June 1944 (exact date still open).

### Grounded in history

**Decided:** historical fiction, founded entirely in real history. D-Day and its planning happened; spies were everywhere. Our story is made up but plausible: it could have happened, and if a detective had stopped it, the files would still be secret. A first case benefits because history has already done much of the world building.

### Where, and the hook

**Decided:** Chicago, built on the real Chicago post office incident of late March 1944 (see `resources/history-dday-security.md`). In history, a badly wrapped envelope of Overlord documents, mailed by mistake by a sergeant at ETOUSA headquarters in London to his sister, came open in the Chicago post office, and about a dozen postal workers saw the contents. Investigators found carelessness, not espionage.

**Our twist:**
- Some of the papers go missing.
- So does one of the young postal workers who saw them.
- The missing postal worker is falsely accused of espionage.
- The detective is the missing worker's fiancé, trying to find her and clear her name. (Changed from the brother.)
- What the missing papers contain may be unknown to the detective, which makes the case hard to investigate. Part of the hook.

**Change from earlier idea:** the surface crime is now a disappearance rather than a murder. The brother relationship supplies the emotional connection.

**Logan's preference:** he doesn't like killing anybody, so he would rather not write a murder mystery. The puzzle this raises: why would a spy who took the papers keep the witness alive?

### The spy and the frame

**Plot hole Logan raised:** the papers reached Chicago by accident. Nobody planned it, so how is a spy there, and how do they find out?

**Decided:**
- The spy is a **sleeper**, already in place for some other purpose. They see the chance and take it. Afterward they keep their cover and carry on, so the asset is not lost.
- The spy takes the young woman and **keeps her alive as long as possible, until the papers are out of the country.** Then the spy finishes the frame.
- The frame is so complete that whatever she says, nobody will believe her, because everyone believes she was the spy.
- The spy gets away clean (keeps cover); the frame is meant to close the case.

- **He is not alone. A small spy ring operates out of a safe house, and that is where Greta is held.** This was a crime of opportunity, so the ring is improvising, and improvising means mistakes, which give Tom a way to find them.
- **The spy: Harold Stone** (named 2026-12-15). Born around 1904; the family name was Stein until 1918, when it was anglicized during the anti-German feeling of the first war. A clue Tom can dig up. To check: sources on WWI-era German name changes in Chicago.
- **The spy's background:** a planted agent. He lived in America for years, went back to Germany in the 1930s, was trained by German military intelligence in Hamburg, and was sent back before the war with a genuine American accent, real or well-made papers, and orders to get a government job and wait. This matches how the Abwehr actually recruited (see `resources/history-chicago-1944.md`). Irony: after 1941 the FBI believed no major German network remained hidden in America.
- **Getting the papers out:** the spy photographs the papers down to **microdots and hides them in a painting**, sent to Buenos Aires for the onward route to Spain or Portugal and Germany. **It is an amateur painting with no value**, sent to a person because it was made for them: a personal gift, not art-trade goods. (Changed from shipping through the art trade. A falcon statue was considered and rejected as too on the nose.)
- **It is Greta's drawing portfolio**, pencil or ink drawings, not a painting. She draws as a hobby and **kept the portfolio at her desk at the post office.** The spy steals it from her work area, hides the microdots in it, and sends it addressed in her name, so if it is ever found it convicts her. (Changed from a painting.)
- **Tom notices the portfolio is missing and searches for it.** Because it has many pages, one may have been torn out or fallen out, and Tom finds that page: a physical clue.
- **Tom notices the portfolio is missing.** He may be the only one who would notice, because he knows her private life, and he can't explain how he knows without exposing the relationship.
- **What slows him down:** (1) the work itself: camera and darkroom for the microdots, hiding them in the painting, keeping up his inspector's job; (2) outgoing parcels to Argentina had to pass U.S. censorship, and in 1944 the U.S. was restricting exports to Argentina, so getting it through takes care and time; (3) finding a sailing. Details of (2) and (3) are only partly confirmed; see `resources/history-chicago-1944.md`. The painting's sailing date is the deadline: once it is gone, the spy finishes the frame. (Microdots and the southern route are historical; microdots in a painting are our invention. See `resources/history-chicago-1944.md`.)
- **Finding Greta and finding the painting go together:** solve the mystery and the player can recover both before the painting leaves. The painting is an object the player might look right at without knowing.
- **The sleeper is a postal inspector**, recently appointed amid the wartime turnover in the Inspection Service (see `resources/history-chicago-1944.md`). Inspectors would be first on the scene, so he can take papers, steer the early investigation and plant the frame from inside.

**Considered and dropped:** the missing worker escaping and hiding.

### The missing papers

**Decided:** stay close to the history. The record says only "secret documents dealing with phases of the OVERLORD operation" (Pogue), and even Washington and London scrambled to learn what had been exposed. In the game, the most anyone will admit is that they are plans sensitive to the war effort, and the detective may have to fight to get even that much. We don't need to pin down more than the history does.

What history suggests could plausibly have been in them (inference, not record): the sender worked at Headquarters, ETOUSA, the U.S. Army's headquarters in London, so the papers may have been the kind of thing that office handled, such as troop, equipment or shipping plans for a phase of the operation. Papers that named the target area or the date would have been BIGOT papers, the most tightly held of all.

### The detective and the missing woman

**Decided:**
- **The detective (player): Thomas Garrity**, Irish-American, a man in his early 30s: experienced enough to be a good detective, young enough to still be courting his fiancée. Classified 4-F for a **hidden condition** nobody can see, so strangers may take him for a coward. Fully mobile. **The condition: a bullet through the lung in a 1930s FBI raid**, during the Bureau's gangster era. He healed well enough for Bureau work, but the lung never fully recovered: he gets winded after hard exertion, and the scar is hidden under his shirt. An Army doctor would reject him on sight of it. He feels guilty for not being at the war. (Changed from the earlier limp and cane. Being an FBI agent also gives plenty of reason he is home.)
- **What people call him:** "Tom" to most people. "Thomas" from Greta. "Tommy" only from Ernest, and from their mother, long since dead; Ernest says "Tommy Boy" only when teasing him, and otherwise calls him Tom.
- **The missing woman: Margaret "Greta" Kruger.** Margaret on paper, Greta to her family. A postal worker who saw the papers. His fiancée. **Mid to late 20s; DECIDED 2026-12-15: 26 in spring 1944**, possibly close to his own age, not much older than that for the 1940s. **Her job: sorting clerk and registry clerk.** She is at the table when the envelope splits open, and, following the 1940 rules for damaged registered mail, she writes up its condition on the wrapper and in the records over her own signature. That makes her the last name on record before pages go missing. The postal inspector who takes her report is the spy. (In our story the envelope went registered; the historical record doesn't say. See `resources/history-chicago-1944.md`.)
- **He is an FBI agent, hired before the war.** The fiancée is a civilian, so the case is the FBI's, and the Army's claim on the papers puts him in direct conflict with Army intelligence. **He stays on the case because nobody knows he is involved with her.** He keeps the relationship secret and lies about it. Discovery would get him pulled off the case and could make him a suspect himself, so anyone who knows about the two of them is a danger to him. (Changed from being ordered off and investigating anyway.) (Decided; see `resources/history-chicago-1944.md` for FBI hiring standards.)
- **Greta's best friend works at the post office too: Dorothy "Dot" Kowalczyk** (named 2026-12-15). Polish-American from the Northwest Side, quick-tongued, four brothers in the service; works the registry cage, misses nothing and says most of it. She knows about Tom and Greta. Early on, Tom is about to recuse himself from the case; the friend confronts him and tells him that under no circumstances may he do that. He must find Greta. So the one person who knows his secret is also the one who keeps him on the case: an ally, and a risk. (Name and details open.)
  - **She is the unwitting leak.** She is not in the ring, but everything the ring knows about Greta (the portfolio, the drawing of Tom, enough to forge a letter in Greta's voice, the relationship itself) came through her without her realizing it: the spy charmed her, or she talked to the wrong man. (Considered: making her a ring member. Set aside to keep Tom's ally.)
  - **The ring tries to kill her, and she survives.** Once she could realize she was used, she is a loose end. She is found badly hurt, perhaps in a staged accident, and cannot talk for a while. This shows the ring will kill (Greta is kept alive only because a missing scapegoat is useful), makes the clock on Greta feel real, and gives the game a natural gate: when she wakes, she can tell Tom what she let slip. Nobody dies.
- **How they met:** in autumn 1943, about six months before the envelope opens, at the post office, when Tom was working a mail fraud case there and she helped him. Consequences to develop: some of her coworkers may remember the agent who came around; and Tom may have crossed paths with postal inspectors on that case. (To check: in the 1940s, mail fraud was mainly the Postal Inspection Service's job, so we need a reason the FBI was involved.)
- **The relationship:** a newer relationship with a deep connection. **They are secretly engaged.**
- **Her family is German-American, an old family from the 1880s immigration wave.** Her grandparents immigrated; her parents were born here; she is a natural-born American citizen. The family keeps the German surname, church, clubs and some of the language at home, as many families in the Chicago and Wisconsin region still do. Her parents would remember the anti-German feeling of the First World War. (See `resources/history-chicago-1944.md`.)
- **Why her family matters to the plot:** That is why the spy picks her: German-American family, and she was there when the envelope opened. The perfect patsy.
- **Why nobody knows:** she asked him to keep it secret, so that ties to a German-American family would not jeopardize his career in Hoover's Bureau (strict code of conduct; see `resources/history-chicago-1944.md`). He went along easily: his only family is his brother, whom he may have told; otherwise he has no one to tell, and he never developed the habit of telling people things.
- **Idea (not decided):** if he told only Ernest, his letters to Ernest are the one written record of the engagement. When Ernest's effects come home, the letters could surface as evidence that exposes him.
- **His FBI partner: Walter Pruitt** (named 2026-12-15). Methodist from downstate Illinois, accounting degree; steady and dry, notices when the numbers do not add up, his partner included. At some point the partner figures out that Tom is involved with Greta. They have it out, and at the end the partner covers for him, because he trusts Tom. **A peer, Tom's age; they came up in the Bureau together, and the trust runs both ways.** (Name and details open.)
- **The Army intelligence officer: Major Samuel Brandt** (named 2026-12-15). A Midwesterner, former military policeman who came up through the ranks; gruff, a mirror of Tom. Starts as an obstacle guarding the Army's secret; over the case he and Tom come to respect each other.
- **The ending (best outcome):** the partner wires or phones ahead to catch the mailed page with the microdots. The Army officer gets Tom onto a military aircraft to New Orleans so he can reach Greta before the ship sails. They all live happily ever after. (Lesser endings, when the player catches only one route, still to plan.)
- **His twin brother, Ernest Garrity,** is serving overseas. **At some point during the game, word comes that Ernest has been killed.** It drives home the detective's guilt over flying a desk instead of fighting. A twin passed the physical that he could not. **Ernest is his only living relative**, so the detective is Ernest's next of kin and receives the notice himself. After it, he is alone in the world except for the fiancée he is searching for.
- **Their father (decided 2026-12-23)** died of an illness in the mid-1930s, soon after Tom joined the Bureau. Ernest was with him at the end; Tom was away on a case. Tom still owes Ernest for that, and the telegram makes it happen again: Ernest was there when it mattered and Tom wasn't. It gives him one more reason not to be late for Greta.
- **His arc:** internal redemption. By finding her and stopping the German plot, he contributes to the war effort in some small way. A tortured noir detective.

### The farmhouse and the arrest (decided 2026-12-23)

Replaces the rescue at the New Orleans ship as the main line. Earlier passages about the ship are kept for reference only; there are no lesser endings (see "Losing sends the player back to a checkpoint").

**Decided:**
- **Tom finds Greta at the farmhouse**, and then the race is on to find the microdots.
- **The Bureau still believes she is guilty.** Tom is forced to arrest her, both to stay on the case and to keep her safe.
- **She never saw Stone at the farmhouse** and does not know he is in the ring.
- **Her main clue:** the ring knew things about her that she had told only Dot. So who did Dot talk to? Dot, still unconscious, holds the answer.
- **Her second clue:** the ring called her "the bad order piece," the post office's term for damaged mail. The boss works in the mail.
- **How Stone hides the theft:** he slips pages out as he gathers the papers, then has the envelope sealed in front of the witnesses. It is locked in the registry vault overnight, so the theft seems to have happened there. The fair clue: nobody counted the pages before the sealing.

- **Two false suspects who could have reached the envelope:** the **registry supervisor**, who has the vault key but can't enter the lookout gallery, so the player can rule them out early; and the **senior inspector**, who signs the envelope out on Day 1 and can enter the gallery, so they are the strongest wrong answer until Greta's clue and Dot's answer point to Stone. Names, and the innocent secret that makes each act guilty, are for Step 2.

**Proposed, not decided:**
- In front of others, Greta has to call Tom "Agent Garrity"; a slip to "Thomas" would expose them.
- Stone could expose Tom by anonymous tip, at the risk of someone asking how he knew.

**Also decided 2026-12-23:** the final race ends in New Orleans. The letter leaves from there by sea, and Tom flies down on Brandt's airplane to find it before the ship sails. The route is plausible but not proven (see `resources/history-chicago-1944.md`).

**Also decided 2026-12-23:** Stone runs to New Orleans once Dot wakes and his cover is gone, and Tom faces him there. Proposed, not decided: he uses his inspector's badge to try to get the letter out of the mail; he plans to leave on the same ship, and chose it for that reason, which would explain why the letter goes by sea; Tom's lung means he has to outthink Stone, not outrun him.

**Also decided 2026-12-23: Tom catches the letter on Stone at the docks.** Just before, at the censor station, the censor recognizes Tom from the portrait ("It's you") and tells him a postal inspector signed for the letter an hour ago. The portrait that let Stone recognize Tom now tells Tom that Stone has the letter. If the rules barred an inspector from taking it, Stone gets it by trickery.

**Also decided 2026-12-23: Pruitt's call puts the letter in Stone's hands.** As soon as Greta says the portrait is missing, and before Dot wakes and names Stone, Pruitt phones the New Orleans censors and asks them to pull the letter and hold it for the investigators. Stone, an inspector on the case with a genuine badge, asks for it and gets it. By the time Pruitt calls back, Stone has signed for it. This replaces the earlier ending in which Pruitt's call catches the letter. 

**Also decided 2026-12-23: a half-burned draft tells Tom about the letter.** The forger practiced Greta's handwriting, and one sheet in the farmhouse stove did not burn completely: a chatty note about her new fellow, with part of a Buenos Aires address. To the Bureau it looks like her own letter to her contacts, so it helps Tom and makes her look guiltier. No practice sheets for the forged confession survive, because they would clear her too early. Proposed, not decided: Hedwig Brauer can confirm the letter later, as a second source.

**Also decided 2026-12-23: Stone's signature clears Greta, with Hedwig's confession.** The letter alone would convict her, and Stone could claim he was recovering evidence. But he signed the censors' register for it, told no one, and went to board a ship for South America with it. Greta was framed because hers was the last signature on the record; now his is. Hedwig Brauer's confession covers the rest: Greta was a prisoner and the letters were forged. The register is in plain view at the censor station, so the player can work it out.

**Also decided 2026-12-23: Pruitt stays in Chicago, guards Greta and gets Hedwig's confession.** Stone, as an inspector on the case, can ask to question Greta in custody; Pruitt keeps him away with paperwork and procedure. When Tom flies south, Pruitt stays behind and gets the confession, so the two halves of the proof arrive together: Stone's signature from New Orleans and Hedwig's confession from Chicago. Possible scene: before Dot wakes, Stone asks politely to see the prisoner, and Pruitt turns him down on a technicality without knowing who he's talking to.

### The docks (decided 2026-12-23)

**The trap in plain sight, with Stone's bargain.**

1. Tom reaches the gangway first and waits.
2. In front of the ship's officer and a customs man, he greets Stone as a colleague: "Good work, Inspector. You recovered the letter. Sign it over to me and we'll take it home."
3. If Stone hands it over, Tom has the microdots. If he refuses, he has to explain why he is boarding a ship for South America with evidence in his pocket.
4. Cornered, Stone leans in and quietly offers a deal: let him sail, and he'll say nothing about Tom and Greta.
5. Tom has been lying to protect that secret since the opening scene. He risks it to save Greta, and turns Stone down.

**Key decisions here:** taking the deal, or rushing at Stone, loses the letter and sends the player back to the checkpoint. Tom wins by thinking, because his lung won't let him win a chase. Nobody dies.

**Afterward (decided 2026-12-23): Tom's secret comes out and is buried with the case.** Stone tells the Bureau about Tom and Greta. But the record has to say the Chicago scare was only carelessness, so the Bureau can't punish Tom without explaining why. He keeps his job and everyone keeps quiet. The lie that protects the invasion protects Tom and Greta too.

(Considered: catching Stone on the missing censor's mark; Brandt's men listening out of sight; a chase.)

### Details approved with the new narrative ending (decided 2026-12-23)

- **How Tom gets onto Kranz:** on the night Greta vanished, a guard on the post office loading dock wrote down a license number because the car sat idling for twenty minutes, wasting gasoline. Pruitt matches it to the stolen coupons bought at the Johnsburg pump. A clue the player has to find.
- **At the farmhouse:** Kranz, Hartwig and the Brauers are all caught, and none of them will talk. August Brauer claims Greta came there of her own accord.
- **Greta drew on the backs of feed bills** while she was held.
- **Why Hedwig confesses:** Pruitt shows her Greta's drawing of her hands.
- **At the docks:** Stone gives up the letter when the customs man asks to see what he is carrying.

### Choices made on Logan's go-ahead (2026-12-23)

Logan said to make these and record them. He can overturn any of them. Where one settles a "Proposed" or "Still open" note elsewhere in this file, this list governs.

- **The portfolio** is found at the farmhouse and the Bureau takes it. Its few microdots make Greta look guiltier, and they tell Tom the missing portrait must carry the rest.
- **The calendar:** Day 0 is Monday, 27 March; the story ends in New Orleans on Sunday, 16 April. See `case-01-timeline.md`.
- **Ernest** is killed on 25 March 1944 with the 3rd Infantry Division, three days before it began coming out of the line. The telegram arrives on 8 April, the day before Easter.
- **The farmhouse** is outside Johnsburg, in McHenry County, a real village with old German roots. The farm is invented. In a straight line it is roughly 45 miles from the post office, so a round trip is at least 90.
- **The coupons:** the basic ration was cut to 2 gallons a week on 22 March, about 30 miles of driving. Kranz buys stolen B coupons. Since 1 March these carry serial numbers, and he has to write a license number on each one. The trail: serial numbers on the stolen list, a filling station near Johnsburg, and his license plate. The Brauers could buy farm gasoline freely, but Stone forbids it, because a jump in their use would be noticed.
- **Pruitt spots that the gasoline numbers don't add up.**
- **The false suspects' names:** Clara Lindquist, the registry supervisor, and Frank Whitcomb, the senior inspector. See `resources/names-case-01.md`.
- **"Agent Garrity":** in front of others Greta has to call Tom that. A slip to "Thomas" would expose them.
- **Stone does not send an anonymous tip about Tom.** It would invite the question of how he knew, and the answer is the portrait.
- **Stone chose that ship so he could leave on it,** which is why the letter goes by sea. He uses his badge to get the letter from the censors.
- **Hedwig confirms the letter later,** for players who miss the half-burned draft.
- **The letter is addressed to "cousins"** in Buenos Aires, a mail drop. Greta does write to cousins, which is why it looks natural.

Left for Logan: the repo name. **Case name (decided 2026-12-23): The Kruger Business.** Folder: `cases/the-kruger-business/`, not created yet.

**Weakest points:**
- Stone gets the letter because it is Sunday and no one with authority is at the censor station until he is already at the door.
- Chicago had its own censor station, so the story needs a reason the letter is examined in New Orleans.

Checked 2026-12-23: the wartime penalty for espionage (death, or up to 30 years) and gasoline rationing. Not found: whether a postal inspector could take mail held by the censors. The story already allows for trickery if the rules forbade it. See `resources/history-chicago-1944.md`.

**Open questions:**
- To check: 1940s Army induction medical standards for an old lung wound.
- To check: how next of kin learned of a death in 1944 (believed to be a War Department telegram; partly checked 2026-12-23, see `resources/history-chicago-1944.md`). **Decided 2026-12-23: Ernest serves in the infantry and is killed at Anzio.** The men there landed on a beach and were pinned down for months, while Tom chases papers about another beach landing. He can't be told what the papers are for, but the player sees the connection.
- **How the ring finishes the frame (decided):** two parts. (1) **A forged confession letter** in Greta's name. (2) **They send her south as if she fled**, along the same route as the portfolio. **Tom finds the confession letter near the end, and it is one of the major red herrings**: it seems to close the case. The player has to push past it to learn where she is being sent, and that leads to where she is. **She is to be moved south by train** (decided), drugged or bound in a sleeper car or in a crate. **Destination: New Orleans** (decided), a port with ships to Latin America. **The secrets split two ways, and Tom has to catch both** (decided; replaces a single sailing, which Logan judged too pat):
  - **By mail:** a page from the portfolio carrying the real microdots is sent by mail toward Buenos Aires. Postal censorship and the 1944 export squeeze on Argentina are hurdles here, and the spy, as a postal inspector, knows the mail system from inside.
  - **How the mailed page gets past the censors (decided): hidden in plain sight.** It goes in a chatty letter home, written as if by Greta, about her new boyfriend, enclosing **a drawing she made of Tom. The microdots are on Tom's portrait.** (The address is presumably a mail drop posing as family; to settle.) The danger to Tom: if anyone looks closely at the letter, his own face and "the new boyfriend" tie him to the accused spy.
  - **With Greta:** the portfolio travels with her on the ship from New Orleans, with a few microdots on it, not many, just enough to convict her if she is caught. It completes the frame.
- Where Tom finds the loose portfolio page. **Decided: the place it is found is the clue, more than what the drawing shows.** (Considered and rejected: Greta hiding a coded message in it, too contrived.) **The place (decided 2026-12-23): the inspectors' lookout gallery** at the Main Post Office, the enclosed walkway above the work floor. Clerks are not allowed in, so it points to an inspector without saying which one. (See `resources/history-chicago-1944.md`.)
- The spy ring: **four to six members** (decided), enough for roles such as courier, radio operator and a guard for Greta, and enough people to disagree. **The safe house is a farmhouse north of Chicago, toward Wisconsin** (decided), probably in northern Illinois; the exact spot is not important, in German farm country where a German name raises no eyebrows. The neighbors should be ordinary loyal farmers, not part of the plot. It is isolated, so Greta can be held there, but every trip in and out is a risk. **Roster (decided 2026-12-15), five members:** (1) Harold Stone, the inspector and leader inside the post office; (2 and 3) **August and Hedwig Brauer**, a German-born farm couple who own the farmhouse and have been on the land since the twenties; the wife gives Greta someone to talk to and may be a crack in the ring; (4) **Emil Hartwig**, a photographer with a studio in town as cover, who runs the darkroom and makes the microdots; (5) **Leonard "Len" Kranz**, a younger, Chicago-born courier who drives, runs errands, does the heavy work and takes Greta south on the train; the likeliest to make mistakes. Names chosen 2026-12-15 (Logan delegated the choice; see `resources/names-case-01.md`). **The mistake that leads Tom to the farmhouse (decided 2026-12-23): Kranz's gasoline.** The farmhouse trips burn more than his ration allows, so he buys black-market coupons, which leaves a trail. (To check: 1944 gasoline ration classes and how black-market coupons were traced. Idea, not decided: Pruitt, the accountant, spots that the numbers don't add up.) Stone's mistake is the page dropped in the lookout gallery. Still open: where exactly the farmhouse is; any other mistakes.
- Who else knows about the two of them?
- The missing woman: time at the post office.
- All characters are fictional; no real people (other than background historical figures) in the cast.

**Considered and set aside:** postwar (1946 to 1949) atomic secrets. Murkier, but a modern player already knows how that story ended.

**Parked for a later case:** a 1940s setting with technology slipped in through time travel. Too ambitious for a first case.

## Step 2: The cast

Sheets are in `cases/the-kruger-business/characters/`. Written 2026-12-23 on Logan's instruction to make every decision that doesn't need him. He can overturn any of these.

**Main choices:**
- **Clara Lindquist's secret:** the vault log is false. She left at seven to sit with her sick husband and gave Greta the key. Cleared by the hospital visitors' book.
- **Frank Whitcomb's secret:** he is losing his sight and hiding it until his pension. He signed for an envelope he couldn't read. On the night of Day 1 a man with a polite voice passed him in the gallery with something flat under his arm. Cleared because he couldn't have picked out the right pages.
- **The five suspects for the player:** Stone, Whitcomb, Lindquist, Dot and Brandt.
- **The portfolio** is taken on the night of Day 1, because Stone learns of it from Dot that day.
- **How Greta was taken:** Kranz told her that her father had been taken ill.
- **Dot's accident:** Kranz pushes her down the stairs of an elevated station. She never told Stone that "Tom" is an FBI agent.
- **Brandt's son** is a private training in England, which is why he understands what the papers are for.
- **A new clue that the letter is forged:** Greta's real cousins live in Milwaukee, and the family has no one in Argentina.
- **Kranz's draft record** lists him as a farm hand for August Brauer, a second way to Johnsburg.
- **Minor characters added:** Greta's parents, her landlady, the dock guard, the pump owner, Tom's superior, the New Orleans censor, and the officials at the gangway.

To check: farm deferments in the 1944 draft; whether any minor character's name matches a real person in that job.

## Step 3: The proof chain and clues

In `cases/the-kruger-business/master.md`. Written 2026-12-23; Logan asked for the routine decisions to be made for him and can overturn any of these.

**Main choices:**
- **Six links.** Five are needed for a "Solved" verdict, plus the motive. Every link has at least three clues.
- **The key clue: the weights.** Greta weighed the open envelope and wrote it on the wrapper. The vault ledger shows the sealed envelope was lighter. So the pages were gone before the sealing, and only Stone had handled them. The Army holds one record and the Post Office the other.
- **Stone's four-line report on Dot,** who talked to him for most of an hour.
- **Greta's engagement ring,** left in a paint tin. Only Tom knows what it means.
- **The naming moment:** before Dot names Stone, the player is asked whom Tom expects her to name, so the player can solve it instead of being told.

Checked: farm workers could be deferred from the draft in 1944 (Congressional Record; McCook Army Air Field case; search extracts only).

Not verified: that registered mail was weighed and the weight recorded. The 1940 rules found so far don't say so. In the story it is Greta's careful habit and Lindquist's house rule. Also not verified: that inspectors held a master key to clerks' desks.

## Step 4: The world

Scenes, objects, and the setting, voice and timeline sections of `master.md`. Written 2026-12-23 on Logan's instruction to make the routine decisions. He can overturn any of these.

**Main choices:**
- **Sixteen places and seventeen objects.**
- **Twelve pages were stolen:** four are on the portfolio and eight on the portrait. The count tells Tom that something is still missing.
- **The weights:** 1 pound 6 ounces open, 1 pound 5 ounces sealed. Twelve sheets are taken as about two ounces, and a new wrapper as about one.
- **The loose page** is a drawing of Clara Lindquist.
- **Stone lends Tom his gallery key,** because he doesn't know he dropped a page there.
- **Dot is in the same hospital as Lindquist's husband,** so visiting her puts the visitors' book in the player's hands.
- **The planted evidence:** new bills, a marked New Orleans timetable and a German dictionary for learners.
- **Stone visits Dot in the hospital with flowers.**

Not verified: the layout of the real post office, the look of the New Orleans censor station and docks, and that German was still spoken in public in Johnsburg in 1944.

## Step 5: Chapters

In `master.md`: "Chapters" and "Losing points and checkpoints." Written 2026-12-23 on Logan's go-ahead. He can overturn any of these.

**Main choices:**
- **Six chapters and an afterword.** Chapters 1 to 3 can't be lost. Dates move to fit the player.
- **What moves the story on** is always something the player has learned or done, never a count of turns.
- **Nudges:** if the player misses a lead the story depends on, Dot or Pruitt points toward it.
- **Four losing points:** the confession (A), arresting Greta (B), going to Brandt (C) and the gangway (D). Each has a warning, given twice. Any sensible plan that does the same job as the winning choice also wins.
- **Refusing to arrest Greta is a loss.** Logan had decided Tom is forced to arrest her; this is how the game enforces it.
- **Pruitt names Johnsburg only as Chapter 4 begins,** so the player can't reach the farm before the letter is mailed.
- **The case template** now has a section for losing points.

## Step 6: Opening, hints and endings

In `master.md`. Written 2026-12-23 on Logan's go-ahead. He approved the opening text the same day, after two rewrites. He can overturn the rest.

**Main choices:**
- **The opening** stops on Dot's question, so the player's first act is Tom's decision to stay on the case.
- **Hints:** three for each chapter, from gentle to direct. `GAME_MASTER.md` now says to use only the current chapter's.
- **Wrong accusations** never end the game. Each one costs an innocent person something, and Tom has to live with it.
- **Accusing Stone too early** gets "Right suspect, weak case," and changes nothing in the timeline.

## Step 7: Consistency check

Done 2026-12-23. An outside read of every sheet found 29 problems. Logan approved fixing all of them. A second read found three fixes incomplete and eight new gaps, which were then closed. That last round was not read a third time. He can overturn any of these choices.

**Main choices:**
- **The first day:** Greta's desk stays locked until morning, on Whitcomb's orders. The gallery page, the interview list and Stone's report wait for Day 2.
- **The wrapper** is in Washington until the confession arrives. Brandt gives the number of pages (twelve) earlier.
- **Stone's false job history** is confirmed only after Greta's arrest.
- **Chapter 4 now begins with the confession.** Johnsburg, the car's owner and Kranz's draft record all arrive after it.
- **Kranz's car** is registered at Hartwig's studio, so the studio can be found.
- **If the player suspects Stone early,** Pruitt tries to watch him and warn the censors, and Stone still gets away.
- **Telephoning New Orleans** fails, because nobody there will act against a federal inspector without Fitch.
- **The half-burned draft** can't be missed.
- **Why Dot was pushed:** she asked Stone whether he had told anyone about the drawings.
- **Arresting Stone at the gangway** leads into the scene Logan chose.
- **A weak case at the end:** Stone is held over the letter, and the player can go back to Chicago and try again.
- **The torn wrapper** was sealed inside the new envelope, so the weights prove what they should.

The approved narrative was not changed. It still says Pruitt has known Tom ten years; the case says "nearly ten."

## A second believable inspector (after the first playtest)

Added 2026-12-23. In the playtest the player was sure of Stone by the middle of the game. Logan approved adding a second suspect among the inspectors. He can overturn any of the details.

- **Daniel Riordan** handled the loose papers with Stone, sealed the envelope, questioned Dot with him, has a gallery key and lies about his nights.
- **His secret is harmless:** he plays the piano in a hotel lounge as "Danny Rhodes," which the service forbids. The flat thing under his arm is sheet music.
- **What clears him:** the hotel's pay book for the night the portfolio was taken. He can't be caught at the piano until Saturday, Day 19.
- **The report on Dot** is no longer four lines by Stone. Both men initialed it, and it leaves out the drawings.
- **Dot now has a reason not to name anyone:** two men questioned her, one stepped out, and she can't remember which. She won't guess, because guessing is what people did to Greta.
- **Stone's false job history and his birth name** both arrive on that Saturday.
- **Accusing either inspector early** gets the same answer, so it can't be used as a test.

The approved narrative has not been changed and does not mention Riordan. An outside read found several places where Stone could still be picked out early; they were closed, and that last round was not reread or played.

## Fixes after the first playtest

Made 2026-12-23, approved by Logan as a group. He can overturn any detail.

- **Dot's fall:** a false telephone call about a War Department telegram sends her running for the train. No precaution could hold against that. All four brothers are well.
- **Dot's waking:** she opens her eyes at noon on Day 19, and the doctor puts her under again until after midnight.
- **The dock guard is on leave** until Chapter 3, so the license number turns up when the story is ready for it.
- **Going to Brandt early** works, but fog holds the airplane until first light.
- **Whitcomb and Lindquist** now give way to a correct deduction with something behind it, as well as to the documents.
- **Early mentions** of Ernest and of the drawings in Chapter 1.
- **"Likely questions"** in `master.md` answers what the playtester asked and no sheet covered.
- **The afterword** follows the approved narrative. Added: Lindquist keeps her post, Whitcomb gets his full pension, Riordan keeps his badge, Dot recovers.
- **Cut scenes:** a new rule in `GAME_MASTER.md` and a list in `master.md`. They cover travel, waiting and dull errands, and are never flashbacks.
- **The narrator no longer draws conclusions** for the player.

## Eight episodes

Decided by Logan 2026-12-23, replacing the six chapters.

- **Each episode has its own question** and moves the whole mystery one step.
- **The player must solve each one to move on,** with the right answer and the evidence for it.
- **Hints only when asked.** The built-in nudges from Dot, Pruitt and Stone were taken out.
- **The player can ask for the answer and move on,** so nobody is stuck for good.

Details chosen for him, and overturnable: the eight questions, what evidence each one needs, three hints apiece, unlimited tries, a tally of hints and wrong answers, a note in Dot's pocketbook that makes Episode 4 solvable, and Clara's remark that leads to Whitcomb.

A fast mode was also discussed. Logan decided on 2026-12-23 that it is not needed now.

An independent read checked that every episode can be solved (2026-12-23). It found no missing evidence, but three answers asked for facts the player couldn't know and several lines could give Stone away early. Those were fixed, and the fixes have not been reread or played.

## Fixes after the second playtest

Made 2026-12-24, approved by Logan as a group. He can overturn any detail.

- **Episode 1:** the first day is a cut scene after a move or two. The loose page is now required, and anyone who looks around the gallery finds it.
- **Episode 3:** the question is now what happened in the gallery, and the second man's name isn't part of the answer.
- **Episode 5:** the dock guard's log has three cars, and the player works out which was Greta's.
- **Episode 6:** Pruitt has three slips (a pump, a car, a farm hand's employer), and the player works out where to go. The confession comes on Thursday and the farm is on Friday.
- **Episode 7:** the player must have evidence against Stone and must also clear Riordan. Riordan's hotel matches are seen early.
- **Saved games:** under 350 words, only between episodes or when asked.
- **"Right, but not all of it"** is now a reply of its own, and isn't counted as wrong.
- **The accusation:** only evidence the player names counts.
- **The closing explanation** lists what the player missed separately.

## Fixes after the third playtest

Made 2026-12-24, approved by Logan as a group. He can overturn any detail.

- **The final accusation** is a conversation. The player puts the case in his own words, and Pruitt asks one question about each link left open. What was proved in earlier episodes counts without being repeated.
- **Part answers** are told what kind of thing is missing: who, how, why, or the proof. Evidence that isn't on the list counts if it proves the same point.
- **Hints** always give something, even when all three are used up.
- **Two suspects later:** who questioned Dot, the interview list and the reports are held back until Episode 4. Stone's and Riordan's reactions to the loose page are scripted and even. A paper seller points at Riordan early.
- **Episode 1** stops before the night, so that the player can have the desk watched. It tells him the drawer was still locked at nine.
- **Episode 3:** the player may keep Whitcomb's eyesight from Pruitt.
- **Episode 4:** needs the false call or the young man. Anything done to protect Dot saves her life.
- **Episode 6:** the confession is written out, and the player can see for himself that the semicolons are wrong.
- **Episode 7:** Riordan speaks about the half hour only if asked. Omaha's letter has to be opened, and Pruitt reads it aloud if it never is.
- **Episode 8:** Stone makes a second offer, about how the arrest will look for Greta.
- **Custody at the farm** by any name wins, as long as Tom keeps the secret.
- **Saved games** are up to 450 words, never drop evidence, and list places not yet visited.
- **Checkpoints** aren't announced. After a loss the player goes straight back.

## Fitch asks the questions

Decided by Logan on 2026-12-24, because Episode 1's objective wasn't communicated: Tom's boss asks each episode's question and holds things up until he has an answer. The questions must not use pronouns that aren't defined.

Details chosen for him, and overturnable:

- Fitch says the question aloud, and it is repeated on its own line in bold. It also heads the notebook and the saved game.
- He holds back things he controls, and never stops Tom from going anywhere: the vault, Whitcomb, the interview reports, Pruitt's time, a signature for Springfield, and at the end Greta.
- Pruitt asks in Episode 6, because Fitch thinks the case is closed. In Episode 7 Fitch gets his answer and still won't move, so Tom goes around him to Brandt.
- Episode 1 has two questions: what is in the desk, and then who emptied it and how.
- Until Dot falls, Episode 4's question is Tom's own.

**Expert mode, for later:** the same case with no episodes, no stated questions and no roadblocks, chosen at the start. Logan wants it after this. Events that now wait for an episode to be solved will need other triggers.
