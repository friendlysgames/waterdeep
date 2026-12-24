# Pass 6 research notes: Parlek Lateriff

Page: `campaign/setting/notable-figures/independents-allies/13-parlek-lateriff.md`
Brief: `docs/plans/setting-compendium-pass6-brief.md` (rulings 1 to 19; user rulings Session 53)
Ruling used: Ches 1, 1492 DR is day one. No quest event names Parlek.
Organization page: none. "Black Tears" is not an organization in any file; it is Renaer's circle (`campaign/setting/notable-figures/independents-allies/02-renaer-neverember.md:25`).
Factions Guide: none.
Voice profile: `.claude/skills/character-voices/voices/independents-allies.md` (lines 246 to 260). The page has no Voice block yet (ruling 16).

## Method and caveats

- Campaign files: Grep, then Read for each long line. Quotes are copied from tool output. Line numbers are file lines.
- Published adventure: `sources/adventure-wdh.json` has no Parlek entry and no "Black Tears" line. Searched by name; nothing found.
- Alexandrian appendices: Parlek appears only as a row in two tavern patron tables (`sources/Appendix_D_-_Running_the_Tavern.md:1141`). Searched `sources/Appendix_B`, `Appendix_C`, `Appendix_D`, `Act_III_Arc_D.md`, `Act_III_Arc_E.md`: no other match.
- Wiki: the scratchpad extract `/tmp/claude-0/s/646798645033/scratchpad/wiki/13-parlek-lateriff.txt` exists and is not NOT FOUND. Cited as "wiki extract line N". It cites "Blackstaff Tower" (a novel, `wiki extract line 68`) with pages 182-183 and 305. The wiki's Parlek is a different job from the campaign's (see D1).
- `sources/research/` bundles: one line (`sources/research/pass3-bundles/vault-of-dragons/campaign-hits.txt:551`) quotes the page. No new source.
- `voicecheck.py` was not run. No file was edited except this notes file.

## Findings that change how the page is written

1. **Almost nothing about Parlek is sourced.** No adventure line, no Alexandrian appendix text and no quest file says anything about him beyond being a member of Renaer's circle and a tavern patron. The page's background, alignment, ethnicity, stat block and pronoun-by-prose are campaign assignments, not sourced facts (sections B and F).
2. **The wiki gives a different Parlek.** It describes a Mountainside sage, sorcerer and smith who made counterfeit jewelry, and who joined Renaer's circle in 1479 DR (`wiki extract lines 58, 61 and 63`). The campaign's page says "rogue" and "Spy" (`14-parlek-lateriff.md:5`). Brief ruling 12 says campaign decisions outrank the wiki, so the page's "rogue" stands, but the conflict has to be shown (D1).
3. **The alignment was assigned in a session, not sourced.** `session 5 handoff.md:73` records that "All six (Elra, Osco, Torlyn, Eiruk, Harug, Parlek) lacked alignment in their stat lines. Alignments assigned and committed (`c0c6bde`)." The page's "true neutral" is that assignment.
4. **The Black Tears name is campaign-only.** No adventure, appendix or wiki line uses it. The Appendix D table calls the same people "Renaer's Friends" (`Appendix_D_-_Running_the_Tavern.md:1130`). The wiki says "the group that Renaer was founding at [[Roarke House]] to replace the [[Moonstars]]" (`wiki extract line 63`). The drafter should know the name is a campaign coinage (D2).
5. **The page has no Background, no Personal goals and no Voice block.** The profile exists (`independents-allies.md:246` to `:260`).

---

## A. Background facts by theme

### A1. The wiki's Parlek (edition: Blackstaff Tower, a novel; the wiki's own page)

**Wiki, lead (the sage, sorcerer and smith)**
> "'''Parlek Lateriff''' was a sage, [[sorcerer]], and [[smith]] in the [[Mountainside]] ward of [[Waterdeep]]. He made replica and counterfeit jewelry for nobles, who paid him quite handsomely.<ref name="BST-p182-183"/>"
> — wiki extract line 58

**Wiki, home**
> "| home           = [[Mountainside]], [[Waterdeep]]<ref name="BST-p182-183">{{Cite book/Blackstaff Tower|182-183}}</ref>"
> — wiki extract line 13

**Wiki, how he came to Renaer (1479 DR)**
> "In [[1479 DR]], Parlek was approached by [[Renaer Neverember]] and his companions, who were on the run from the law after making an enemy of [[Khondar Naomal|Khondar "Ten-Rings" Naomal]]. Renaer convinced Parlek to let them hide in his house in exchange for ''[[The Annals of Kyrah]]'', three volumes that Parlek had long sought.<ref name="BST-p182-183"/>"
> — wiki extract line 61

**Wiki, the circle (1479 DR)**
> "A tenday later, Parlek was invited with many others to become a member of the group that Renaer was founding at [[Roarke House]] to replace the [[Moonstars]].<ref name="BST-p305">{{Cite book/Blackstaff Tower|305}}</ref>"
> — wiki extract line 63

**Wiki, appearances**
> "| novels = ''[[Blackstaff Tower (novel)|Blackstaff Tower]]''" (inside `{{Appearances}}`)
> — wiki extract line 68

### A2. The campaign's Parlek (no source; the page's own sentences)

**Page, Persona (campaign)**
> "**Persona.** To the world, Parlek is one of Renaer's friends, pleasant enough, easy to overlook. To those he trusts, he has already noted the exits, the armed patrons, and the bartender's tells. Deep down, Parlek's skills suggest a trained background he does not discuss, and the Black Tears do not ask."
> — `campaign/setting/notable-figures/independents-allies/13-parlek-lateriff.md:21`

**Page, Relationships (campaign)**
> "**Relationships.** Parlek is a member of Renaer's Black Tears, Harug's informal partner in the group's security (brains and brawn), and a man whose past is politely unexamined by his friends."
> — `campaign/setting/notable-figures/independents-allies/13-parlek-lateriff.md:25`

**Harug page, Relationships (campaign; the only other place Parlek's role is set)**
> "**Relationships.** Harug is a member of Renaer's Black Tears and the group's frontline fighter, paired informally with Parlek as the muscle-and-finesse pairing of the circle."
> — `campaign/setting/notable-figures/independents-allies/12-harug-shieldsunder.md:25`

**Renaer page, Relationships (campaign; the group's leader)**
> "**Relationships.** Renaer is the estranged son of Dagult Neverember (former Open Lord, current Lord of Neverwinter), the devoted friend of Floon Blagmaar, the closest living friend of Meloon Wardragon (whose changed behavior has him alarmed), a man who rescued Vajra Safahr from Khondar Naomal's agents and left the Blackstaff permanently in his debt, a Harper-adjacent ally of Mirt and Remi Haventree, and the leader of the Black Tears (his personal circle of trusted companions)."
> — `campaign/setting/notable-figures/independents-allies/02-renaer-neverember.md:25`

**Voice doc, the circle (campaign)**
> "The campaign's friends outside the factions: the celebrity who starts it all, Renaer and his Black Tears, the Portal's owner, and a scattering of specialists the party meets once or twice. The Black Tears drink together, so their six voices must sound clearly different around one table."
> — `.claude/skills/character-voices/voices/independents-allies.md:3`

### A3. The tavern table (campaign procedure and Alexandrian appendix; a random guest, not a history)

**Trollskull Manor guide, Renaer's Friends table (campaign)**
> "## Renaer's Friends Table (d20)" — `campaign/guides/trollskull-manor/06-tavern-time.md:84`
> "| 17 | Parlek Lateriff |" — `campaign/guides/trollskull-manor/06-tavern-time.md:95`

**Appendix D, Renaer's Friends table (Alexandrian)**
> "### Renaer's Friends Table" — `sources/Appendix_D_-_Running_the_Tavern.md:1130`
> "| 17 | Parlek Lateriff |" — `sources/Appendix_D_-_Running_the_Tavern.md:1141`

---

## B. Alignment, species, pronouns, stat block

**Alignment**
- Page: "*Chondathan human rogue, true neutral, he/him*. Stat block: **Spy**." — `campaign/setting/notable-figures/independents-allies/13-parlek-lateriff.md:5`
- Session handoff: "**Black Tears members missing alignment:** All six (Elra, Osco, Torlyn, Eiruk, Harug, Parlek) lacked alignment in their stat lines. Alignments assigned and committed (`c0c6bde`)." — `session 5 handoff.md:73`
- Adventure: no Parlek entry. Wiki: "| alignment5e    = " (blank, wiki extract line 54).
- Verdict: no source for "true neutral". It is a session assignment.

**Species and ethnicity**
- Page: "*Chondathan human*" (`14-parlek-lateriff.md:5`) and "Parlek Lateriff is a human rogue" (`:29`).
- Wiki: "| race           = [[Human]]" (wiki extract line 16). The ethnicity field is blank (wiki extract line 17).
- Adventure, Appendices, quest files: no Parlek line.
- Verdict: "human" is from the wiki (and the page). "Chondathan" has no source; it is `[research]` on the page.

**Pronouns**
- Page: "he/him" (`14-parlek-lateriff.md:5`). The page's prose uses "he" at `:21`, `:23` and `:25`.
- Wiki: "| sex            = Male" (wiki extract line 15).
- Pronoun note: the pronoun table cites the page prose (`docs/plans/npc-pronouns-table-group-a.md:30`). The wiki agrees.

**Stat block**
- Page: "Stat block: **Spy**." (`14-parlek-lateriff.md:5`).
- No source gives a stat block for Parlek. The wiki's class and challenge fields are blank (wiki extract lines 37 to 55). The Appendix D table row has no block (`Appendix_D_-_Running_the_Tavern.md:1141`).
- Verdict: "Spy" is unsourced. Brief ruling 12 says it is `[research]`.

**Voice**
- The profile at `.claude/skills/character-voices/voices/independents-allies.md` lines 246 to 260 (section D below). The page has no Voice block yet.

---

## C. Sentences on the current page and voice profile that narrate a quest event or depend on one

Current page: `campaign/setting/notable-figures/independents-allies/13-parlek-lateriff.md`.

| # | Line | Sentence (exact) | Status | Where the fact already lives |
|---|---|---|---|---|
| 1 | L7 | "> - **Featured in:** Background figure; no scripted appearance." | Accurate for the quest files (none name him). He is one of twenty random guests on the Renaer's Friends table | `campaign/guides/trollskull-manor/06-tavern-time.md:95`; `sources/Appendix_D_-_Running_the_Tavern.md:1141` |
| 2 | L11 | "**Resonance.** Parlek should inspire amusement with his gift for disappearing mid-conversation, trust with his reliability under pressure, and curiosity about what he does when the Black Tears are not together." | Day-one character; no quest event | n/a |
| 3 | L23 | "**Morale.** In a fight, Parlek would vanish. If escape is impossible, he fights with a spy's pragmatism: misdirection, cheap shots, and disengagement the moment an opening appears." | Day-one character (no fight is scripted for him) | n/a |

No quest-time sentence was found on the page or in the voice profile.

### C2. Quest and tavern references (none name Parlek beyond the tables)

- The only tavern hits are the two Renaer's Friends rows (`06-tavern-time.md:95`; `Appendix_D_-_Running_the_Tavern.md:1141`).
- No quest event under `campaign/quests/` names Parlek (grep of `parlek|lateriff` over `/home/user/waterdeep` excluding `docs/` found only the page, the voice doc, the Harug page and the two tables).

---

## D. Conflicts

**D1. The wiki's job and home vs the campaign's**
- Wiki: "Parlek Lateriff was a sage, [[sorcerer]], and [[smith]] in the [[Mountainside]] ward of [[Waterdeep]]." (`wiki extract line 58`)
- Campaign: "Parlek Lateriff is a human rogue and member of Renaer Neverember's Black Tears, easy to overlook, reliable under pressure, and possessed of skills his friends do not ask about." (`14-parlek-lateriff.md:29`)
- Higher ranked: the campaign (rank 1). Brief ruling 12 says the wiki is paraphrased with the edition tagged, and a conflict is shown. The wiki's source is the Blackstaff Tower novel.

**D2. The group's name**
- Campaign: "Parlek is a member of Renaer's Black Tears" (`14-parlek-lateriff.md:25`)
- Appendix D: "### Renaer's Friends Table" (`sources/Appendix_D_-_Running_the_Tavern.md:1130`)
- Wiki: "the group that Renaer was founding at [[Roarke House]] to replace the [[Moonstars]]" (`wiki extract line 63`). No name.
- Higher ranked: the campaign's name is used in every Notable Figures page. The Appendix's table and the wiki name no group. The drafter may keep "Black Tears" and should note that the Appendix calls the same people "Renaer's Friends".

**D3. The alignment**
- Page: "true neutral" (`14-parlek-lateriff.md:5`)
- Session handoff: "Alignments assigned and committed" (`session 5 handoff.md:73`)
- Wiki: alignment blank (wiki extract line 54). The wiki's Parlek is not the campaign's, so no conflict in fact; the page's value is a campaign decision.

**D4. The Spy block**
- Page: "Stat block: **Spy**." (`14-parlek-lateriff.md:5`). No other source gives a block.

**D5. Voice profile and page wording**
- The page has no Voice block, so no word conflict. The voice profile's "Never" line says "He never talks about his background" (`independents-allies.md:256`); the page's Persona says "Deep down, Parlek's skills suggest a trained background he does not discuss" (`14-parlek-lateriff.md:21`). The two agree.

---

## E. Stale lines in other files (not edited)

- None found for Parlek. The Harug research note (`docs/plans/setting-compendium-research-notes/pass6/independents-allies/12-harug-shieldsunder.md`) quotes the page's line 25 and is a docs file, so it is not a campaign source.
- `session 5 handoff.md:73` is a session log. It is the only source for the alignment assignment. Its wording is "assigned", so it is not a source for "true neutral" as a fact.

---

## F. Gaps a Background needs

For each gap: what the sources say, and what the drafter must stay consistent with. Invented material carries `[design]` and is listed in the Draft Notes.

1. **Birth, age, family, origin in Waterdeep.** No campaign or adventure source. The wiki's dob, parents, siblings and age fields are blank (wiki extract lines 23 to 35). The wiki gives "Mountainside" as home (wiki extract line 13); that is the wiki's Parlek.
2. **Trade.** The campaign gives none. The wiki's trade is a sage, sorcerer and smith who made counterfeit jewelry for nobles (wiki extract line 58). The campaign's "rogue" (`14-parlek-lateriff.md:5`) and "side work" (`:15`) do not say what the side work is. Any Background choice between these is a call.
3. **How he met Renaer.** The wiki: Renaer and his companions came to him in 1479 DR, on the run after making an enemy of Khondar "Ten-Rings" Naomal, and Parlek let them hide in his house for The Annals of Kyrah (wiki extract line 61). The campaign gives none. Tag any use `[research]` and name the edition (Blackstaff Tower).
4. **When he joined the circle.** The wiki: "A tenday later" (1479 DR), invited to the group at Roarke House (wiki extract line 63). The campaign does not say.
5. **His "trained background".** The page says "Deep down, Parlek's skills suggest a trained background he does not discuss" (`14-parlek-lateriff.md:21`). No source says what the training was. A Background must invent or leave it open, tagged `[design]`.
6. **Side work.** The page says "maintain whatever side work funds his comfortable habits" (`14-parlek-lateriff.md:15`). No source names the side work. A Background needs a `[design]` tag if it names one.
7. **Faith.** None. Do not give him a deity.
8. **Family, friends outside the circle, a place he lives now.** None sourced.
9. **Personal goals.** None sourced. The page has no Personal goals paragraph. The voice profile says he "never talks about his background" (`independents-allies.md:256`) and "answers questions about his past with pleasant nothing" (`independents-allies.md:253`), so any past must stay hidden in play.

---

## G. Inner-life hints in the sources (exact quotes)

These are the sourced hints a Background or Personal goals may use. They must not be contradicted.

- **Vanishes, then returns with the answer.** "He vanishes mid-conversation and turns up with the answer." — `.claude/skills/character-voices/voices/independents-allies.md:254`
- **Notes the room, aloud, as small talk.** "He notes the exits, the armed patrons and the bartender's tells aloud, as small talk." — `independents-allies.md:254`
- **Satisfaction shows as a small word.** "Satisfaction at a job done is a small \"Good.\"" — `independents-allies.md:253`
- **Never lets Renaer walk in blind.** "He never talks about his background, never draws attention, and never lets Renaer walk in blind." — `independents-allies.md:256`
- **Light and dry about danger.** "Light and dry (\"Well, that's shit timing.\"), never loud." — `independents-allies.md:252`
- **Wants to be useful without being noticed.** "Parlek wants to keep a low profile, be useful to Renaer without being noticed by anyone else, and maintain whatever side work funds his comfortable habits." — `campaign/setting/notable-figures/independents-allies/13-parlek-lateriff.md:15` (page Motivations, verbatim)
- **Books he long sought (wiki).** "in exchange for ''[[The Annals of Kyrah]]'', three volumes that Parlek had long sought." — `wiki extract line 61`
- **Makes counterfeit jewelry for nobles (wiki).** "He made replica and counterfeit jewelry for nobles, who paid him quite handsomely." — `wiki extract line 58`

---

## Not found

- **Parlek in `sources/adventure-wdh.json`.** Searched "Parlek" and "Lateriff". No match.
- **"Black Tears" in `sources/adventure-wdh.json`, `Appendix_B`, `Appendix_C`, `Appendix_D`, `Act_III_Arc_D.md`, `Act_III_Arc_E.md` and the wiki extracts.** Searched. No match.
- **Parlek in any quest file under `campaign/quests/`.** Searched "parlek|lateriff" over the repo, excluding `docs/`. The only hits are the page, the voice doc, the Harug page and the two tavern tables.
- **A stat block, challenge rating or class for Parlek.** Searched the wiki (fields blank), the adventure (no entry), the appendices (one row each). Not found.
- **"Chondathan" for Parlek.** Searched the repo. Not found for Parlek (Chondathan appears for other NPCs).
- **"Rogue" in any source except the campaign page.** Searched. Not found.
- **Parlek in `campaign/setting/organizations/` or `campaign/guides/factions/`.** No match.
- **Parlek in `sources/SOURCE_GUIDE.md`.** No match.

## Not readable

- `sources/Other remix files/Renaer Neverember Guide, his backstory and family secrets.docx` (`SOURCE_GUIDE.md:693`). Renaer's backstory and the circle may name Parlek or the group. Not opened (`.docx` cannot be read with these tools).
- `sources/Other remix files/The Waterdavian’s Guide to Waterdeep NPCs (my notes of a bunch of NPCs all in one place, before I made the more cleaned up NPC Guides).docx` (`SOURCE_GUIDE.md:695`). A secondary NPC reference that may cover Parlek. Not opened.
- `sources/27`-series PDFs and the Alexandrian PDFs were not searched for Parlek (the tavern table row is in the markdown transcription, `Appendix_D` line 1141). Grep cannot search PDF text here.
