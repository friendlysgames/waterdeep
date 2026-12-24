# Pass 6 research notes: Fala Lefaliir

Page: `campaign/setting/notable-figures/trollskull-community/04-fala-lefaliir.md`
Brief: `docs/plans/setting-compendium-pass6-brief.md` (rulings 1 to 19; user rulings Session 53)
Ruling used: Ches 1, 1492 DR is day one. Quest-time facts are in section C with their routed file.
Size call: not made here. Fala has a voice profile and quest roles (Fireball! witness, Ziraj's shelter). The major or minor call is the orchestrator's.
Organization page: none. No `campaign/setting/organizations/` page names Fala. Grep of that folder for "Fala" returned only `06-doom-raiders.md` lines 61, 101 and 156 (Ziraj's back table and the Factions Guide cross-reference).
Factions Guide: none. Fala is not a faction member. `campaign/guides/` names Fala only in `trollskull-manor/` and `gm-guide/structural-rules.md:102`.
Voice profile: `.claude/skills/character-voices/voices/trollskull-community.md` lines 61 to 75 ("### Fala Lefaliir").
Model notes used for format: `docs/plans/setting-compendium-research-notes/pass6/trollskull-community/01-talisolvanar-fellbranch.md`

## Method and caveats

- Campaign files: Grep and Read over `/home/user/waterdeep` (all folders) for `Fala|Lefaliir|Corellon's Crown`, then narrower folder searches. Quotes are copied from tool output. Line numbers are file lines.
- Published adventure: `sources/adventure-wdh.json`, quoted as the JSON string. JSON escapes are shown as plain quotes. `{@creature ...}` tags are left as written.
- Alexandrian Appendix D: `sources/Appendix_D_-_Running_the_Tavern.md` (markdown transcription). Appendix C: `sources/Appendix_C_-_Player_Faction_Missions.md`. Act III: `sources/Act_III_Arc_D.md`.
- Alexandrian PDF: `sources/27. Addendum A Night in Trollskull Manor.pdf`, PDF page 9 (printed p.186), read as an image. The quotes are transcriptions from the image. No shell was available, so `pdftotext` was not run and the text should be checked before it goes into prose.
- Wiki: the scratchpad extract `/tmp/claude-0/s/646798645033/scratchpad/wiki/04-fala-lefaliir.txt`, cited as "wiki extract line N". The wiki prints no edition on the body lines. Its infobox cites `WDH5e-p32`.
- Voice: `.claude/skills/character-voices/voices/trollskull-community.md`, cited by line.
- Pronoun table: `docs/plans/npc-pronouns-table-group-a.md` (cited by line).
- `voicecheck.py` was not run. Nothing was edited except this notes file. Nothing was committed.

## Findings that change how the page is written

1. **The page's "they/them" is supported by the adventure and the wiki, but two quest files use "she".** The adventure says Fala "gently requests to be addressed by name or as "they."" (`sources/adventure-wdh.json:3432`). `campaign/quests/act-ii/fireball/overview.md:28` and `campaign/quests/act-ii/fireball/ev-01-the-fireball.md:125` use "she" for Fala. Those lines are stale against the page (see D1 and E1).
2. **The greenhouse floor conflicts.** The adventure's entry says the third floor is the greenhouse (`sources/adventure-wdh.json:3431`). Its eyewitness entry says "the greenhouse on the second floor of my shop" (`sources/adventure-wdh.json:4477`). Ziraj's room is on the second floor in every source. See D2.
3. **No file ties Fala to Jeryth Phaulkon or the Emerald Enclave.** Grep of "Fala|Lefaliir" over the campaign returns no file in `notable-figures/emerald-enclave/`, `organizations/03-emerald-enclave.md` or `guides/factions/`. The adventure's Jeryth and Enclave lines (`sources/adventure-wdh.json:165`, `:1314` to `:1328`, `:3681` to `:3718`) do not name Fala. The page should not link them without a `[design]` tag.
4. **The shop is an herbalism shop and also a greenhouse.** The adventure calls it a "stately, three-story town house" with a greenhouse on the third floor (`sources/adventure-wdh.json:3431`). The campaign calls it "an herbalism shop" (page line 29) and "a greenhouse" (`campaign/gazetteer/waterdeep/north-ward.md:57`).
5. **The quest-time facts sit in several places.** Ziraj's shelter, the Fireball! witness account and the Ziraj's Last Hunt scenes are routed in section C2. None belongs on the day-one page.

---

## A. Background facts by theme

### A1. Origin, family and deity

**Adventure, T4 entry (page 32, id 09f)**
> "{@creature Fala Lefaliir|WDH} is an outgoing wood elf with long, braided hair. Like the elven god Corellon Larethian, Fala is neither male nor female. If referred to as \"he\" or \"she,\" Fala gently requests to be addressed by name or as \"they.\" Fala is friends with a member of the Zhentarim named Ziraj, who saved Fala's life. He visits Fala from time to time, and Fala has set aside a room for him on the second floor."
> — `sources/adventure-wdh.json:3432`

**Wiki, Personality (the patron deity and the same pronoun request)**
> "Fala had an outgoing personality. Like Fala's patron [[deity]] [[Corellon Larethian]], Fala was neither male nor female and requested to be referred to by name or by the pronoun "they"."
> — wiki extract line 71 (ref tag omitted)

**Wiki, infobox**
> "| patron deity   = [[Corellon Larethian]]" — wiki extract line 20
> "| languages      = [[Common]], [[Druidic language|Druidic]], [[Elven language|Elvish]]" — wiki extract line 21

**Wiki, lead (the only date in any source)**
> "'''Fala Lefaliir''' ({{Pronounce|FAH|lah|_|LEF|ah|leer|refs=<ref name="WDH5e-p4">{{Cite book/Waterdeep: Dragon Heist|4}}</ref>}}) was a [[wood elf]] herbalist in [[Waterdeep]] in the late 15{{th}} century [[DR]].<ref name="WDH5e-p32" />"
> — wiki extract line 64 (pronunciation template and ref tags omitted)

**Campaign, Fala page, Relationships (the guild)**
> "**Relationships.** Fala is a close friend of Ziraj the Hunter (Doom Raiders assassin, who keeps a room on Fala's second floor), a neighbor and confidant of Tally Fellbranch, and a member of the Guild of Apothecaries and Physicians. Fala uses they/them pronouns, reflecting Corellon Larethian's genderless nature."
> — `campaign/setting/notable-figures/trollskull-community/04-fala-lefaliir.md:25`

No source gives Fala's age, birthplace, parents, teacher, or how Fala came to Waterdeep.

### A2. The shop, its trade and its guild

**Adventure, heading**
> "T4. Corellon's Crown"
> — `sources/adventure-wdh.json:3427`

**Adventure, the building**
> "{@creature Fala Lefaliir|wdh}, an herbalist and a member of the Guild of Apothecaries and Physicians, operates out of this stately, three-story town house, the third floor of which has been converted into a greenhouse. Its translucent glass walls allow anyone on the street to see the rainbow of flowers blossoming within."
> — `sources/adventure-wdh.json:3431`

**Adventure, Services**
> "In addition to nonmagical herbal remedies, Fala sells potions of the types listed in the Fala's Potions table. Fala keeps {@dice 1d6} vials of each potion in locked cabinets behind the shop counter."
> — `sources/adventure-wdh.json:3447` (the table is "Fala's Potions" at `:3450`; the price rows are not copied here)

**Appendix D, profile heading**
> "*Corellon's Crown — CG wood elf, Druid*"
> — `sources/Appendix_D_-_Running_the_Tavern.md:1263`

**Campaign, Fala page, Overview**
> "Fala runs Corellon's Crown, an herbalism shop in Trollskull Alley, and is one of the party's most knowledgeable neighbors — unhurried, perceptive, and willing to share cures for ailments most apothecaries won't name."
> — `campaign/setting/notable-figures/trollskull-community/04-fala-lefaliir.md:29` (the "party's" wording is a quest-time phrase, see C)

**Campaign, Guilds**
> "**Fala Lefaliir** (Chaotic Good, Wood Elf, they/them) is an herbalist and a member of the Guild of Apothecaries and Physicians."
> — `campaign/setting/governance-and-guilds/guilds.md:50`

**Campaign, North Ward gazetteer**
> "- The party's tavern stands at its north end. The Bent Nail is a woodshop run by **Tally Fellbranch**, Steam and Steel is a forge run by **Embric** and **Avi**, and Corellon's Crown is a greenhouse kept by **Fala Lefaliir**."
> — `campaign/gazetteer/waterdeep/north-ward.md:57`

### A3. Temperament, habits and manner

**Appendix D, Appearance (1265)**
> "**Appearance:** Wears herbs woven into their hair. Eyes shift between grey and green depending on the light. Smells of earth and something that isn't quite identifiable."
> — `sources/Appendix_D_-_Running_the_Tavern.md:1265`

**Appendix D, Roleplaying Keys (1267)**
> "**Roleplaying Keys:** Speaks precisely and without small talk. Unnerving stillness when listening. Has strong opinions about tea."
> — `sources/Appendix_D_-_Running_the_Tavern.md:1267`

**Appendix D, Topic 4 (1273)**
> "4. Has noticed something moving in the sewer access near the manor's cellar at night. Doesn't know what it is. Is not frightened by this, merely curious, which is somehow more alarming."
> — `sources/Appendix_D_-_Running_the_Tavern.md:1273`

**Trollskull Manor guide, Notable Patrons (08-notable-patrons.md:28)**
> "Speaks without small talk; unnerving stillness when listening; strong opinions about tea."
> — `campaign/guides/trollskull-manor/08-notable-patrons.md:28`

**Voice profile, Personality in speech (line 68)**
> "- **Personality in speech:** Curious and protective. Fala is fascinated by poisons and dangers, and it shows in their enthusiasm. Anger at exploitation is quiet and cold. On Ziraj, total silence, or an easy change of subject."
> — `.claude/skills/character-voices/voices/trollskull-community.md:68`

### A4. Neighbors and the Ziraj tie

**Campaign, Ziraj page (the room and the friendship; the first sentence is day-one)**
> "Ziraj saved Fala Lefaliir's life, and Fala has set aside a room for him on the second floor of Corellon's Crown (*Dragon Heist*, 5e)."
> — `campaign/setting/notable-figures/doom-raiders/06-ziraj-the-hunter.md:24` (the rest of the line is `[design]`: "He has never told anyone how it happened, and Fala has never asked him to `[design]`")

**Campaign, Tally page, Relationships (the neighbor link)**
> "**Relationships.** Tally is the brother of Melannor Fellbranch (Emerald Enclave contact at Phaulkonmere), and a longtime neighbor of Fala Lefaliir and Embric."
> — `campaign/setting/notable-figures/trollskull-community/01-talisolvanar-fellbranch.md:25`

**Campaign, Trollskull Alley overview**
> "- **Fala Lefaliir** (independent) — herbalist at Corellon's Crown; knows Ziraj the Hunter; potential fireball victim"
> — `campaign/quests/act-i/trollskull-alley/overview.md:33`

### A5. Time in post

- The wiki's only date is the "late 15th century DR" lead (wiki extract line 64). The adventure, the campaign and Appendix D give no date for when Fala opened the shop or came to the North Ward.

---

## B. Alignment, species, pronouns, stat block

**Alignment**
- Page summary: "> - *Wood elf herbalist, chaotic good, they/them*. Stat block: **Druid**." — `campaign/setting/notable-figures/trollskull-community/04-fala-lefaliir.md:5`
- Adventure: "Fala is chaotic good." — `sources/adventure-wdh.json:3437`
- Wiki: "| alignment5e    = [[Chaotic good]]" — wiki extract line 60
- Appendix D: "*Corellon's Crown — CG wood elf, Druid*" — `sources/Appendix_D_-_Running_the_Tavern.md:1263`
- Trollskull Manor guide: "**Fala Lefaliir** *(Corellon's Crown, CG wood elf, Druid)*" — `campaign/guides/trollskull-manor/08-notable-patrons.md:27`
- All sources agree: chaotic good.

**Species**
- Adventure: "{@creature Fala Lefaliir|WDH} is an outgoing wood elf" — `sources/adventure-wdh.json:3432`
- Adventure racial traits: "Fala has these racial traits: Fala has advantage on saving throws against being {@condition charmed}, and magic can't put Fala to sleep. Fala has a walking speed of 35 feet and darkvision out to a range of 60 feet. Fala speaks Common, Druidic, and Elvish." — `sources/adventure-wdh.json:3438`
- Wiki: "| race           = [[Wood elf]]" — wiki extract line 16
- Campaign: "> - *Wood elf herbalist, chaotic good, they/them*." — page line 5
- All sources agree: wood elf.

**Pronouns**
- Page: "Fala uses they/them pronouns, reflecting Corellon Larethian's genderless nature." — `campaign/setting/notable-figures/trollskull-community/04-fala-lefaliir.md:25`
- Adventure: "Fala gently requests to be addressed by name or as "they."" — `sources/adventure-wdh.json:3432`
- Wiki: "requested to be referred to by name or by the pronoun "they"" — wiki extract line 71. The infobox says "| gender         = Neither" (wiki extract line 15).
- Pronoun table, the group A file: "| Fala Lefaliir | trollskull-community/04-fala-lefaliir.md:5 | they/them | user ruling; page Relationships, line 25 ..." — `docs/plans/npc-pronouns-table-group-a.md:40`
- Other campaign pages that use they/them: `campaign/setting/governance-and-guilds/guilds.md:50`; `campaign/guides/gm-guide/structural-rules.md:102` ("| Fala Lefaliir (they/them) | ev-03 |"); `campaign/setting/notable-figures/doom-raiders/06-ziraj-the-hunter.md:40` ("- **Fala Lefaliir:** The wood elf herbalist, who uses they/them pronouns."); `campaign/quests/faction-events/doom-raiders/m06-zirajis-last-hunt/ev-01-zirajis-last-hunt.md:267` ("Fala Lefaliir (Chaotic Good, Wood Elf, they/them)"); `sources/Act_III_Arc_D.md:155` ("**Fala** (they/them), the wood elf herbalist who runs Corellon's Crown").
- Conflicts with "she": see D1.

**Stat block**
- Page summary: "Stat block: **Druid**." — `campaign/setting/notable-figures/trollskull-community/04-fala-lefaliir.md:5`
- Adventure: "{@creature Fala Lefaliir|wdh|Fala} is a {@creature druid}, with these changes:" — `sources/adventure-wdh.json:3433`
- Wiki: "| challenge5e    = 2" (wiki extract line 61) and "| class5e        = {{Class table|edition=5e|[[Druid]]|4}}" (wiki extract line 62).
- Appendix D: "*Corellon's Crown — CG wood elf, Druid*" — `sources/Appendix_D_-_Running_the_Tavern.md:1263`
- Agreement: all sources say Druid.

---

## C. Quest-time sentences on the current page and voice profile

Current page: `campaign/setting/notable-figures/trollskull-community/04-fala-lefaliir.md`. The page has no Background section yet. Its sections are Gamemaster's Summary, Roleplaying Information, Character Information and Overview.

| # | Line | Sentence (exact) | Status | Where the fact already lives |
|---|---|---|---|---|
| 1 | L7 | "> - **Featured in:** **Trollskull Alley**, **Fireball!**, **Ziraj's Last Hunt**" | Quest list. Route | Fireball!: `campaign/quests/act-ii/fireball/ev-01-the-fireball.md:114`. Ziraj's Last Hunt: `campaign/quests/faction-events/doom-raiders/m06-zirajis-last-hunt/overview.md:62` |
| 2 | L21 | "**Persona.** To the world, Fala is an outgoing wood elf herbalist with long braided hair who speaks without small talk and has strong opinions about tea. To those they trust, Fala is the person who shelters a Zhentarim assassin because he once saved their life, no questions asked. Deep down, Fala's curiosity runs deeper than their caution, and they know it." | Day-one. Shelter is present tense and the Ziraj page says he sleeps there "On Ches 1, 1492 DR" (`06-ziraj-the-hunter.md:26`). Keep | Adventure `:3432` |
| 3 | L23 | "**Morale.** In a fight, Fala would use druid magic to entangle or restrain before resorting to harm. They would die before betraying Ziraj's location to the Watch." | Day-one attitude. Keep | Voice profile line 71 ("never betrays Ziraj") |
| 4 | L25 | "**Relationships.** Fala is a close friend of Ziraj the Hunter (Doom Raiders assassin, who keeps a room on Fala's second floor), a neighbor and confidant of Tally Fellbranch, and a member of the Guild of Apothecaries and Physicians. ..." | Day-one in form. "confidant" has no source (see F5) | Adventure `:3432` (friendship, room); guild `:3431`; neighbor `01-talisolvanar-fellbranch.md:25` |
| 5 | L29 | "Fala runs Corellon's Crown, an herbalism shop in Trollskull Alley, and is one of the party's most knowledgeable neighbors — unhurried, perceptive, and willing to share cures for ailments most apothecaries won't name." | "the party's" presumes the party are neighbors. The Trollskull Manor deed is a quest reward. Restate as "the alley's" (ruling 1) | Deed: `campaign/quests/act-i/trollskull-alley/overview.md:6` ("The party holds the deed to Trollskull Manor, received from Volo Geddarm as payment for Floon Blagmaar's rescue.") |

**Voice profile, quest-time clauses (`.claude/skills/character-voices/voices/trollskull-community.md`, lines 61 to 75)**

Read line by line. No quest-time clause was found. The lines that name Ziraj ("On Ziraj, total silence", line 68; "never betrays Ziraj", line 71) describe a standing friendship. The sample "Under pressure: "Stand still. The roots will hold them."" (line 75) is not tied to a quest event. No change to the profile is proposed.

### C2. Where Fala's quest-time facts already live (routed; do not restate on the day-one page)

**Fireball!, ev-01 (the witness account)**
> "#### Fala Lefaliir" then "Greenhouse proprietor, second floor above Trollskull Alley. Was watering plants when the blast blew out the windows. Saw a cloaked man stoop over one of the bodies — the gnome — after the blast, badly burned, limping north toward the Bent Nail, looking back over his shoulder. This is Urstul Floxin."
> — `campaign/quests/act-ii/fireball/ev-01-the-fireball.md:114` to `:116`

**Fireball!, ev-01 (the fallback)**
> "> If Fala was the Trollskull Alley victim, she is dead in the alley. Substitute **Tally Fellbranch** as this witness — he watched the blast from the Bent Nail's doorway and provides the same account of the burned man limping north. The information is identical; the NPC differs."
> — `campaign/quests/act-ii/fireball/ev-01-the-fireball.md:125` (pronoun conflict, see D1)

**Fireball!, overview**
> "- **Fala Lefaliir** (neighbor, Trollskull Alley) — greenhouse proprietor; watched the burned man flee north; substituted by Tally Fellbranch if she was the Trollskull Alley victim"
> — `campaign/quests/act-ii/fireball/overview.md:28` (pronoun conflict, see D1)

**Adventure, eyewitness entry (the quest-time account)**
> "Fala saw {@creature Urstul Floxin|wdh} fleeing the scene with the {@item Stone of Golorr|WDH} in his clutches. He circled around the Bent Nail (see chapter 2, {@area T2|09b}) on his way out of Trollskull Alley."
> — `sources/adventure-wdh.json:4480`

**Alexandrian Act III, Fala's account**
> "Fala saw **Urstul Floxin**, wounded and retreating — the nimblewright had already taken the Stone; Floxin found the gnome empty-handed and limped away in furious confusion."
> — `sources/Act_III_Arc_D.md:161`

**Trollskull Alley, ev-03 (Fala's first visit, during renovation)**
> "**Fala Lefaliir (Corellon's Crown).** Brings a bundle of herbal remedies — hangover cures, sleep aids, mild pain relief — "practical gifts for a new business." Mentions offhandedly that a friend visits the second floor and might knock if he sees a light on late. Does not name Ziraj the Hunter. **Thread: Two Zhentarims.** ..."
> — `campaign/quests/act-i/trollskull-alley/ev-03-the-neighbors.md:23`

**Trollskull Alley, ev-07 (victim table)**
> "| Fala Lefaliir | ev-03 | Ziraj's shelter gone; Doom Raiders thread cut. **Note:** Selecting Fala removes them from **The Witnesses** Event in Fireball; adjust that event accordingly. |"
> — `campaign/quests/act-i/trollskull-alley/ev-07-the-twin-parades.md:64`

**Doom Raiders, Yellowspire Job (the back-table handover; social block)**
> "Fala Lefaliir (Chaotic Good, Wood Elf, they/them) :: the herbalist who shelters him and pours tea before anyone speaks."
> — `campaign/quests/faction-events/doom-raiders/m05-the-yellowspire-job/ev-01-the-yellowspire-job.md:350`
> "Ziraj and Fala Lefaliir give them to Doom Raiders members at Corellon's Crown, in either version."
> — `campaign/quests/faction-events/doom-raiders/m05-the-yellowspire-job/overview.md:56`

**Doom Raiders, Ziraj's Last Hunt (the shelter scene)**
> "- **Fala Lefaliir** (independent): shelters Ziraj at Corellon's Crown and treats his wounds."
> — `campaign/quests/faction-events/doom-raiders/m06-zirajis-last-hunt/overview.md:62`
> "A lantern burns in the upstairs window of Corellon's Crown, and the glass walls below are dark and beaded with damp. The door opens before Yagra can knock, and Fala Lefaliir stands in it with a kettle in one hand and their sleeves rolled to the elbow."
> — `campaign/quests/faction-events/doom-raiders/m06-zirajis-last-hunt/ev-01-zirajis-last-hunt.md:90`

**Appendix C, Scene 3 (Corellon's Crown Greenhouse, a mission scene)**
> "When the City Watch arrives at Corellon's Crown — either because the party alerted them, or because the sound of the confrontation attracted attention — Fala Lefaliir is also awake, drawn by the noise."
> — `sources/Appendix_C_-_Player_Faction_Missions.md:666`
> "He has been sleeping in my greenhouse for a week," Fala says quietly, to no one in particular. "He fixed the leak in the east gutter. I was going to ask him to leave, and I didn't, and I am not sure now whether that was right."
> — `sources/Appendix_C_-_Player_Faction_Missions.md:670`

**Trollskull Manor guide, tavern time (the calendar rows)**
> "| Ches 21–30, after the fireball | Tally Fellbranch, Embric & Avi, Fala Lefaliir | 6: a City Watch patrol arrests a patron | The alley counts its dead. The Watch is sweeping the North Ward for fireball witnesses, and the arrest shows the party how hard the city is leaning on the neighborhood. |"
> — `campaign/guides/trollskull-manor/06-tavern-time.md:27`
> "| Kythorn 21–30, if **Cassalanter Villa** is not complete | Faction Contact (slot 17), Floon Blagmaar, Fala Lefaliir | 8: the Cassalanters ("Willifort Crowelle") | Ten days before Founders' Day, the Cassalanters check whether the party is still a threat. |"
> — `campaign/guides/trollskull-manor/06-tavern-time.md:33`

**Gazetteer, North Ward hook (the fireball may kill Fala)**
> "- Hook: the **Fireball!** blast hits the alley at first light on Ches 22. It kills twelve in a 20-foot radius, including three North Ward servants out on early errands, and it may kill Fala or Tally."
> — `campaign/gazetteer/waterdeep/north-ward.md:59`

**Structural rules, victim row**
> "| Fala Lefaliir (they/them) | ev-03 | Ziraj's shelter gone; the Doom Raiders thread cut. If Fala dies, Tally replaces them as the eyewitness in **Fireball!** ev-01. |"
> — `campaign/guides/gm-guide/structural-rules.md:102`

---

## D. Conflicts

**D1. Pronoun (they/them or she/her)**
- Adventure: "Fala gently requests to be addressed by name or as "they."" — `sources/adventure-wdh.json:3432`
- Wiki: "requested to be referred to by name or by the pronoun "they"" — wiki extract line 71
- Page, guild, structural rules, Act III and the Doom Raiders files: they/them (see B).
- Fireball! overview: "if she was the Trollskull Alley victim" — `campaign/quests/act-ii/fireball/overview.md:28`
- Fireball! ev-01: "she is dead in the alley" — `campaign/quests/act-ii/fireball/ev-01-the-fireball.md:125`; and "This distinction matters when the party cross-references her account with Jezrynne's." — `campaign/quests/act-ii/fireball/ev-01-the-fireball.md:120`
- Higher ranked: the adventure (rank 2). The campaign page and the pronoun table (rank 1) agree with it. The two Fireball! lines are stale.

**D2. Greenhouse floor**
- Third floor: "the third floor of which has been converted into a greenhouse" — `sources/adventure-wdh.json:3431`; "The greenhouse on the third floor of Corellon's Crown is a glass-and-iron structure built as an extension of the upper story" — `sources/Appendix_C_-_Player_Faction_Missions.md:649`; "whose third floor had been converted into a greenhouse" — wiki extract line 74.
- Second floor: "I was watering plants in the greenhouse on the second floor of my shop" — `sources/adventure-wdh.json:4477`. Act III: "was watering plants in their second-floor greenhouse" — `sources/Act_III_Arc_D.md:155`. Fireball!: "Greenhouse proprietor, second floor above Trollskull Alley." — `campaign/quests/act-ii/fireball/ev-01-the-fireball.md:116`
- Higher ranked: the adventure (rank 2) states both floors across its two entries. Appendix C (rank 3) and Act III (rank 3) state one each. The campaign's own quest file says second floor. The orchestrator must choose. The Ziraj room is on the second floor in all sources.

**D3. Shop type**
- "an herbalism shop in Trollskull Alley" — page line 29
- "is a greenhouse kept by **Fala Lefaliir**" — `campaign/gazetteer/waterdeep/north-ward.md:57`
- "operates out of this stately, three-story town house" — `sources/adventure-wdh.json:3431`
- Not a true conflict. The page can say herbalist shop with a greenhouse floor, and the orchestrator picks the floor (D2).

**D4. Affiliation label**
- Page: "> - **Affiliation:** Trollskull Alley community" — page line 6
- Trollskull Alley overview: "(independent)" — `campaign/quests/act-i/trollskull-alley/overview.md:33`
- Doom Raiders m05 overview: "**Fala Lefaliir** (independent; Fala is Ziraj's friend in the Trollskull Alley community, not a member)" — `campaign/quests/faction-events/doom-raiders/m05-the-yellowspire-job/overview.md:77`
- No organization page covers the Trollskull community. Ruling 6 says labels are checked against organization pages, not quest summaries. The page keeps "Trollskull Alley community". Fala is not in the Doom Raiders organization.

**D5. Relationship to Jeryth Phaulkon or the Enclave**
- No conflict. No file gives Fala an Enclave or Jeryth tie. See Findings 3 and F4.

**D6. Existing conflict note in another page**
- `campaign/setting/notable-figures/doom-raiders/06-ziraj-the-hunter.md:130`: "> - **Conflicts:** Corellon's Crown. `06-doom-raiders.md:64` and `gazetteer/waterdeep/north-ward.md:57` call it a greenhouse, and `04-fala-lefaliir.md:29` calls it an herbalism shop in Trollskull Alley. The page names it without a type." The Ziraj page does not name the floor.

---

## E. Stale lines in other files (not edited)

- **E1.** `campaign/quests/act-ii/fireball/overview.md:28` ("if she was") and `campaign/quests/act-ii/fireball/ev-01-the-fireball.md:120` and `:125` ("her account", "she is dead"). Pronoun against the page (see D1).
- **E2.** `campaign/setting/deities/corellon-larethian.md:69` quotes the Fala page as "reflecting Corellon Larethon's genderless nature". The Fala page says "Larethian" (line 25). The deity page misspells the god's name in its quote.
- **E3.** `campaign/quests/act-ii/fireball/ev-01-the-fireball.md:116` (second floor) against `sources/Appendix_C_-_Player_Faction_Missions.md:649` (third floor) and `sources/adventure-wdh.json:3431` (third floor). See D2.
- **E4.** `campaign/setting/deities/corellon-larethian.md:86` says "keep Fala's shop a warm, ordinary place". It is a tone note and states no fact.

---

## F. Gaps a Background would need that no source gives

1. **Birth, age, parents, family, birthplace, and how Fala came to Waterdeep.** No source. The wiki gives only the "late 15th century DR" lead (wiki extract line 64). Any Background sentence on these carries `[design]` or `[research]`.
2. **When and how Fala opened Corellon's Crown, and training.** No source gives a date or teacher. The Guild of Apothecaries and Physicians membership has no date (`guilds.md:50`).
3. **How Fala and Ziraj met and how Ziraj saved Fala.** The adventure says only that Ziraj "saved Fala's life" (`sources/adventure-wdh.json:3432`). The Ziraj page says "He has never told anyone how it happened, and Fala has never asked him to `[design]`" (`06-ziraj-the-hunter.md:24`). The Background must not give the event without `[design]`.
4. **Any Enclave, Jeryth or Melannor tie.** None in any file. A Background that links Fala to them is `[design]`, and it must not add a plot hook that needs a quest event (brief ruling 17).
5. **The "confidant" of Tally.** The phrase "a neighbor and confidant of Tally Fellbranch" (page line 25) has no source. Tally's page says only "a longtime neighbor of Fala Lefaliir and Embric" (`01-talisolvanar-fellbranch.md:25`). Mark the word `[research]` or drop it.
6. **Faith beyond Corellon.** Corellon is the patron (wiki extract line 20). No shrine exists in the campaign (`campaign/setting/deities/corellon-larethian.md:62`: "Corellon's Crown in Trollskull Alley is a herbalism shop, and no file describes a shrine there.").
7. **Potion list.** The table exists (`sources/adventure-wdh.json:3450`, "Fala's Potions"). The rows were not copied into this note.

---

## G. Inner-life hints in the sources (exact quotes)

- **Curiosity over caution.** "Deep down, Fala's curiosity runs deeper than their caution, and they know it." — page line 21
- **Not frightened, only curious.** "Is not frightened by this, merely curious, which is somehow more alarming." — `sources/Appendix_D_-_Running_the_Tavern.md:1273`
- **Fascination with danger.** "Fala is fascinated by poisons and dangers, and it shows in their enthusiasm." — `.claude/skills/character-voices/voices/trollskull-community.md:68`
- **Refusal to speak.** "They would die before betraying Ziraj's location to the Watch." — page line 23
- **Ziraj's room, as the adventure keeps it.** "Fala has set aside a room for him on the second floor." — `sources/adventure-wdh.json:3432`
- **Ziraj sleeps there.** "On Ches 1, 1492 DR Ziraj sleeps in Fala's second-floor room on the nights when he is in the North Ward" — `campaign/setting/notable-figures/doom-raiders/06-ziraj-the-hunter.md:26` (tagged `[design]` in the source)
- **Stillness and tea.** "Fala pours tea before answering and names the blend. Fala stares without blinking while listening, then speaks all at once." — `.claude/skills/character-voices/voices/trollskull-community.md:69`
