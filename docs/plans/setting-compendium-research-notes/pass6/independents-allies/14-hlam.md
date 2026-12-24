# Pass 6 research notes: Hlam

Page: `campaign/setting/notable-figures/independents-allies/14-hlam.md`
Brief: `docs/plans/setting-compendium-pass6-brief.md` (rulings 1 to 19; user rulings Session 53)
Ruling used: Ches 1, 1492 DR is day one. The Consulting Hlam mission, the climb, the cave answers, the report to Vajra and the Vault of Dragons scenes are quest-time (section C). The Trollskull Alley seeds are quest-time too.
Organization page: `campaign/setting/organizations/04-order-of-the-gauntlet.md` (Hlam is listed as a Gauntlet ally, line 86). The Order of the Even-Handed has no organization page. The Force Grey organization page (`campaign/setting/organizations/05-force-grey.md`) does not name Hlam.
Factions Guide: `campaign/guides/factions/06-force-grey.md` (lines 7 and 70).
Voice profiles: `.claude/skills/character-voices/voices/independents-allies.md` (lines 264 to 278) and `.claude/skills/character-voices/voices/force-grey.md` (lines 23 to 37). The page's Voice block matches the force-grey profile, not the independents one (see section D9).

## Method and caveats

- Campaign files: Grep, then Read for each long line. Quotes are copied from tool output. Line numbers are file lines.
- Published adventure: `sources/adventure-wdh.json`, quoted as the JSON string. Escapes are shown as plain quotes. `{@creature ...}` tags are left as written.
- Alexandrian appendices: `sources/Appendix_B_-_Player_Factions.md` (Force Grey mission table, line 936) and `sources/Appendix_C_-_Player_Faction_Missions.md` (lines 1656 to 1724, "Arc FG-1 — Consulting Hlam"). These are markdown transcriptions of the Alexandrian PDFs. `sources/3. Player Character Factions.pdf` was not opened page by page (see Not readable).
- Wiki: the scratchpad extract `/tmp/claude-0/s/646798645033/scratchpad/wiki/14-hlam.txt` exists and is not NOT FOUND. Cited as "wiki extract line N". Its refs name WDH5e-p204 and CSW3e-p49-50. The Volo's Guide to the North citation is tagged as the wiki gives it.
- Adventure text has no line that mentions a day-one Vajra visit (see D4).
- `voicecheck.py` was not run. No file was edited except this notes file.

## Findings that change how the page is written

1. **The Background's day-one sentences rest on two sources, and the rest rests on the quest files alone.** The cave, the Order, the staunch-ally line, the Aurinax acquaintance and the advantage rule are in the adventure (sections A1 to A3). "Two years ago Vajra Safahr climbed the slope" and the Secret callout's "and he hasn't sought her out" are only in the Consulting Hlam quest files, and no other source gives them (section D4).
2. **The ethnicity conflicts.** The campaign says "Calishite" (`ev-01-consulting-hlam.md:18`, `:107`; `overview.md:21`). The wiki says "Tethyrian" (wiki extract line 19). The adventure says "human" and gives no ethnicity (`sources/adventure-wdh.json:32129`). Brief ruling 5 requires a Faerûn ethnicity, so a call is needed (section D1).
3. **The stat-block label is not sourced.** The page says "Monk (with modifications)" (`14-hlam.md:5`, `:107`). The event file says "Hlam is a Calishite human Monk" (`ev-01-consulting-hlam.md:18`) and the overview says "no stat block is needed" (`overview.md:10`). The wiki gives "Cleric 5 / Monk 20" and challenge 16 (wiki extract lines 62 and 63). See D2.
4. **Aurinax: the adventure says "fair speaking terms"; the wiki says "friends".** The page's "old acquaintance" follows the adventure (D3).
5. **The Personal goals paragraph repeats Motivations word for word.** `14-hlam.md:19` and `:44` are the same sentence. Ruling 17 asks for goals that are not the job. The sourced hints in section G are the material to build from.
6. **The Voice block is the force-grey profile, with minor edits.** Its tagline differs from the independents-allies profile, and so does almost every other line (section D9).

---

## A. Background facts by theme

### A1. Origin, age and where he lives

**Adventure, Hlam entry (page 204)**
> "This venerable human monk lives in a cave halfway up the side of Mount Waterdeep. {@creature Hlam|wdh} is the grand master of the Order of the Even-Handed, a small monastic group devoted to Tyr. Would-be students periodically visit him to learn the Way of the Sacred Fists, which combines cleric magic and monk training. They usually return to the city confused, bruised, and not inclined to visit again."
> — `sources/adventure-wdh.json:32129`

**Adventure, age (same entry)**
> "{@creature Hlam|WDH} is immune to disease and doesn't require food or water. Although he ages, he suffers none of the frailty of old age."
> — `sources/adventure-wdh.json:32131`

**Consulting Hlam, Background (campaign)**
> "Hlam is a Calishite monk of indeterminate age who has lived in a cave on Mount Waterdeep for longer than anyone has thought to check. He dislikes visitors who come for validation, and he judges every one of them by whether they answer him honestly. Two years ago he told Vajra she was not listening, and she has neither climbed the slope nor sent anyone up it since."
> — `campaign/quests/faction-events/force-grey/m01-consulting-hlam/overview.md:21`

**Consulting Hlam, event file, "What Is Actually True" (campaign)**
> "- Hlam is a Calishite human Monk and the grand master of the Order of the Even-Handed. He heard the party on the path long before it arrived."
> — `campaign/quests/faction-events/force-grey/m01-consulting-hlam/ev-01-consulting-hlam.md:18`

**Consulting Hlam, event file, the social block (campaign)**
> "Hlam (Lawful Good, Calishite Human, he/him) :: a hermit monk of the Order of the Even-Handed, so old that nobody on the mountain can say how old, who gives only what he chooses to give."
> — `campaign/quests/faction-events/force-grey/m01-consulting-hlam/ev-01-consulting-hlam.md:107`

**Alexandrian Appendix C, Scene 3 (the appearance)**
> "The monk who turns to look at you is old in a way that makes it difficult to determine how old. His face is more lines than flesh, his eyes a dark, specific grey, and he has the quality of a person who has shed everything unnecessary and retained only the parts that function. He is wearing grey clothes that match the rock around him."
> — `sources/Appendix_C_-_Player_Faction_Missions.md:1697`

**Consulting Hlam, the climb (campaign)**
> "The path up Mount Waterdeep's western slope begins in a maintained city park and becomes unmarked above the treeline. The walk takes most of the morning, and the party reaches the cave around highsun. Read the following aloud:"
> — `campaign/quests/faction-events/force-grey/m01-consulting-hlam/ev-01-consulting-hlam.md:74`

**Consulting Hlam, the cave (campaign)**
> "The cave is a narrow fissure in the western face of the mountain, and from below it cannot be seen. An old man sits cross-legged at its mouth, facing the harbor far beneath him, in grey clothes the color of the rock. A small kettle steams on a flat stone beside his knee."
> — `campaign/quests/faction-events/force-grey/m01-consulting-hlam/ev-01-consulting-hlam.md:97`

**Alexandrian Appendix C, the cave**
> "**The Cave.** A narrow fissure in the mountain's western face, barely visible unless you know where to look. Inside: bare stone, a bedroll, a clay cup, nothing else. The view from the cave mouth extends across the harbor to the horizon."
> — `sources/Appendix_C_-_Player_Faction_Missions.md:1688`

**Wiki, cave and Order (edition: WDH5e-p204)**
> "In the late 15{{th}} century [[DR]], Hlam lived in a cave on the slopes of [[Mount Waterdeep]]. As grand-master of the [[Order of the Even-Handed]], he occasionally took up prospective students, who typically did not return for a second session of training.<ref name="WDH5e-p204" />"
> — wiki extract line 74

**Tyr deity page, the cave's location (campaign, citing the adventure)**
> ">   - Hlam leads the Order of the Even-Handed, a small monastic group devoted to Tyr, from a cave halfway up Mount Waterdeep, which lies wholly inside the Castle Ward (`sources/adventure-wdh.json:31007`). Students learn the Way of the Sacred Fists, which combines cleric magic and monk training."
> — `campaign/setting/deities/tyr.md:61` (the Castle Ward clause is not in the cited line; see D5)

**Adventure, Castle Ward text (what line 31007 actually says)**
> "The Castle Ward is the heart and mind of Waterdeep, if not its soul. It houses the city's military forces, courts, government, and the Market-the largest market square of any city in the North. It encompasses the City Navy's docks in the Great Harbor and all of Mount Waterdeep, and it is home to six walking statues, numerous temples, and many other landmarks."
> — `sources/adventure-wdh.json:31007`

### A2. The Order, his training and his faith

**Adventure, Order of the Gauntlet support list (page 17)**
> "{@creature Hlam|wdh} (see {@adventure appendix B|WDH|12}) might show up and help the characters in an impending battle."
> — `sources/adventure-wdh.json:1412`

**Alexandrian Appendix B, Force Grey mission table**
> "| 2nd | **Consulting Hlam** | Climb to the hermit monk Hlam's cave on the slopes of Mount Waterdeep and extract whatever intelligence he has on current threats to the city. The ascent is the first challenge. | +1 |"
> — `sources/Appendix_B_-_Player_Factions.md:936`

**Wiki, lead and patron deity (edition: WDH5e-p204)**
> "'''Prior Hlam''' ({{Pronounce|huh|LAWM|refs=<ref name="WDH5e-p4">{{Cite book/Waterdeep: Dragon Heist|4}}</ref>}}) was a [[human]] [[monk]] and priest of [[Tyr]] who lived in [[Neverwinter]] in [[1374 DR]] and in [[Waterdeep]] in [[1492 DR]].<ref name="WDH5e-p204" />{{WDH-time}}"
> — wiki extract line 66
> "| patron deity   = [[Tyr]]" — wiki extract line 22

**Savra Belabranta page, Order ally (campaign)**
> "- **Hlam:** A staunch ally of the Order, who leads a small monastic group devoted to Tyr from a cave on Mount Waterdeep (**Hlam**)."
> — `campaign/setting/notable-figures/order-of-the-gauntlet/01-savra-belabranta.md:42`

**Order of the Gauntlet organization page (campaign; the affiliation check)**
> "- **Hlam and the Order of the Even-Handed (ally):** The Order considers Hlam a staunch ally, and he leads a small monastic group devoted to Tyr from a cave on Mount Waterdeep (*Dragon Heist*, 5e; **Hlam**; **Tyr**)."
> — `campaign/setting/organizations/04-order-of-the-gauntlet.md:86`

**Adventure, the Order's ally text (page 204)**
> "In times of great peril, {@creature Hlam|WDH} can be called on to help. Sometimes he offers pearls of wisdom, and sometimes he descends from his cave to set things right with fisticuffs. He can show up at any point in the story as a helpful figure, and the characters can visit him in his cave if they need guidance or training. The Order of the Gauntlet considers him a staunch ally."
> — `sources/adventure-wdh.json:32130`

**Wiki, Neverwinter service under Oleff Uskar (edition: Volo's Guide to the North p.133, as the wiki cites it)**
> "Prior Hlam assisted [[Oleff Uskar|Reverend Judge Oleff Uskar]] as he presided over the [[Hall of Justice]] in Neverwinter. Hlam's duties included training those who worshiped Tyr in both the fields of justice and martial ability.<ref name="VoloN-p133" >{{Cite book/Volo's Guide to the North|133}}</ref>"
> — wiki extract line 72

### A3. Aurinax

**Adventure, the Vault of Dragons, Order of the Gauntlet row (page 98; a quest-time rule)**
> "{@creature Hlam|WDH} (see {@adventure appendix B|WDH|12}) arrives and aids the characters as best he can. He and {@creature Aurinax|WDH} met each other many years ago, and they are on fair speaking terms. {@creature Aurinax|WDH} is fond of the monk, and characters who negotiate with the dragon in {@creature Hlam|WDH}'s presence gain advantage on their Charisma (Persuasion) checks."
> — `sources/adventure-wdh.json:14846`

**Wiki, Aurinax (edition: WDH5e-p17,36,98)**
> "Hlam was a staunch ally of the [[Order of the Gauntlet]]. The [[Blackstaff]] [[Vajra Safahr]] often sent members of [[Force Grey]] to him for advice. Hlam and the [[gold dragon]] [[Aurinax]] were friends and spoke to each other regularly.<ref name="WDH5e-p17,36,98">{{Cite book/Waterdeep: Dragon Heist|17,36,98}}</ref>"
> — wiki extract line 69

**Vault of Dragons lore (campaign; a rule for the vault confrontation)**
> "  - **Oath-Release:** Aurinax accepts real authority. That means **Renaer Neverember** presented formally, the Masked Lord's Writ that **An Audience with the Open Lord** issues (the **Writ Issued** outcome), or a release phrase if the Stone or later research produced one. **Hlam**'s presence grants advantage on the Persuasion check that seals it."
> — `campaign/setting/lore/vault-of-dragons.md:69`

**Aurinax page, Relationships (campaign)**
> "**Relationships.** Aurinax is the guardian of the Vault of Dragons (placed by Dagult Neverember), the wielder of the dragonstaff of Ahghairon, an old acquaintance of Hlam, and the final gatekeeper for the 500,000 gp resolution in **Vault of Dragons**."
> — `campaign/setting/notable-figures/independents-allies/19-aurinax.md:25`

### A4. Vajra's visit (campaign only; not in any other source)

**Consulting Hlam, event file, "What Is Actually True" (campaign)**
> "- Hlam told Vajra two years ago that she was not listening, and she has neither climbed the slope nor sent anyone to him since."
> — `campaign/quests/faction-events/force-grey/m01-consulting-hlam/ev-01-consulting-hlam.md:23`

**Consulting Hlam, Vajra's own words (campaign qna)**
> "> > He told me I was not listening, and I have not climbed that slope since. Let him finish. I will hear it at the Tower."
> — `campaign/quests/faction-events/force-grey/m01-consulting-hlam/ev-01-consulting-hlam.md:60`

**Consulting Hlam, Hlam's own answer about Vajra (campaign qna; quest-time dialogue)**
> "> > She climbed up here once, asked me a question and argued with the answer. Perhaps she has learned to send people who listen."
> — `campaign/quests/faction-events/force-grey/m01-consulting-hlam/ev-01-consulting-hlam.md:178`

**Alexandrian Appendix C, Vajra's line (the only pre-quest mention of a relationship)**
> "She adds, with the air of someone providing context that is borderline relevant: \"Hlam and I have a complicated relationship. Don't mention my name unless he asks.\""
> — `sources/Appendix_C_-_Player_Faction_Missions.md:1673`

**Force Grey Factions Guide, Vajra's mandate (campaign)**
> "Vajra's mandate is the city, and in particular the parts that arcane threats touch. At campaign start she knows that magical coercion is spreading among Waterdhavians in positions of influence, and she suspects a link to the gang war. She knows the Black Network has split. Hlam's first message gives her only the shape of the old Black Network coming back, with no name attached. She doesn't yet know the Stone of Golorr has resurfaced, or that four factions are competing for the vault."
> — `campaign/guides/factions/06-force-grey.md:7`

### A5. The feelings, the Splinter and the resonance (day-one state, campaign)

**Consulting Hlam, overview (campaign)**
> "Hlam has felt the Splinter, the Black Network cell that broke away under Manshoon, drawing its net over the city again. He reads it as an old wrongness in a familiar shape and cannot give it a name. For tendays he has also felt a patient resonance beneath the city, which comes from the Stone of Golorr and the Vault of Dragons, though he does not know what it is."
> — `campaign/quests/faction-events/force-grey/m01-consulting-hlam/overview.md:23`

**Consulting Hlam, event file (campaign; adds "growing")**
> "- What he feels beneath the city is the abolethic resonance of the Stone of Golorr and the Vault of Dragons. It has been faint and steady for tendays, and it is growing. He does not know what it is."
> — `campaign/quests/faction-events/force-grey/m01-consulting-hlam/ev-01-consulting-hlam.md:20`

**Consulting Hlam, event file (campaign)**
> "- What he feels in the city is the Splinter, the Black Network cell that broke away under Manshoon, drawing its net again. He never says the name, and he does not say it when **Manshoon Named** is marked either."
> — `campaign/quests/faction-events/force-grey/m01-consulting-hlam/ev-01-consulting-hlam.md:19`

**Alexandrian Appendix C, Scene 3 (the same resonance, "weeks")**
> "This is the Stone of Golorr's influence registering on Hlam's senses — the abolethic artifact buried in the Vault below the Brandath Crypts, which has been radiating faint psychic resonance for weeks. He does not know what it is. He knows something is there. Vajra, when the party delivers this message, goes very still."
> — `sources/Appendix_C_-_Player_Faction_Missions.md:1718`

**Alexandrian Appendix C, Scene 3 (the second answer)**
> "If the check succeeds: *\"Evil's twin hides its face for now. Expect that to change before winter's end.\"* He will not elaborate if asked directly — the elaboration requires another successful check, DC 15. On a second success, he adds: \"An archmage thought dead has returned. He is rebuilding something. The shape of it is familiar to anyone who remembers what Waterdeep was like before it was rebuilt after the spellplague.\""
> — `sources/Appendix_C_-_Player_Faction_Missions.md:1704`

**Alexandrian Appendix C, Scene 3 (the Manshoon reading)**
> "He is referring to Manshoon. He knows what is happening. He is choosing how much to say with characteristic precision."
> — `sources/Appendix_C_-_Player_Faction_Missions.md:1706`

**Adventure, Vajra's Gray Hands mission (page 37)**
> "\"Seek out {@creature Hlam|WDH}, a monk who lives in a cave on the side of Mount Waterdeep. Ask him what he's heard about threats to the city, but try not to annoy him or overstay your welcome.\""
> — `sources/adventure-wdh.json:3796`
> "Those who climb the mountainside to reach the cave must succeed on a {@dc 12} Constitution saving throw or arrive with {@dice 1d4} levels of {@condition exhaustion}. Trying to get {@creature Hlam|WDH} (see {@adventure appendix B|WDH|12}) to share information requires a {@dc 12} Charisma (Persuasion) check. If the check succeeds, he tells the characters, \"Evil's twin hides its face for now. Expect that to change before winter's end.\" (This is an oblique reference to {@creature Manshoon|WDH}.) The characters can descend the mountain safely. {@i Reward}: Each Gray Hand character gains 1 renown."
> — `sources/adventure-wdh.json:3797`

### A6. How he treats visitors (day-one character, from the quest files and the appendices)

**Adventure, what visitors get (page 204)**
> "They usually return to the city confused, bruised, and not inclined to visit again."
> — `sources/adventure-wdh.json:32129`

**Alexandrian Appendix C, how he responds (mechanics, but the character is stated)**
> "**Earning His Cooperation.** DC 12 Charisma (Persuasion), but the approach matters more than the roll. Hlam responds to directness and sincerity; he will give Disadvantage to characters who appeal to authority, urgency, or flattery. A character who simply states the truth — \"We work for the Blackstaff. She needs to know what threats are moving against the city.\" — earns straight roll or Advantage."
> — `sources/Appendix_C_-_Player_Faction_Missions.md:1702`

**Consulting Hlam, event file, the cave opening (campaign)**
> "Hlam sits at the mouth of the cave and has watched the party climb for most of an hour. He dislikes visitors who come for validation, and he answers anyone who answers him honestly. Read the following aloud:"
> — `campaign/quests/faction-events/force-grey/m01-consulting-hlam/ev-01-consulting-hlam.md:93`

---

## B. Alignment, species, pronouns, stat block

**Alignment**
- Page: "*Calishite human hermit monk, lawful good, he/him*. Stat block: **Monk (with modifications)**." — `campaign/setting/notable-figures/independents-allies/14-hlam.md:5`
- Event file: "Hlam (Lawful Good, Calishite Human, he/him)" — `ev-01-consulting-hlam.md:107`
- Wiki: "| alignment5e    = [[Lawful good]]" — wiki extract line 61
- Adventure: the Hlam entry (`sources/adventure-wdh.json:32113` to `:32133`) gives no alignment.
- Verdict: campaign and wiki agree on lawful good. The adventure is silent.

**Species and ethnicity**
- Page: "*Calishite human hermit monk*" (`14-hlam.md:5`)
- Adventure: "This venerable human monk" (`sources/adventure-wdh.json:32129`). No ethnicity.
- Campaign: "Hlam is a Calishite human Monk" (`ev-01-consulting-hlam.md:18`); "Hlam (Lawful Good, Calishite Human, he/him)" (`:107`); "Hlam is a Calishite monk of indeterminate age" (`overview.md:21`); "Hlam is a Calishite human monk, a staunch ally of the Order of the Gauntlet, and he hears lies before they are finished." (`campaign/setting/deities/tyr.md:78`)
- Wiki: "| race           = [[Human]]" (wiki extract line 18); "| ethnicity      = [[Tethyrian]]<ref name="CSW3e-p49-50">" (wiki extract line 19). The reference is City of Splendors: Waterdeep, pp. 49-50.
- Verdict: species "human" agrees in every source. Ethnicity conflicts (D1).

**Pronouns**
- Page: "he/him" (`14-hlam.md:5`, `:9`)
- Event file: "he/him" (`ev-01-consulting-hlam.md:107`)
- Adventure: the entry uses "he" ("Sometimes he offers pearls of wisdom", `sources/adventure-wdh.json:32130`)
- Wiki: "| sex            = Male" (wiki extract line 17)

**Stat block**
- Page: "Stat block: **Monk (with modifications)**." (`14-hlam.md:5`); the Draft Notes say "Stat block remains "Monk (with modifications)" per event file and published adventure." (`14-hlam.md:107`)
- Event file: "Hlam is a Calishite human Monk" (`ev-01-consulting-hlam.md:18`). No "with modifications" in the event file.
- Overview: "No combat is expected and no stat block is needed. Hlam is a Monk far beyond the party, and he answers any attack with a bow and a refusal to speak." (`overview.md:10`)
- Adventure: no stat block in the Hlam entry (`sources/adventure-wdh.json:32113` to `:32133`). The appendix reference is a tag only.
- Wiki: "| challenge5e    = 16" (wiki extract line 62); "| class5e        = {{Class table|edition=5e|[[Cleric]]|5|[[Monk]]|20}}" (wiki extract line 63)
- "with modifications" is not found in any file for Hlam. Not sourced (D2).

**Voice (the page's Voice block)**
- The page's Voice block (`14-hlam.md:48` to `:63`) matches `.claude/skills/character-voices/voices/force-grey.md` (lines 23 to 37) with the wording changes listed in D10. It does not match `independents-allies.md`.

---

## C. Sentences on the current page and voice profile that narrate a quest event or depend on one

Current page: `campaign/setting/notable-figures/independents-allies/14-hlam.md`. Routed facts are cited to the file where they already live.

| # | Line | Sentence (exact) | Status | Where the fact already lives |
|---|---|---|---|---|
| 1 | L7 | "> - **Featured in:** **Trollskull Alley**, **Vault of Dragons**, **Consulting Hlam**" | Quest list (brief ruling 1). Route | `campaign/quests/act-i/trollskull-alley/ev-04-the-factions-come-calling.md:76` and `:78`; `ev-06-the-grand-opening.md:11` and `:130`; `campaign/structure/arc-j-vault-of-dragons.md:327` (the Vault of Dragons is pending conversion) |
| 2 | L13 | "Hlam's a venerable Calishite hermit monk who's lived in a cave halfway up Mount Waterdeep's western slope for longer than anyone in the city's thought to check." | Day-one. Sourced (A1) | `sources/adventure-wdh.json:32129`; `overview.md:21` |
| 3 | L15 | "Two years ago Vajra Safahr climbed the slope to ask him a question. She argued with his answer and hasn't returned or sent anyone since." | Day-one in form (before Ches 1). Source is quest-only (A4, D4) | `ev-01-consulting-hlam.md:23`; `overview.md:21` |
| 4 | L17 | "PCs who negotiate with Aurinax in Hlam's presence gain advantage on Persuasion checks." | A rule from the Vault of Dragons confrontation (quest-time). The acquaintance is day one | `campaign/setting/lore/vault-of-dragons.md:69`; `campaign/structure/arc-j-vault-of-dragons.md:166`; `sources/adventure-wdh.json:14846` |
| 5 | L19 | "**Personal goals.** Hlam wants to serve Tyr through the Way of the Sacred Fists, offer wisdom to those who can receive it, and intervene only when the peril is great enough to justify leaving his cave." | Copies Motivations (L44). Not a quest event; a ruling 17 problem (section G) | n/a |
| 6 | L27 | "- **Vajra Safahr:** The Blackstaff who climbed once, argued with his answer, and hasn't returned. \"Perhaps she's learned to send people who listen.\"" | The quoted sentence is Hlam's answer in the mission (quest dialogue, `ev-01-consulting-hlam.md:178`). The visit is day one | `ev-01-consulting-hlam.md:178` |
| 7 | L30 | "- **Aurinax:** An old acquaintance, the gold dragon bound in the Vault of Dragons. PCs negotiating with Aurinax in Hlam's presence gain advantage." | The advantage is the Vault rule (quest-time). The acquaintance is day one | `sources/adventure-wdh.json:14846`; `vault-of-dragons.md:69` |
| 8 | L31 | "- **The Splinter:** An old wrongness in a familiar shape. He feels its net drawing over the city but can't name it." | Day-one state (feeling), as the quest's "What Is Actually True" says | `ev-01-consulting-hlam.md:19`; `overview.md:23` |
| 9 | L32 | "- **The Stone of Golorr:** A patient resonance beneath the city that he feels but can't identify." | Day-one state. The setting page `stone-of-golorr-and-the-eyes.md:87` narrates it as "in Force Grey's first mission" (section E) | `ev-01-consulting-hlam.md:20`; `stone-of-golorr-and-the-eyes.md:87` |
| 10 | L73 to L77 | "> - He told Vajra she wasn't listening two years ago. She hasn't climbed the slope since, and he hasn't sought her out." | Day-one in form. "and he hasn't sought her out" has no source (D4) | `ev-01-consulting-hlam.md:23` (the first half only) |
| 11 | L62 (voice) | Page: "*Business:* \"Vajra sent you. She doesn't listen. Perhaps you will.\"" Force-grey profile: "*Business:* \"Vajra sent you. She does not listen. Perhaps you will.\"" (`force-grey.md:36`) | Presumes the Consulting Hlam brief (quest-time). Ruling 16 requires a day-one restatement in the profile and the page | `ev-01-consulting-hlam.md:27` (the brief) |
| 12 | L75 to L76 | The Secret's "- Hlam has felt the Splinter's net drawing over the city for tendays..." and "> - He has also felt a patient resonance beneath the city" | Day-one state. Same as rows 8 and 9 | `ev-01-consulting-hlam.md:19` and `:20` |
| 13 | L44 (Motivations, verbatim) | "**Motivations.** Hlam wants to serve Tyr through the Way of the Sacred Fists, offer wisdom to those who can receive it, and intervene only when the peril's great enough to justify leaving his cave." | Day-one. Keep verbatim (ruling 3). Its parts are sourced in A1 to A2 | `sources/adventure-wdh.json:32129` and `:32130` |

### C2. Where the quest-time Hlam events already live (routed; not for the day-one page)

- **Consulting Hlam (Force Grey mission 1)**: the Sending, the climb, the cave and the report. `campaign/quests/faction-events/force-grey/m01-consulting-hlam/ev-01-consulting-hlam.md:27` (the brief), `:93` (the cave), `:180` (what he offers unasked), `:208` (the report).
- **Trollskull Alley, ev-04**: "| Force Grey | Consulting Hlam | Climb Mount Waterdeep; ask a monk what he has heard about threats to the city |" — `campaign/quests/act-i/trollskull-alley/ev-04-the-factions-come-calling.md:76`; "**Force Grey Mission 1** delivers a key Undermountain thread: Hlam tells the party that \"evil's twin hides its face for now — expect that to change before winter's end.\" An oblique reference to Manshoon; recalibrates on a second hearing." — `ev-04-the-factions-come-calling.md:78`
- **Trollskull Alley, ev-06**: "**Force Grey Mission 1 payoff** — If the party completed Consulting Hlam before opening night, Hlam's warning about \"evil's twin\" and the recent deep-harbor movement correlate when placed next to the trader's observation. The party has now heard the same signal three times from three independent sources." — `campaign/quests/act-i/trollskull-alley/ev-06-the-grand-opening.md:130`
- **The Full Picture (Force Grey s01)**: "> > \"Hlam told me the buried thing is waking, and I filed it without understanding it. Your account puts a vault under this city, and I think that is what he felt.\"" — `campaign/quests/faction-events/force-grey/s01-the-full-picture/ev-01-the-full-picture.md:175`
- **Vault of Dragons, Scene 4 (Aurinax)**: the advantage rule. `sources/adventure-wdh.json:14846`; `campaign/setting/lore/vault-of-dragons.md:69`; `campaign/structure/arc-j-vault-of-dragons.md:166` ("Hlam's presence, if the party arranged it, grants advantage on the Persuasion check that seals the moment (per Hlam's established relationship with the dragon).")
- **Force Grey Factions Guide, mission row**: "| Joined, 2nd level | **Consulting Hlam** | Climb to the hermit monk Hlam's cave on Mount Waterdeep and ask what threats he has perceived. He answers honest visitors, and his second answer is a riddle about the old Black Network coming back. | +2 |" — `campaign/guides/factions/06-force-grey.md:70`
- **Gray Hands mission (adventure)**: `sources/adventure-wdh.json:3796` and `:3797` (quoted in A5).

---

## D. Conflicts

**D1. Ethnicity (campaign vs wiki)**
- Campaign: "Hlam is a Calishite human Monk" (`campaign/quests/faction-events/force-grey/m01-consulting-hlam/ev-01-consulting-hlam.md:18`)
- Campaign: "Hlam is a Calishite monk of indeterminate age" (`overview.md:21`)
- Campaign: "Hlam is a Calishite human monk, a staunch ally of the Order of the Gauntlet, and he hears lies before they are finished." (`campaign/setting/deities/tyr.md:78`)
- Wiki: "| ethnicity      = [[Tethyrian]]<ref name="CSW3e-p49-50">" (wiki extract line 19)
- Adventure: "This venerable human monk" (`sources/adventure-wdh.json:32129`). Silent on ethnicity.
- Higher ranked: the campaign (rank 1). Brief ruling 5 says a Faerûn ethnicity is required. The call is the orchestrator's.

**D2. Stat block**
- Page: "Stat block: **Monk (with modifications)**." (`campaign/setting/notable-figures/independents-allies/14-hlam.md:5`)
- Event file: "Hlam is a Calishite human Monk" (`ev-01-consulting-hlam.md:18`), with no modifications and no stat block.
- Wiki: "| challenge5e    = 16" and "| class5e        = {{Class table|edition=5e|[[Cleric]]|5|[[Monk]]|20}}" (wiki extract lines 62 and 63). The wiki's Monk 20 is not in any campaign file.
- Higher ranked: the campaign says "no stat block is needed" (`overview.md:10`). The page's label has no source. The wiki's Cleric 5 / Monk 20 and CR 16 conflict with the label.

**D3. Relationship with Aurinax**
- Adventure: "He and {@creature Aurinax|WDH} met each other many years ago, and they are on fair speaking terms." (`sources/adventure-wdh.json:14846`)
- Wiki: "Hlam and the [[gold dragon]] [[Aurinax]] were friends and spoke to each other regularly." (wiki extract line 69)
- Higher ranked: the adventure (rank 2). The page's "old acquaintance" matches the adventure.

**D4. The Vajra visit (campaign vs no other source)**
- Campaign: "Two years ago he told Vajra she was not listening" (`overview.md:21`); "Hlam told Vajra two years ago that she was not listening, and she has neither climbed the slope nor sent anyone to him since." (`ev-01-consulting-hlam.md:23`)
- Adventure, Appendix C, wiki: none of the three has the visit, "two years", or "not listening". Appendix C says only "Hlam and I have a complicated relationship" (`sources/Appendix_C_-_Player_Faction_Missions.md:1673`). The wiki says "The [[Blackstaff]] [[Vajra Safahr]] often sent members of [[Force Grey]] to him for advice." (wiki extract line 69).
- The campaign's Consulting Hlam files are the only source for the visit. Rulings 12 and 17 require an unsourced claim to carry `[research]` or `[design]`. The page does not tag it.

**D5. The Castle Ward clause and the cave**
- Campaign: "Hlam leads the Order of the Even-Handed ... from a cave halfway up Mount Waterdeep, which lies wholly inside the Castle Ward (`sources/adventure-wdh.json:31007`)" (`campaign/setting/deities/tyr.md:61`)
- Adventure line 31007 says the Castle Ward "encompasses ... all of Mount Waterdeep" (quoted in A1). It does not name Hlam or his cave. The cave is at line 32129.
- Higher ranked: the adventure (rank 2). The Tyr page's "lies wholly inside the Castle Ward" is a derived clause, not what line 31007 says.

**D6. The second answer and Manshoon**
- Adventure, Gray Hands mission: "(This is an oblique reference to {@creature Manshoon|WDH}.)" (`sources/adventure-wdh.json:3797`)
- Appendix C: "He is referring to Manshoon. He knows what is happening." (`sources/Appendix_C_-_Player_Faction_Missions.md:1706`)
- Appendix C's second answer names "An archmage thought dead has returned." (`:1704`). The campaign's second answer is a riddle: "> > A black net lay over this city once, and people slept beneath it without knowing." (`ev-01-consulting-hlam.md:158`)
- Campaign: "He never says the name, and he does not say it when **Manshoon Named** is marked either." (`ev-01-consulting-hlam.md:19`); the design notes say the riddle replaces the source's archmage line (`design-notes.md:17`).
- Higher ranked: the campaign (rank 1). The choice is recorded in `design-notes.md:17`.

**D7. The resonance: "tendays" vs "weeks"**
- Campaign: "It has been faint and steady for tendays, and it is growing." (`ev-01-consulting-hlam.md:20`)
- Appendix C: "which has been radiating faint psychic resonance for weeks" (`sources/Appendix_C_-_Player_Faction_Missions.md:1718`)
- Higher ranked: the campaign (rank 1). The page's "For tendays" is the campaign's.

**D8. The mission's renown and gate**
- Appendix B: "| 2nd | **Consulting Hlam** | ... | +1 |" (`sources/Appendix_B_-_Player_Factions.md:936`)
- Appendix C: "Each Gray Hand character gains **+1 Renown**." (`sources/Appendix_C_-_Player_Faction_Missions.md:1724`)
- Factions Guide: "| Joined, 2nd level | **Consulting Hlam** | ... | +2 |" (`campaign/guides/factions/06-force-grey.md:70`)
- Event file: "Each participating Force Grey member gains 2 base Renown for climbing to Hlam and reporting to Vajra." (`ev-01-consulting-hlam.md:302`)
- Gate: "It arrives at mid-morning on the first day that member has marked **Force Grey Joined** and reached 2nd level." (`ev-01-consulting-hlam.md:27`); "**Consulting Hlam** becomes available when an individual Force Grey member who has marked **Force Grey Joined** reaches 2nd level." (`overview.md:5`). The first-meeting event says: "**Consulting Hlam** becomes available when an individual Force Grey member reaches Renown 1 and 2nd level, and Vajra briefs it to that member by her own *Sending*." (`campaign/quests/faction-events/force-grey/00-first-meeting/ev-01-first-meeting.md:273`)
- Higher ranked: the campaign. The renown and the gate are not on the Hlam page. The drafter should not repeat Appendix B's "+1" or the first-meeting "Renown 1" gate.

**D9. Voice profiles (the two Hlam profiles)**
The page follows force-grey.md (`14-hlam.md:48` to `:63`). The force-grey profile's "Business" line ("Vajra sent you") is quest-time (C row 11). The independents profile has a different tagline, quirks, signature phrases and sample lines.

| Line | `independents-allies.md` (lines 264 to 278) | `force-grey.md` (lines 23 to 37) | Page `14-hlam.md` (lines 48 to 63) |
|---|---|---|---|
| Tagline | "*A serene hermit monk whose wisdom comes in riddles and whose rare anger comes in fists.*" (L265) | "*The venerable monk on the mountain: soft, slow, cryptic, and utterly certain of when to act.*" (L24) | "*A venerable monk on the mountain: soft, slow, cryptic, and utterly certain of when to act.*" (L50) |
| Sound | "A soft, dry, very old Calishite voice, amused and unhurried." (L267) | "A quiet, weathered voice that carries without raising. Long pauses between sentences feel deliberate, not hesitant." (L26) | same as force-grey (L52) |
| Sentence shape | "Short, cryptic statements and questions that answer questions. Proverbs that don't quite fit, on purpose." (L268) | "Slow, measured sentences with deliberate gaps. Answers questions with questions when the question misses the point. Never explains a riddle or repeats an answer." (L27) | same as force-grey (L53) |
| Word choice | "Parables about mountains, water and fists. Tyr invoked as \"the Even-Handed\". He calls visitors \"student\", whether or not they are one." (L269) | "Monastic and elemental vocabulary: breath, balance, the mountain, the Way. Calls every visitor \"student.\" References Tyr as \"the Even-Handed.\"" (L28) | same as force-grey (L54) |
| Swearing | "*Never · Plain · n/a.* Never. His disappointment is worse." (L270) | "*None · None · None.* He never swears. The absence of profanity is itself a discipline." (L29) | same as force-grey (L55) |
| Personality in speech | "Ancient serenity and dry humour. His patient disappointment in students shows as a long sigh and a repeated question. When he decides to act, his speech becomes very plain." (L271) | "Ancient serenity layered with dry humor. Patient disappointment in those who seek validation. Unyielding when justice requires intervention. Gentle curiosity about the world below the mountain." (L30) | same as force-grey (L56) |
| Quirks | "He answers \"How?\" with \"Why?\". He offers tea and then drinks it himself." (L272) | "He bows once before any violence — that is the only warning. He does not rise to meet a threat; the threat comes to him." (L31) | "He bows once before any violence — that's the only warning. He doesn't rise to meet a threat; the threat comes to him." (L57) |
| Signature phrases | "\"Why?\" / \"Again, student.\" / \"The mountain does not hurry.\"" (L273) | "\"Student.\" / \"You asked the wrong question.\" / \"The peril is not great enough.\"" (L32) | same as force-grey (L58) |
| Never | "He never explains a riddle, never boasts, and never intervenes lightly." (L274) | "He never swears, never explains a riddle, never repeats an answer, and never descends the mountain for a slight." (L33) | same as force-grey (L59) |
| Greeting | "You climbed a long way to ask a short question, student." (L276) | "Student. You have climbed far for an answer you already carry. Speak it, and we shall see if it holds." (L35) | same as force-grey (L61) |
| Business | "Tell me what you will do if I say no. Then you will not need me." (L277) | "Vajra sent you. She does not listen. Perhaps you will." (L36) | "Vajra sent you. She doesn't listen. Perhaps you will." (L62) |
| Under pressure | "Enough. Stand aside." (L278) | "*bows once* \"That was the warning. There will not be a second.\"" (L37) | same as force-grey (L63) |

**D10. Voice and page wording (force-grey vs page)**
- Force-grey Quirks: "that is the only warning" (`force-grey.md:31`); page: "that's the only warning" (`14-hlam.md:57`).
- Force-grey Quirks: "He does not rise to meet a threat" (`force-grey.md:31`); page: "He doesn't rise to meet a threat" (`14-hlam.md:57`).
- Force-grey Business: "She does not listen" (`force-grey.md:36`); page: "She doesn't listen" (`14-hlam.md:62`).
- Force-grey Tagline: "The venerable monk on the mountain" (`force-grey.md:24`); page: "A venerable monk on the mountain" (`14-hlam.md:50`).

**D11. The Draft Notes' claim about the stat label**
- The Draft Notes at `14-hlam.md:107` say the label is "per event file and published adventure". Neither the event file nor the adventure has "with modifications" (see section B).

---

## E. Stale lines in other files (not edited)

- `campaign/setting/deities/bahamut.md:81` cites `campaign/setting/notable-figures/independents-allies/14-hlam.md:26` for the Aurinax advantage. In the current page the Aurinax lines are `:17` and `:30`. Line 26 is blank. Stale.
- `campaign/setting/deities/tyr.md:61` says the cave "lies wholly inside the Castle Ward (`sources/adventure-wdh.json:31007`)". Line 31007 does not name Hlam or his cave (see D5).
- `campaign/quests/faction-events/force-grey/m01-consulting-hlam/design-notes.md:28` says "`campaign/guides/factions/06-force-grey.md:7` says Hlam gave Vajra \"Manshoon's shape\" at campaign start." The phrase "Manshoon's shape" is not in line 7. Line 7 says "Hlam's first message gives her only the shape of the old Black Network coming back, with no name attached." The design-notes quote is a misquote.
- `design-notes.md:29` says "The Notable Figures pages for Hlam and Vajra (`:8` in each) still list this mission under its old \"Force Grey Mission 1\" label." The current page has no "Force Grey Mission 1" label. Stale.
- `campaign/setting/lore/stone-of-golorr-and-the-eyes.md:87` says "Hlam felt an abolethic resonance for tendays in Force Grey's first mission". A setting page narrating a mission conflicts with brief ruling 1.
- `campaign/quests/act-i/trollskull-alley/ev-04-the-factions-come-calling.md:78` calls the first answer "An oblique reference to Manshoon". `ev-01-consulting-hlam.md:19` says the riddle never names Manshoon. The two campaign files disagree (D6).
- `campaign/quests/act-i/trollskull-alley/design-notes.md:45` calls it "Hlam's message (Force Grey Mission 1)". A label only.
- `campaign/structure/arc-b-trollskull-alley.md:145` has the same "oblique reference to Manshoon" line as ev-04. The structure doc is superseded (CLAUDE.md), so it is listed only as a cross-reference.

---

## F. Gaps a Background needs

For each gap: what the sources say, and what the drafter must stay consistent with. Any invented material carries `[design]` and is listed in the Draft Notes.

1. **Birth, parents, family.** No source. The wiki's family fields are blank (dob line 25, parents line 31, siblings line 33 in the wiki extract).
2. **Age.** No number. Adventure: "Although he ages, he suffers none of the frailty of old age." (`sources/adventure-wdh.json:32131`). Event: "so old that nobody on the mountain can say how old" (`ev-01-consulting-hlam.md:107`). Wiki: "| age            = " (blank, wiki extract line 21). Appendix C: "old in a way that makes it difficult to determine how old" (`sources/Appendix_C_-_Player_Faction_Missions.md:1697`). A Background may not give a number unless tagged `[design]`.
3. **Neverwinter.** The wiki says he lived in Neverwinter in 1374 DR and assisted Oleff Uskar (wiki extract lines 66 and 72). No campaign or adventure source mentions Neverwinter for Hlam. Whether the wiki's "Prior Hlam" is the same man is the wiki's claim. Tag any use `[research]` and note the edition (the wiki cites Volo's Guide to the North p.133).
4. **How he became grand master and how long he has lived in the cave.** The wiki says "In the late 15th century DR, Hlam lived in a cave on the slopes of Mount Waterdeep." (wiki extract line 74). The campaign says "for longer than anyone has thought to check" (`overview.md:21`). No year is given for either.
5. **Students and training.** The adventure says students "usually return to the city confused, bruised, and not inclined to visit again" (`sources/adventure-wdh.json:32129`). Nothing else.
6. **How he met Aurinax.** Only "met each other many years ago" (`sources/adventure-wdh.json:14846`) and the wiki's "friends" (wiki extract line 69). The circumstances are open.
7. **Vajra's visit.** Campaign only (D4). Any Background sentence about it carries `[research]` or `[design]`. The Secret's "he hasn't sought her out" has no source.
8. **Personal goals.** None sourced. The current paragraph (`14-hlam.md:19`) repeats Motivations (`:44`). The sourced hints in section G are the material to build from.
9. **Faith.** Tyr (`sources/adventure-wdh.json:32129`; wiki extract line 22). Nothing on personal devotion.
10. **Why the cave.** Hlam "sits at the mouth of the cave" and "gives only what he chooses to give" (`ev-01-consulting-hlam.md:93` and `:107`). No reason is given. The adventure says he "can show up at any point in the story as a helpful figure, and the characters can visit him in his cave if they need guidance or training" (`sources/adventure-wdh.json:32130`).

---

## G. Inner-life hints in the sources (exact quotes)

These are the sourced hints a Background or the Personal goals may use. They must not be contradicted.

- **Ages without frailty.** "Although he ages, he suffers none of the frailty of old age." — `sources/adventure-wdh.json:32131`
- **Sends visitors away confused.** "They usually return to the city confused, bruised, and not inclined to visit again." — `sources/adventure-wdh.json:32129`
- **Intervenes when peril is great.** "In times of great peril, {@creature Hlam|WDH} can be called on to help." — `sources/adventure-wdh.json:32130`
- **Watches the city and notices quiet.** "> > I sit here every day and look at the city, and some parts of it have gone quiet, and I notice quiet." — `campaign/quests/faction-events/force-grey/m01-consulting-hlam/ev-01-consulting-hlam.md:172`
- **Wants people to look for the answer.** "> > Why do you want me to say it for you, student? Look at the knots in your own city, and you will find the hands." — `ev-01-consulting-hlam.md:168`
- **Sends a message to Vajra.** "> > Tell her that from me. She will understand the half of it that matters." — `ev-01-consulting-hlam.md:200` (quest dialogue)
- **Sizes up visitors.** "He looks at the party with the assessment of someone who has looked at many people and found most of them either amusing or unremarkable." — `sources/Appendix_C_-_Player_Faction_Missions.md:1698`
- **Responds to directness, not flattery.** "Hlam responds to directness and sincerity; he will give Disadvantage to characters who appeal to authority, urgency, or flattery." — `sources/Appendix_C_-_Player_Faction_Missions.md:1702` (mechanics, but the character is stated)
- **Gentle curiosity about the world below.** "Gentle curiosity about the world below the mountain." — `.claude/skills/character-voices/voices/force-grey.md:30` (the page's Emotions has "gentle curiosity about the world below" at `14-hlam.md:42`)
- **Patient disappointment in visitors who seek validation.** "Patient disappointment in those who seek validation." — `force-grey.md:30`; independents: "His patient disappointment in students shows as a long sigh and a repeated question." — `independents-allies.md:271`
- **Unyielding when justice needs it.** "Unyielding when justice requires intervention." — `force-grey.md:30`
- **Will not explain a riddle.** "> > I do not explain riddles, student, so carry it down the mountain and see what it fits." — `ev-01-consulting-hlam.md:164` (quest dialogue)

---

## Not found

- **Hlam's age in years, birth, parents, family.** Searched: `sources/adventure-wdh.json` (Hlam entry 32113 to 32133), the campaign (all Hlam files), the wiki extract (lines 21 to 35). Not given.
- **The Order of the Even-Handed as its own page.** No file under `campaign/setting/organizations/` or `campaign/guides/factions/`. Searched by name.
- **A stat block for Hlam with "with modifications".** Searched: `sources/adventure-wdh.json`, `sources/Appendix_B_-_Player_Factions.md`, `sources/Appendix_C_-_Player_Faction_Missions.md`, the campaign, the wiki. Not found.
- **Alignment in the adventure.** The Hlam entry gives none (`sources/adventure-wdh.json:32113` to `:32133`).
- **Vajra's visit, "two years", "not listening" in the adventure, Appendices, or wiki.** Searched all four. Only campaign files.
- **Hlam in `sources/Act_III_Arc_D.md`, `Act_III_Arc_E.md`, `Appendix_D`.** Searched with `Hlam` across `sources/`. No match in these files.
- **Hlam in `sources/research/`.** Hits in the pass2, pass3, pass4 and pass5 bundles. The bundles are digests of the sources above. Not used as a source.
- **Hlam in `campaign/setting/organizations/05-force-grey.md`.** No match for Hlam. The page's Source References cite that file "(lines 69-70)" (`14-hlam.md:88`). Those lines are about Vajra's briefing and recruiting (`05-force-grey.md:69` and `:70`), not Hlam.

## Not readable

- `sources/Other remix files/Vajra Safahr, Zelifarn, and Deepwater Harbor quests.docx`. Named by `sources/SOURCE_GUIDE.md:696` as covering Vajra as Force Grey Blackstaff. It may hold Hlam material. Not opened (`.docx` cannot be read with these tools).
- `sources/Other remix files/The Waterdavian’s Guide to Waterdeep NPCs (my notes of a bunch of NPCs all in one place, before I made the more cleaned up NPC Guides).docx`. A secondary NPC reference (`SOURCE_GUIDE.md:695`). It may cover Hlam. Not opened.
- `sources/3. Player Character Factions.pdf`: the Force Grey section was not opened page by page. `SOURCE_GUIDE.md:165` to `:176` says the PDF covers Force Grey. The markdown transcriptions (`Appendix_B` line 936, `Appendix_C` lines 1656 to 1724) were used instead. Grep cannot search PDF text here.
