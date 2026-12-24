# Pass 6 research notes: Hadra Stonebread

Page: `campaign/setting/notable-figures/independents-allies/15-hadra-stonebread.md`
Brief: `docs/plans/setting-compendium-pass6-brief.md` (rulings 1 to 19; user rulings Session 53)
Ruling used: Ches 1, 1492 DR is day one. Hiring her for the tavern, the interview and the tavern's fame are quest-time (section C).
Organization page: none. Her Cassalanter tie is on `campaign/setting/notable-figures/cassalanters/03-willifort-crowelle.md` (her entry is line 44, see below). No Cassalanter organization line names her.
Factions Guide: none. The page's "Independent (ally)" label has no source (D7).
Voice profile: `.claude/skills/character-voices/voices/independents-allies.md` (lines 282 to 296). The page has no Voice block yet (ruling 16).

## Method and caveats

- Campaign files: Grep, then Read for each long line. Quotes are copied from tool output. Line numbers are file lines.
- Published adventure: `sources/adventure-wdh.json` has no Hadra entry. Searched "Hadra" and "Stonebread": no match.
- Alexandrian appendices: Appendix D (`sources/Appendix_D_-_Running_the_Tavern.md`) has her as "Candidate 1" for the cook post (lines 312 to 329). This is a markdown transcription of the Alexandrian Addendum. The PDF was not checked (see Not readable).
- Wiki: `/tmp/claude-0/s/646798645033/scratchpad/wiki/15-hadra-stonebread.txt` reads "NOT FOUND: no wiki page under Hadra Stonebread". No wiki line exists for her.
- `sources/research/`: one hit (`sources/research/pass4-bundles/cassalanters/campaign-hits.txt:115`), which is a long line that only repeats the Cassalanter page's mention.
- `voicecheck.py` was not run. No file was edited except this notes file.

## Findings that change how the page is written

1. **Appendix D describes a different Hadra from the campaign.** Appendix D: "*LG female dwarf, Commoner. A genuinely talented cook with a complicated past.*" (line 313), and "She is a stout shield dwarf in her middle years" (line 316). The page says "Illuskan human retired cook, lawful neutral, she/her" (`15-hadra-stonebread.md:5`). The Trollskull staff guide agrees with the page: "LN Illuskan human" (`campaign/guides/trollskull-manor/03-staff-and-hiring.md:64`). The species and alignment need a call (D1).
2. **The campaign files disagree about whom she knows.** The Cassalanter page and the page say she knows Willifort Crowelle (`03-willifort-crowelle.md:44`; `15-hadra-stonebread.md:25`). The Trollskull staff guide and Appendix D say she recognises Victoro or Ammalia Cassalanter (`03-staff-and-hiring.md:64`; `Appendix_D_-_Running_the_Tavern.md:321`). See D5.
3. **Her leaving is different.** The page says she "left" and that Willifort "noticed the day she left" (`15-hadra-stonebread.md:13`, `:21`). Appendix D says the family "fell into debt and discharged their staff. She took the dismissal without complaint" (line 319).
4. **Secrecy conflict.** Appendix D says she has "complicated feelings about having served people who turned out to be devil-worshippers" (line 321). Brief ruling 7 and the Cassalanter secrecy rule say nobody outside the household and the cult knows about the pact. The voice profile says she "never mentions infernalism, because she doesn't know" (`independents-allies.md:292`). See D6.
5. **The page has no Background, no Personal goals and no Voice block.** The profile is at `independents-allies.md:282` to `:296`.

---

## A. Background facts by theme

### A1. Her cooking and her household years (Appendix D, the Alexandrian candidate)

**Appendix D, candidate heading and stats**
> "**Candidate 1 — Hadra Stonebread**"
> "*LG female dwarf, Commoner. A genuinely talented cook with a complicated past.*"
> — `sources/Appendix_D_-_Running_the_Tavern.md:312` and `:313`

**Appendix D, the narrative (the whole passage)**
> "    <p>She is a stout shield dwarf in her middle years, with flour on her hands that she has not entirely managed to clean off, and the smell of woodsmoke and spiced meat that seems to follow her independently of any kitchen. She sets a small cloth parcel on the table without explanation. When it is not immediately opened, she opens it herself, revealing four small pastries — each one different. \"I made these this morning,\" she says. \"Before I came. Eat them and then we can talk about whatever you want to talk about.\" She sits back and folds her arms and waits with the patience of someone who knows her work speaks for itself.</p>"
> — `sources/Appendix_D_-_Running_the_Tavern.md:316`

**Appendix D, her history (the whole paragraph)**
> "The pastries are extraordinary. Hadra was the head cook at a prominent noble household in the Sea Ward for twelve years until the family fell into debt and discharged their staff. She took the dismissal without complaint and has been between positions for two months. She will not discuss the household by name."
> — `sources/Appendix_D_-_Running_the_Tavern.md:319`

**Appendix D, Hidden Quality (the employer)**
> "**Hidden Quality:** The noble family she worked for — the Cassalanters — are one of the campaign's four villain factions. She knows nothing of their crimes; she cooked their meals, and she has complicated feelings about having served people who turned out to be devil-worshippers. She will recognize Victoro or Ammalia Cassalanter on sight and will need a moment to collect herself. This is information the characters will eventually want."
> — `sources/Appendix_D_-_Running_the_Tavern.md:321`

**Appendix D, Faction Note (what she knows)**
> "**Faction Note:** No affiliation. However, her twelve years in the Cassalanter household mean she knows the names, faces, and habits of their extended household network — guests, staff, cult members who attended \"private suppers.\" This intelligence is available if the characters ask the right questions at the right time."
> — `sources/Appendix_D_-_Running_the_Tavern.md:323`

**Appendix D, wage (the cook candidate's pay)**
> "**Wage:** 8 gp/tenday."
> — `sources/Appendix_D_-_Running_the_Tavern.md:325`

### A2. The Trollskull staff guide's version (campaign)

**Trollskull staff guide, cook candidate table (the row, whole)**
> "| 1 | **Hadra Stonebread** | LN Illuskan human | Sets a cloth parcel on the table without explanation. Waits. When it isn't opened immediately, she opens it herself — four different pastries. \"Eat them and then we can talk about whatever you want to talk about.\" The pastries are extraordinary. Former Cassalanter household cook (12 years). Will not name her former employer voluntarily; asking directly gets: \"I'd rather not say.\" Recognizes Victoro or Ammalia Cassalanter on sight. Knows household faces, staff, and which cult members attended private suppers — all available if the party asks the right questions in Act III. | No current faction affiliation. | 8 gp | +2 Revenue. +1 Fame for first 3 tendays. As Line Cook alongside a Master Cook: +2 additional Revenue, kitchen Event penalty removed. |"
> — `campaign/guides/trollskull-manor/03-staff-and-hiring.md:64`

**Trollskull staff guide, cook table heading**
> "**Cook Candidates (8 gp/tenday standard)**" — `campaign/guides/trollskull-manor/03-staff-and-hiring.md:60`

### A3. The Cassalanter household (campaign; her one entry on the household roster)

**Willifort Crowelle page, household roster (her entry)**
> "- **Hadra Stonebread:** A former household cook of twelve years who knows him on sight and avoids his notice. Willifort noticed the day she left."
> — `campaign/setting/notable-figures/cassalanters/03-willifort-crowelle.md:44`

**Willifort Crowelle page, the Cassalanter Notable Figures cross-reference**
> "- **Hadra Stonebread** (Notable Figures): the former employee who knows him on sight"
> — `campaign/setting/notable-figures/cassalanters/03-willifort-crowelle.md:117`

**Willifort Crowelle page, what Willifort is**
> "- *Doppelganger butler, neutral, he/him*. Stat block: **Doppelganger**." — `campaign/setting/notable-figures/cassalanters/03-willifort-crowelle.md:7`
> "**Willifort Crowelle** (Neutral, doppelganger, he/him)" — `campaign/setting/notable-figures/cassalanters/03-willifort-crowelle.md:12`

**Sea Ward gazetteer, the Cassalanters' ward**
> "> - The Sea Ward is Waterdeep's wealthiest ward, the home of the noble villas, the Field of Triumph arena and six of the city's major temples. It is also the Cassalanters' home ward."
> — `campaign/gazetteer/waterdeep/sea-ward.md:7`

### A4. The page's own sentences (day-one character, campaign)

**Page, Persona (campaign)**
> "**Persona.** To the world, Hadra Stonebread is a retired cook in her fifties looking for domestic work — soft-spoken, thorough, the kind of woman who asks about the pantry before she asks about the wage. To those who press her about the Cassalanters, she is twelve years of floor plans, staff schedules, and private-supper guest lists: the most complete intelligence asset available to anyone planning to enter that villa. Deep down, she knows Willifort Crowelle noticed the day she left, and she does not know how long the Cassalanters will allow a witness to walk free."
> — `campaign/setting/notable-figures/independents-allies/15-hadra-stonebread.md:21`

**Page, Overview (campaign)**
> "Hadra Stonebread is a retired cook in her fifties who worked twelve years for the Cassalanters and left knowing things she would rather not carry alone."
> — `15-hadra-stonebread.md:29`

**Page, Emotions (campaign)**
> "**Emotions.** Hadra most often feels guilt-tinged relief at having left; persistent low-grade fear she cannot shake; unexpected resolve when asked directly; nervous watchfulness; and a quiet pride in twelve years of good work for people who did not deserve it."
> — `15-hadra-stonebread.md:13`

**Page, Motivations (campaign)**
> "**Motivations.** Hadra wants to stay out of Willifort Crowelle's reach, tell someone with actual authority what she witnessed in that house, and find work somewhere clean."
> — `15-hadra-stonebread.md:15`

### A5. Voice (the profile, campaign)

**Voice profile, tagline and the cook's manner**
> "*A soft-spoken retired cook, frightened and thorough, who finds courage when asked straight.*" — `.claude/skills/character-voices/voices/independents-allies.md:283`
> "- **Sentence shape:** Practical, homely sentences about work. When describing the Cassalanters, long, precise, memorised lists of rooms and schedules delivered in a rush, as if she's afraid to stop." — `independents-allies.md:286`

**Voice profile, Personality in speech**
> "- **Personality in speech:** Fear and resolve. She hedges and apologises until asked directly, then speaks with a cook's precision. Pride in twelve years of good work shows in details. She describes only what she saw, and never guesses at meaning." — `independents-allies.md:289`

**Voice profile, Never**
> "- **Never:** She never speculates about what the family is, never exaggerates, and never mentions infernalism, because she doesn't know." — `independents-allies.md:292`

---

## B. Alignment, species, pronouns, stat block

**Alignment**
- Page: "*Illuskan human retired cook, lawful neutral, she/her*." (`15-hadra-stonebread.md:5`)
- Trollskull staff guide: "LN Illuskan human" (`campaign/guides/trollskull-manor/03-staff-and-hiring.md:64`)
- Appendix D: "*LG female dwarf, Commoner.*" (`sources/Appendix_D_-_Running_the_Tavern.md:313`)
- Adventure: no Hadra. Wiki: none (NOT FOUND).
- Verdict: two campaign-side sources agree on lawful neutral (the page and the staff guide). Appendix D says lawful good. A call is needed (D1).

**Species and ethnicity**
- Page: "Illuskan human" (`15-hadra-stonebread.md:5`)
- Staff guide: "Illuskan human" (`03-staff-and-hiring.md:64`)
- Appendix D: "female dwarf" (`Appendix_D_-_Running_the_Tavern.md:313`) and "She is a stout shield dwarf" (`:316`).
- Verdict: a conflict (D1). The page and the staff guide agree; Appendix D does not.

**Pronouns**
- Page: "she/her" (`15-hadra-stonebread.md:5`)
- Appendix D: "female" (`Appendix_D_-_Running_the_Tavern.md:313`); "She" throughout `:316` and `:319`
- Staff guide: "she opens it herself" (`03-staff-and-hiring.md:64`)
- Verdict: she/her is consistent in every source.

**Stat block**
- Page: "Stat block: **Commoner**." (`15-hadra-stonebread.md:5`)
- Appendix D: "*LG female dwarf, Commoner.*" (`Appendix_D_-_Running_the_Tavern.md:313`)
- Verdict: Commoner is sourced (Appendix D) and matches the page.

**Age**
- Page: "a retired cook in her fifties" (`15-hadra-stonebread.md:21` and `:29`)
- Appendix D: "in her middle years" (`Appendix_D_-_Running_the_Tavern.md:316`)
- Verdict: "in her fifties" has no source. "Middle years" is the only Appendix wording. `[research]` on the page.

**Affiliation**
- Page: "Independent (ally)" (`15-hadra-stonebread.md:6`)
- Appendix D: "**Faction Note:** No affiliation." (`Appendix_D_-_Running_the_Tavern.md:323`)
- Staff guide: "No current faction affiliation." (`03-staff-and-hiring.md:64`)
- Verdict: "ally" has no source. The group folder is independents-allies, so the "Independent" part is supported.

**Voice**
- Profile at `independents-allies.md:282` to `:296` (section D). The page has no Voice block yet.

---

## C. Sentences on the current page and voice profile that narrate a quest event or depend on one

Current page: `campaign/setting/notable-figures/independents-allies/15-hadra-stonebread.md`.

| # | Line | Sentence (exact) | Status | Where the fact already lives |
|---|---|---|---|---|
| 1 | L7 | "> - **Featured in:** Background figure; no scripted appearance." | She is a hire candidate in the staff tables (not a scripted scene). Keep, but see row 2 | `campaign/guides/trollskull-manor/03-staff-and-hiring.md:64`; `Appendix_D_-_Running_the_Tavern.md:312` |
| 2 | L25 | "a Trollskull Manor staff candidate whose interview reveals the cost of working for wealthy people with secrets" | Quest-time. The interview and the hire belong to the tavern (ruling 1). Restate as a day-one fact: she is looking for kitchen work | `campaign/guides/trollskull-manor/03-staff-and-hiring.md:64`; `Appendix_D_-_Running_the_Tavern.md:312` to `:329` |
| 3 | L25 | "a woman who knows Willifort Crowelle on sight and avoids his sight in return" | Day-one in form. Conflicts with the staff guide and Appendix D on whom she knows (D5) | `campaign/setting/notable-figures/cassalanters/03-willifort-crowelle.md:44`; `03-staff-and-hiring.md:64`; `Appendix_D_-_Running_the_Tavern.md:321` |
| 4 | L21 | "Deep down, she knows Willifort Crowelle noticed the day she left" | Day-one in form. The "left" wording conflicts with Appendix D's "discharged" (D4) | `03-willifort-crowelle.md:44`; `Appendix_D_-_Running_the_Tavern.md:319` |
| 5 | L23 | "**Morale.** Hadra will not fight. If threatened, she offers everything she knows about the Cassalanters immediately, without negotiation." | Day-one character. Keep. Not a quest event | n/a |
| 6 | Voice L296 | "*Under pressure:* \"He'll know I talked. Master Crowelle always knows. Oh gods.\"" (`independents-allies.md:296`) | Quest-time clause. "I talked" presumes she has already told the party something (ruling 16). Restate as a day-one line, e.g. a plea not to be seen with the party | `independents-allies.md:296` |
| 7 | Voice L295 | "*Business:* \"The private suppers were Thursdays. Service stair from the scullery, left at the linen room, two doors.\"" (`independents-allies.md:295`) | Day-one knowledge of the household. Her knowledge of the private suppers conflicts with the secrecy rule (D6). Not a quest event as written | `Appendix_D_-_Running_the_Tavern.md:323` |
| 8 | Voice L294 | "*Greeting:* \"Good day. I'm looking for kitchen work. What's the pantry like?\"" (`independents-allies.md:294`) | Day-one (she is looking for work). Keep | n/a |

### C2. Where the quest-time Hadra events already live (routed; not for the day-one page)

- **Trollskull Manor, cook post (the hire)**: "| Hadra Stonebread joins as cook (opening) | +1 for first 3 tendays as word of the food spreads |" — `sources/Appendix_D_-_Running_the_Tavern.md:955`
- **Trollskull Manor, Fame table**: "| Hadra Stonebread joins as cook | +1 for first 3 tendays |" — `campaign/guides/trollskull-manor/04-fame.md:62`
- **Trollskull Manor, Fame text**: "A well-staffed tavern (Lif + Maren + Mattrim + Pell + Hadra's first 3 tendays) accumulates 5–6 Fame/tenday from staff contributions alone." — `campaign/guides/trollskull-manor/04-fame.md:31`
- **Trollskull Manor, Appendix D Fame**: "At peak staff (Lif + Maren + Mattrim + Pell + Hadra in her first three tendays), the tavern gains roughly 5–6 Fame per tenday." — `sources/Appendix_D_-_Running_the_Tavern.md:935`
- **The staff guide's "Act III" clause**: "all available if the party asks the right questions in Act III" — `campaign/guides/trollskull-manor/03-staff-and-hiring.md:64`. This is quest-time (routed to the Cassalanter Villa journal, which is pending conversion).
- **Master Cook promotion**: "**Master Cook Promotion:** If a Master Cook is subsequently hired, Hadra does not leave." — `sources/Appendix_D_-_Running_the_Tavern.md:327` (a mechanic, quest-time)

---

## D. Conflicts

**D1. Species and alignment (page and staff guide vs Appendix D)**
- Page: "*Illuskan human retired cook, lawful neutral, she/her*." (`15-hadra-stonebread.md:5`)
- Staff guide: "| 1 | **Hadra Stonebread** | LN Illuskan human |" (`campaign/guides/trollskull-manor/03-staff-and-hiring.md:64`)
- Appendix D: "*LG female dwarf, Commoner. A genuinely talented cook with a complicated past.*" (`sources/Appendix_D_-_Running_the_Tavern.md:313`); "She is a stout shield dwarf in her middle years" (`:316`)
- Higher ranked: the campaign (rank 1) and its staff guide agree. Appendix D is rank 3 and is the only source for "dwarf" and "LG". The call is the orchestrator's.

**D2. Age**
- Page: "a retired cook in her fifties" (`15-hadra-stonebread.md:21`)
- Appendix D: "in her middle years" (`Appendix_D_-_Running_the_Tavern.md:316`)
- Higher ranked: the campaign. "Fifties" is not in any source. `[research]`.

**D3. Employment status**
- Page: "a retired cook in her fifties looking for domestic work" (`15-hadra-stonebread.md:21`)
- Appendix D: "has been between positions for two months" (`Appendix_D_-_Running_the_Tavern.md:319`)
- Higher ranked: the campaign says "retired"; Appendix D says "between positions". Both are campaign-remix readings. A call is needed.

**D4. How she left the household**
- Page: "guilt-tinged relief at having left" (`15-hadra-stonebread.md:13`); "Deep down, she knows Willifort Crowelle noticed the day she left" (`:21`)
- Willifort page: "Willifort noticed the day she left." (`03-willifort-crowelle.md:44`)
- Appendix D: "the family fell into debt and discharged their staff. She took the dismissal without complaint" (`Appendix_D_-_Running_the_Tavern.md:319`)
- Higher ranked: the campaign (rank 1) says she left. Appendix D says she was discharged. A call is needed.

**D5. Whom she knows (campaign vs campaign, and campaign vs Appendix D)**
- Page: "a woman who knows Willifort Crowelle on sight and avoids his sight in return" (`15-hadra-stonebread.md:25`)
- Willifort page: "who knows him on sight and avoids his notice." (`03-willifort-crowelle.md:44`)
- Staff guide: "Recognizes Victoro or Ammalia Cassalanter on sight." (`campaign/guides/trollskull-manor/03-staff-and-hiring.md:64`)
- Appendix D: "She will recognize Victoro or Ammalia Cassalanter on sight and will need a moment to collect herself." (`sources/Appendix_D_-_Running_the_Tavern.md:321`)
- Higher ranked: the campaign's two files conflict with each other. Willifort is a doppelganger (`03-willifort-crowelle.md:12`), so "on sight" depends on which face he wears. The orchestrator must choose Willifort or Victoro and Ammalia.

**D6. Her knowledge of the cult (secrecy)**
- Appendix D: "she has complicated feelings about having served people who turned out to be devil-worshippers" (`sources/Appendix_D_-_Running_the_Tavern.md:321`)
- Appendix D: "cult members who attended \"private suppers.\"" (`:323`)
- Staff guide: "Knows household faces, staff, and which cult members attended private suppers" (`campaign/guides/trollskull-manor/03-staff-and-hiring.md:64`)
- Campaign rule (brief ruling 7; `CLAUDE.md`, "Cassalanter secrecy"): "Nobody outside the household and the cult knows about the pact."
- Voice profile: "never mentions infernalism, because she doesn't know." (`independents-allies.md:292`)
- Higher ranked: the campaign rule and the voice profile (rank 1). Appendix D and the staff guide say she knows the cult members and the "devil-worshippers" idea. A call is needed; the orchestrator should decide which version the page keeps.

**D7. Affiliation**
- Page: "Independent (ally)" (`15-hadra-stonebread.md:6`)
- Appendix D: "**Faction Note:** No affiliation." (`Appendix_D_-_Running_the_Tavern.md:323`)
- Staff guide: "No current faction affiliation." (`03-staff-and-hiring.md:64`)
- Higher ranked: the campaign's staff guide and Appendix D both say no affiliation. "ally" is not sourced.

**D8. Fears of the household (page vs voice)**
- Page: "unease with how frightened she still is of Willifort Crowelle" (`15-hadra-stonebread.md:11`)
- Voice: "She calls Willifort Crowelle \"Master Crowelle\" still, out of fear." (`independents-allies.md:287`)
- No conflict. Recorded so the drafter uses one name.

---

## E. Stale lines in other files (not edited)

- `campaign/setting/notable-figures/cassalanters/03-willifort-crowelle.md:44` and `:117` (the cross-reference "the former employee who knows him on sight") agree with the page, but they conflict with `campaign/guides/trollskull-manor/03-staff-and-hiring.md:64` (D5). Neither file is stale; the two campaign sources disagree.
- `docs/plans/harpers-out-of-scope-notes.md:161` (docs, not campaign) quotes the staff guide's "which cult members attended private suppers" and the page's line 22 and 30. The page's Hadra line numbers in that note do not match the current file (the page has no line 30 for Hadra, its Overview is line 29). Stale in docs only.

---

## F. Gaps a Background needs

For each gap: what the sources say, and what the drafter must stay consistent with. Invented material carries `[design]` and is listed in the Draft Notes.

1. **Birth, age (a number), family, origin.** No source. Appendix D gives "middle years" (`sources/Appendix_D_-_Running_the_Tavern.md:316`). The page gives "fifties" (`15-hadra-stonebread.md:21`), unsourced.
2. **Where she was born and how she came to Waterdeep.** No source.
3. **Her twelve years.** Appendix D: "for twelve years" (`:319`). No start or end years. The campaign does not give dates.
4. **How she got the household post.** No source.
5. **The household's name.** Appendix D says "a prominent noble household in the Sea Ward" and names the Cassalanters only in the Hidden Quality note (`:319`, `:321`). The staff guide and the page name them (`03-staff-and-hiring.md:64`; `15-hadra-stonebread.md:25`). The Sea Ward is the Cassalanters' ward (`campaign/gazetteer/waterdeep/sea-ward.md:7`).
6. **Why the household let her go, or why she left.** Appendix D says debt and dismissal (`:319`). The page says she left (`:13`, `:21`). See D4.
7. **Her faith.** None. Do not give her a deity.
8. **Family and friends.** None sourced.
9. **Her life now.** Appendix D: "between positions for two months" (`:319`). The page: "looking for domestic work" (`:21`). Nothing on where she lodges.
10. **Her cooking background.** Appendix D describes the pastries and "a genuinely talented cook" (`:313`, `:316`). No training or teacher.
11. **Personal goals.** None sourced beyond the Motivations (`:15`), which are job-facing. The page has no Personal goals paragraph.

---

## G. Inner-life hints in the sources (exact quotes)

These are the sourced hints a Background or Personal goals may use. They must not be contradicted.

- **Takes pride in her food.** "I made these this morning," she says. "Before I came. Eat them and then we can talk about whatever you want to talk about." — `sources/Appendix_D_-_Running_the_Tavern.md:316`
- **Waits with patience.** "She sits back and folds her arms and waits with the patience of someone who knows her work speaks for itself." — `Appendix_D_-_Running_the_Tavern.md:316`
- **Took the dismissal quietly.** "She took the dismissal without complaint" — `Appendix_D_-_Running_the_Tavern.md:319`
- **Keeps the household closed.** "She will not discuss the household by name." — `Appendix_D_-_Running_the_Tavern.md:319`
- **Will not name the employer.** "Will not name her former employer voluntarily; asking directly gets: \"I'd rather not say.\"" — `campaign/guides/trollskull-manor/03-staff-and-hiring.md:64`
- **Guilt, relief and resolve (page).** "guilt-tinged relief at having left" — `15-hadra-stonebread.md:13`; "unexpected resolve when asked directly" — `:13`
- **Pride in twelve years.** "Pride in twelve years of good work shows in details." — `independents-allies.md:289`; "a quiet pride in twelve years of good work for people who did not deserve it." — `15-hadra-stonebread.md:13`
- **Ashamed of a slip.** "Under real fear, a whispered \"Oh, shit\" she's immediately ashamed of." — `independents-allies.md:288`
- **Asks about the pantry before the wage.** "She asks about the pantry before the wage." — `independents-allies.md:290`
- **Checks the window at Crowelle's name.** "She checks the window when Crowelle is mentioned." — `independents-allies.md:290`
- **Fear and resolve.** "Fear and resolve." — `independents-allies.md:289`
- **Says it plainly when asked.** "Ask me plain and I'll tell you plain." — `independents-allies.md:291`

---

## Not found

- **Hadra in `sources/adventure-wdh.json`.** Searched "Hadra" and "Stonebread". No match.
- **Hadra in the wiki.** `/tmp/claude-0/s/646798645033/scratchpad/wiki/15-hadra-stonebread.txt`: "NOT FOUND: no wiki page under Hadra Stonebread". No wiki line.
- **Hadra in `sources/Act_III_Arc_D.md`, `Act_III_Arc_E.md`, `Appendix_B`, `Appendix_C`.** Searched "Hadra" and "Stonebread" across `sources/` (excluding `research/`). Only Appendix D lines 312 to 329, 935 and 955 match.
- **Hadra in `campaign/structure/arc-g-cassalanter-villa.md`, the Cassalanter Villa location journal, or the Cassalanter Villa's staff roster.** Searched "hadra|stonebread" over the repo, excluding `docs/`. No match there.
- **Hadra's birth, age (a number), family, faith, teacher, dates.** Searched all sources above. Not found.
- **A Hadra entry in the adventure's Cassalanter villa staff.** The adventure has no Hadra (above).
- **Her household name in Appendix D.** Not named in the candidate block; the Cassalanters appear only in the Hidden Quality line (`:321`).

## Not readable

- `sources/Other remix files/Cassalanters, their tragic backtstory, and Endgame setup.docx` (`sources/SOURCE_GUIDE.md:687`). Covers the Cassalanter household backstory. It may name Hadra or the household staff. Not opened (`.docx` cannot be read with these tools).
- `sources/Other remix files/The Waterdavian’s Guide to Waterdeep NPCs (my notes of a bunch of NPCs all in one place, before I made the more cleaned up NPC Guides).docx` (`SOURCE_GUIDE.md:695`). A secondary NPC reference that may cover Hadra. Not opened.
- `sources/27. Addendum A Night in Trollskull Manor.pdf` and the Alexandrian Trollskull PDF: not checked for Hadra. Appendix D is the markdown transcription. Grep cannot search PDF text here.
