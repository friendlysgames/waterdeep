# Pass 6 research notes: Durnan

Page: `campaign/setting/notable-figures/independents-allies/03-durnan.md`
Brief: `docs/plans/setting-compendium-pass6-brief.md` (rulings 1 to 19; user rulings Session 53)
Ruling used: Ches 1, 1492 DR is day one. Quest-time facts are in section C with their routed file.
Size call: not made here. Durnan is a named Lord in the campaign's secret tier and the Yawning Portal's owner. Major or minor is the orchestrator's call.
Organization page: none. Durnan is independent (page line 6: "**Affiliation:** Independent (ally); Masked Lord of Waterdeep (secret)"). No `campaign/setting/organizations/` page names him as a member.
Factions Guide: none.
Voice profile: `.claude/skills/character-voices/voices/independents-allies.md` lines 66 to 80 ("### Durnan").
Model notes used for format: `docs/plans/setting-compendium-research-notes/pass6/trollskull-community/01-talisolvanar-fellbranch.md` and `docs/plans/setting-compendium-research-notes/pass6/harpers/01-mirt.md`

## Method and caveats

- Campaign files: Grep and Read over `/home/user/waterdeep` for `Durnan`, with narrower searches for `Masked Lord`, `Red Sash`, `Mhaere|Tamsil|Dryndilstann`, `family|wife|daughter`, `Veteran`, `Well`, `1302`, `free will`. Quotes are copied from tool output. Line numbers are file lines.
- Published adventure: `sources/adventure-wdh.json`, quoted as the JSON string. JSON escapes are shown as plain quotes. `{@creature ...}` tags are left as written. Searched for `Mhaere|Tamsil|Dryndilstann` and `flagon of ale` in this file: no match.
- Dungeon of the Mad Mage: `sources/adventure-wdmm.json`, cited as Undermountain rank 2 material.
- Alexandrian: `sources/Appendix_D_-_Running_the_Tavern.md` (no Durnan profile; lines 121, 123, 125 and 1657 name him). `sources/Appendix_C_-_Player_Faction_Missions.md` (lines 1811, 1929). `sources/Act_III_Arc_D.md` (no Durnan line; the two hits are about Mirt). `sources/27. Addendum A Night in Trollskull Manor.pdf` pages 8 to 10 (printed p.185 to 187) were read as images: Durnan is not named there. The PDF quotes are transcriptions and no `pdftotext` check was possible (no shell).
- Wiki: the scratchpad extract `/tmp/claude-0/s/646798645033/scratchpad/wiki/03-durnan.txt`, cited as "wiki extract line N". The wiki's body lines carry the editions in their refs (`TRUCG-8` is the 2e Campaign Guide to Undermountain, `CoSW3e-p54` the 3e City of Splendors, `WatN-16` Waterdeep and the North). Some refs are web (a Candlekeep forum post). Its "Red Sashes" page is in no bundle (`campaign/setting/governance-and-guilds/open-lord-and-masked-lords.md:104`).
- Voice: `.claude/skills/character-voices/voices/independents-allies.md`, cited by line.
- Pronoun table: `docs/plans/npc-pronouns-table-group-a.md:20` (he/him).
- `voicecheck.py` was not run. Nothing was edited except this notes file. Nothing was committed.

## Findings that change how the page is written

1. **The Masked Lord office is campaign-only, by ruling.** No published line calls Durnan a Lord. The published Manshoon list of five Lords omits him (`sources/adventure-wdh.json:30308` to `:30312`). The pass 3 brief ruled: "Campaign-only facts stay, tagged: Durnan as a secret Masked Lord and founder of the Red Sashes" (`docs/plans/setting-compendium-pass3-brief.md:39`). The wiki calls him a Lord (wiki extract lines 68 and 102). The page must keep the campaign-only tag.
2. **The Mirt history is in the published adventure.** The Mirt-and-Durnan Well passage is in the Castle Ward chapter (`sources/adventure-wdh.json:31014`), not in either named entry. It says "Both used magic to extend their lives", which is the only published statement of the life-extension. The Mirt page (`harpers/01-mirt.md:18`) agrees with it, and cites it as "(*Dragon Heist*, 5e)" without a line.
3. **Family is thin.** The published text says only: "If Durnan has any living family members, he doesn't speak of them." (`sources/adventure-wdh.json:32069`). The wife Mhaere Dryndilstann and the daughter Tamsil Dryndilstann appear only in the wiki (wiki extract lines 36, 38 and 91). No source says his family is dead.
4. **The stat-block label has no source.** The page says "Veteran (with modifications)" (page line 5). The adventure gives no stat block for him (`sources/adventure-wdh.json:32064` to `:32072`). The wiki gives "challenge5e = 9" (wiki extract line 64). `docs/plans/harpers-out-of-scope-notes.md:766` records the "Veteran" label as "not the 2024 name". See D2.
5. **The Lords' Alliance quest names Durnan as "the Veterans' captain".** This is a campaign claim that the page does not carry (`campaign/quests/faction-events/lords-alliance/r25-warduke/ev-01-warduke.md:430`). See D6.
6. **The Resonance quotes a quest-time line.** "You fought well" is the Finding Floon troll-fight line (`campaign/quests/act-i/finding-floon/ev-01-yawning-portal.md:78`). See C.

---

## A. Background facts by theme

### A1. Origin, birth and early life

**Wiki, Relationships to the North (the birth)**
> "Durnan was born in the remote [[North]]<ref name="WatN-16" /> in 1283 DR.<ref name="Candlekeep-Durnan" /> He started adventuring with Mirt when the two were ten."
> — wiki extract line 98 (ref tags except the names are kept as the wiki prints them; the citation is a Candlekeep forum post, web, not a book)

**Wiki, infobox (birth, former home, race, ethnicity)**
> "| dob            = 1283" — wiki extract line 27
> "| formerhomes    = [[The North]]" — wiki extract line 17
> "| ethnicity      = [[Illuskan]]" — wiki extract line 20

**Adventure, Durnan entry (age in appearance only)**
> "{@creature Durnan|wdh} is the owner and proprietor of the Yawning Portal. Although he looks like a middle-aged man whose best days are behind him, {@creature Durnan|WDH} has a sharp mind and can still swing a sword when he must. He doesn't like talking about his past, and he won't reveal anything about his time as an adventurer."
> — `sources/adventure-wdh.json:32068`

**Age, arithmetic (not a source's own number)**
- 1492 DR minus the wiki's 1283 DR birth year is 209. The consistency note also gives "age 209" (`docs/plans/setting-compendium-research-notes/consistency-notable-figures.md:27`). Tag any age sentence `[research]`.

### A2. The Well and Mirt

**Adventure, Castle Ward chapter (the primary published passage)**
> "{@creature Mirt|WDH} has quite a history with {@creature Durnan|WDH}, the proprietor of the Yawning Portal. Together they descended into "the Well, "as the entrance to Undermountain was known in olden days. Waterdeep used to throw criminals in the Well, leaving them to die horribly in Undermountain's dungeons. {@creature Durnan|WDH} and {@creature Mirt|WDH} entered the dungeons of their own free will-and not only that, but returned laden with treasures. Both used magic to extend their lives, but they eventually parted ways. {@creature Mirt|WDH} kept on with a life of adventure, while {@creature Durnan|WDH} built the tavern called the Yawning Portal over the Well and now, almost two centuries later, charges coin to descend into it. Not a bad way to part fools from their money!"
> — `sources/adventure-wdh.json:31014`

**Dungeon of the Mad Mage, Undermountain history (Durnan alone; Mirt not named)**
> "So it was for many years, until an intrepid adventurer named Durnan delved into the labyrinth beneath the tower and returned alive, laden with riches and countless harrowing tales. Durnan used his new fortune to demolish the remnants of Halaster's tower and built an inn over the well he had used to descend into Undermountain, and call it the Yawning Portal."
> — `sources/adventure-wdmm.json:295` (the sentence is in the Undermountain history section; Mirt is not named there)

**Wiki, Mirt and Durnan's 1302 DR descent (the year; wiki-only)**
> "In the 1302, Durnan and Mirt the Merciless went into Undermountain and managed to come back not only alive but also rich. This was one of the first instances of somebody surviving a foray into Halaster's property. He used the looted wealth to tear down the remnants of Halaster's Hold to build the Yawning Portal inn."
> — wiki extract line 100 (ref tags omitted; the citation is `TGHotR-132`, *The Grand History of the Realms*, edition not tagged)

**Wiki, the retirement and a girlfriend (wiki-only)**
> "Durnan retired as an adventurer. The reason for this was that he made a promise to his girlfriend at that time to come back to her when he managed to become rich."
> — wiki extract line 100 (ref tags omitted; the citation is a Candlekeep forum post, web)

**Campaign, Castle Ward (the Well, in the campaign's words)**
> "- He went down the Well with Mirt in the old days and built the tavern over it. He will not discuss what he saw there."
> — `campaign/gazetteer/waterdeep/castle-ward.md:100`

**Campaign, Undermountain and Skullport (the Well, without Mirt)**
> "- **The city above:** Waterdeep grew up around the ruins of his tower. Early settlers sent criminals into Undermountain as punishment, until an adventurer named Durnan climbed out alive with riches and tales, tore down what was left of the tower and built the Yawning Portal over the well."
> — `campaign/setting/geography/undermountain-and-skullport.md:25`

**Mirt page, the same history (agreement check; see D5)**
> "Mirt and **Durnan** went down the Well, the old entrance to Undermountain, of their own free will, and they came back laden with treasure (*Dragon Heist*, 5e). Both used magic to extend their lives, and they parted ways afterward, with Mirt keeping on as an adventurer while Durnan built the Yawning Portal over the Well (*Dragon Heist*, 5e)."
> — `campaign/setting/notable-figures/harpers/01-mirt.md:18`

### A3. The Yawning Portal and the bar

**Adventure, the bar and the well**
> "The proprietor of the Yawning Portal is a retired adventurer and a man of few words. {@creature Durnan|WDH} (see {@adventure appendix B|WDH|12}) bluntly warns adventurers of lower than 5th level that entering Undermountain \"isn't a good idea.\" He keeps a magic greatsword hidden behind the bar just in case something monstrous crawls up out of the entry well."
> — `sources/adventure-wdh.json:1506`

**Adventure, the greatsword and the crossbow**
> "He keeps Grimvault, his magic greatsword, within reach under the bar, and can chop tables in half with it if he so desires. He also can pull out a double crossbow (a heavy crossbow with reduced range that fires two bolts at the same target). Still, if he gets involved in a brawl, he prefers fighting with fists or a well-flung tankard."
> — `sources/adventure-wdh.json:32070`

**Adventure, the winch and the price (Yawning Portal section)**
> "Next to this gaping orifice hangs a winch with a simple rope-and-pulley mechanism that Durnan, the proprietor, uses to lower adventurers down the shaft and (sometimes) pull them up again."
> — `sources/adventure-wdh.json:313` (the same sentence is in the Dungeon of the Mad Mage; see `sources/adventure-wdmm.json:313`)

### A4. The Masked Lord office and the Red Sashes (campaign-only)

The office and the Red Sashes are campaign facts (ruling 8). Every campaign line on them is in section D1. The wiki's own lines are:

**Wiki, the Masked Lord title**
> "was the gruff, burly yet close-mouthed [[Lords of Waterdeep|Masked Lord]] of [[Waterdeep]]<ref>{{Cite book/City of Splendors: Waterdeep|54}}</ref> who ran the [[Yawning Portal Inn]] and considered himself the self-appointed gatekeeper to [[Undermountain]].<ref name="WW-p130" />"
> — wiki extract line 68 (ref tags partly omitted)

**Wiki, the Red Sashes (secret leader)**
> "He had a secret association with the [[Red Sashes]],<ref name="WatN-16" /> a group that committed vigilantism. More precisely, he was their secret leader and continued to be such even while being one of the [[Lords of Waterdeep]].<ref name="TRUCG-8" />"
> — wiki extract line 89 (ref tags partly omitted)

**Wiki, the election to the Lords (after the Yawning Portal)**
> "He was later elevated to a place among the [[Lords of Waterdeep|Masked Lords]] of Waterdeep. This position of authority did not prevent him from taking matters of law into his own hand, and he led a group of vigilantes called the [[Red Sashes]].<ref name="CoSW3e-p54" />"
> — wiki extract line 102 (ref tags omitted)

**Wiki, the hired fighters (wiki-only; overlaps the campaign's Red Sashes)**
> "As an additional security, Durnan hired skilled fighters, who were at all times armed, to pretend to be customers. These people were no mere mercenaries but were incredibly loyal to Durnan. So loyal in fact that magically compelling them to disobey or harm Durnan, his family, or the family's property was not just impossible but actually something that broke the spell."
> — wiki extract line 95 (ref tags omitted; the citation is `TRUCG-8`, 2e)

### A5. Family

**Adventure (the only published line on family)**
> "If {@creature Durnan|WDH} has any living family members, he doesn't speak of them. He rarely says two words when one will do. He has a dark sense of humor and spares no pity on those who take the risk of entering Undermountain."
> — `sources/adventure-wdh.json:32069`

**Wiki, spouse and daughter (wiki-only; the names are not in any campaign file)**
> "He was married to [[Mhaere Dryndilstann]] and had a daughter with her called [[Tamsil Dryndilstann]] whom she taught the basics of battle to give her the necessary skills against problematic customers."
> — wiki extract line 91 (ref tags omitted; `TRUCG-8`, 2e)
> "| spouses        = [[Mhaere Dryndilstann]]" — wiki extract line 36
> "| children       = [[Tamsil Dryndilstann]]" — wiki extract line 38

**Dead family.** No source says that any family member of Durnan's is dead. The campaign's own line is "If he has living family, he does not speak of them." (page line 25).

### A6. Magic that extended his life

**Adventure, Castle Ward (the only published statement; magic not named)**
> "Both used magic to extend their lives, but they eventually parted ways." — `sources/adventure-wdh.json:31014` (full passage in A2)

**Wiki, the potions (wiki-only; Candlekeep forum)**
> "During his foray into [[Undermountain]], he came out of the dungeon with at least eight doses of ''[[potion of longevity]]''." — wiki extract line 86

**Adventure, Ahghairon (a different figure; not Durnan)**
> "He is said to have discovered a supply of potions of longevity, or learned the art of making such, for he lived on and on, still physically in his prime for decade after decade." — `sources/adventure-wdh.json:30475`

### A7. Personality and manner (published)

**Adventure, the mentor's manner**
> "He rarely says two words when one will do. He has a dark sense of humor and spares no pity on those who take the risk of entering Undermountain." — `sources/adventure-wdh.json:32069` (the first sentence is quoted in A5 with the family line)

**Adventure, what he does for patrons**
> "If he's feeling charitable, he might gently discourage likable "nobodies" from venturing into Undermountain, if he thinks they wouldn't survive. He can also direct adventurers toward tavern regulars who might be able to help them or offer useful information."
> — `sources/adventure-wdh.json:32071`

---

## B. Alignment, species, pronouns, stat block

**Alignment**
- Page summary: "> - *Illuskan human innkeeper and retired adventurer, neutral, he/him*. Stat block: **Veteran (with modifications)**." — `campaign/setting/notable-figures/independents-allies/03-durnan.md:5`
- Adventure: "{@i N male Illuskan human innkeeper}" — `sources/adventure-wdh.json:1505`
- Wiki: "| alignment5e    = [[Neutral]]" — wiki extract line 63. The older editions say "| alignment2e    = [[Neutral good]]" (line 49) and "| alignment35    = [[Neutral good]]" (line 56). Not used.
- Campaign, castle ward: "**Durnan (Neutral, Illuskan Human, he/him)**" — `campaign/gazetteer/waterdeep/castle-ward.md:98`
- Agreement: the published 5e alignment and the campaign agree on neutral.

**Species and ethnicity**
- Adventure: "{@i N male Illuskan human innkeeper}" — `sources/adventure-wdh.json:1505`
- Wiki: "| race           = [[Human]]" (wiki extract line 19) and "| ethnicity      = [[Illuskan]]" (line 20).
- Campaign: "*Illuskan human innkeeper and retired adventurer*" (page line 5).
- Ruling 5 (a Faerûn ethnicity, not a city) is met by "Illuskan".

**Pronouns**
- Page: "*Illuskan human innkeeper and retired adventurer, neutral, he/him*." — page line 5
- Adventure: "{@i N male Illuskan human innkeeper}" — `sources/adventure-wdh.json:1505`. The entry uses "he" throughout (`:32068` to `:32071`).
- Wiki: "| sex            = Male" — wiki extract line 18.
- Pronoun table: "| Durnan | independents-allies/03-durnan.md:5 | he/him | `castle-ward.md:98` ..." — `docs/plans/npc-pronouns-table-group-a.md:20`
- Agreement: he/him in every source.

**Stat block**
- Page summary: "Stat block: **Veteran (with modifications)**." — page line 5
- Adventure: no stat block for Durnan at `sources/adventure-wdh.json:32064` to `:32072`. The adventure gives no CR, AC, HP or attack.
- Wiki: "| challenge5e    = 9" (wiki extract line 64); "| refs5e         = <ref name="WDH5e-p203">{{Cite book/Waterdeep: Dragon Heist|203}}</ref>" (line 66); "| class5e        = " (line 65, blank).
- Campaign: `docs/plans/harpers-out-of-scope-notes.md:766`: "- Durnan's Notable Figures page uses a "Veteran" block, which is not the 2024 name."
- The label has no source line behind it (see D2).

---

## C. Quest-time sentences on the current page and voice profile

Current page: `campaign/setting/notable-figures/independents-allies/03-durnan.md`. The page has no Background section yet. Its sections are Gamemaster's Summary, Roleplaying Information, Character Information and Overview.

| # | Line | Sentence (exact) | Status | Where the fact already lives |
|---|---|---|---|---|
| 1 | L7 | "> - **Featured in:** **Finding Floon**, **Trollskull Alley**, **Force Grey Mission 3 — The Trouble with Meloon**" | Quest list. Route | Finding Floon ev-01: `campaign/quests/act-i/finding-floon/ev-01-yawning-portal.md:22`; Trollskull Alley: `campaign/quests/act-i/trollskull-alley/ev-06-the-grand-opening.md:128`; Force Grey: `campaign/quests/faction-events/force-grey/m03-the-trouble-with-meloon/overview.md:51` |
| 2 | L11 | "**Resonance.** Durnan should inspire respect with his still authority, discomfort with his flat refusal to discuss his past, and reassurance when he tells the party "You fought well" in two words that clearly cost him nothing to say and everything to earn." | "tells the party" is a quest-time event: the Finding Floon troll fight. Restate as the phrase he uses, not an event with the party (ruling 1). Ask the drafter to keep the phrase itself | `campaign/quests/act-i/finding-floon/ev-01-yawning-portal.md:78` ("Durnan drives the troll back into the well. "You fought well," said to any character who killed a stirge.") |
| 3 | L23 | "**Morale.** In a fight, Durnan would vault the bar, greatsword in hand, and end it. He prefers fists or a flung tankard for brawls, saves steel for threats that deserve it, and ejects troublemakers with a single word: "Out."" | Day-one. Keep | Adventure `:32070` and `:1506` |
| 4 | L25 | "**Relationships.** Durnan is the owner of the Yawning Portal, a reluctant acquaintance of Volo (whom he tolerates), a silent ally of Mirt, and a man who rarely says two words when one will do." | Day-one in form. "a silent ally of Mirt" has no source (see F6). Keep and tag `[research]` if kept | Volo's page: `campaign/setting/notable-figures/independents-allies/01-volothamp-volo-geddarm.md:25` |
| 5 | L25 | "What the party will eventually notice: when Waterdeep is genuinely threatened, the old innkeeper tends to know about it before the Watch does." | "the party will eventually notice" is a future quest beat. Restate as "What a party may notice" (ruling 1) | `campaign/gazetteer/waterdeep/castle-ward.md:105` ("The party only notices that he often knows of a threat to the city before the Watch does.") |
| 6 | L29 | "Durnan is the taciturn owner and bartender of the Yawning Portal, a former adventurer who keeps a greatsword behind the bar and a short list of what he tolerates in his taproom." | Day-one. Keep | Adventure `:1506` |

**Voice profile, quest-time clauses (`.claude/skills/character-voices/voices/independents-allies.md`, lines 66 to 80)**

- Line 73, Personality in speech: "Approval is a two-word gift ("You fought well.")." — the phrase is the same as the page's Resonance line. It is a standing phrase in the profile (line 75, Signature phrases) and the source event is `ev-01-yawning-portal.md:78`. The drafter decides whether a signature phrase needs the event restated.
- Lines 70, 75 and 79 (Sentence shape, Signature phrases, Sample lines): day-one. No change proposed.
- Line 76 "Never: He never talks about Undermountain's depths, never mentions the Masked Lords, and never raises his voice." — day-one (the secret office is campaign-only; see D1).

### C2. Where Durnan's quest-time facts already live (routed; do not restate on the day-one page)

**Finding Floon, ev-01 (the troll fight and the bar)**
> "**Durnan** — behind the bar. One question answered per exchange, never initiates conversation. A DC 15 Wisdom (Insight) check reveals he is tracking every table simultaneously while appearing to focus on his work. He does not explain himself." — `campaign/quests/act-i/finding-floon/ev-01-yawning-portal.md:22`
> "Durnan vaults the bar the moment the troll's head clears the rim. Greatsword in hand: "You focus on the stirges. The troll is mine." He does not look at the party when he says it." — `campaign/quests/act-i/finding-floon/ev-01-yawning-portal.md:70`
> "Durnan drives the troll back into the well. "You fought well," said to any character who killed a stirge. He returns to the bar. Yagra nods once. Mark **Durnan Acknowledged**." — `campaign/quests/act-i/finding-floon/ev-01-yawning-portal.md:78`
> "- **Durnan Acknowledged** — mark when the party showed meaningful competence in the troll fight; read by the **Doom Raiders** First Meeting, and shows in **Trollskull Alley**, where Durnan is slightly more communicative and the Watch guards who know him give the party slightly more benefit of the doubt." — `campaign/quests/act-i/finding-floon/ev-01-yawning-portal.md:111`

**Finding Floon, overview (the role)**
> "- **Durnan** (Masked Lords / independent) — innkeeper of the Yawning Portal; handles the troll; registers the party's competence" — `campaign/quests/act-i/finding-floon/overview.md:25`

**Finding Floon, design notes ("Durnan's Secret")**
> "***Durnan's Secret.*** Durnan's Masked Lord status and Red Sashes leadership (see the **Durnan** page in Notable Figures) don't surface in Finding Floon and don't appear in any player-facing text. His ev-01 portrayal (minimal words, the troll handled in seconds, "You fought well" as the full debrief) reads as "formidable retired adventurer" to players and as "Masked Lord making deliberate choices about how much power to display" to the GM. The gap between those two readings is Durnan's dramatic potential. If they gain enough standing to learn his secrets in Trollskull Alley or beyond, ev-01 retroactively becomes a performance — a man who could have stopped that brawl before the first punch deciding it was more useful to let it play out."
> — `campaign/quests/act-i/finding-floon/design-notes.md:23`

**Trollskull Alley, ev-06 (Durnan's Warning)**
> "**Durnan's Warning** — Durnan sends a one-line message through Threestrings, delivered at the end of the evening: "More activity than usual below. Nothing you need to worry about. Yet." The word "yet" is Threestrings's addition. When asked, he says he's pretty sure Durnan meant it. **Thread: Undermountain Is Active** (third path)."
> — `campaign/quests/act-i/trollskull-alley/ev-06-the-grand-opening.md:128`

**Trollskull Alley, overview**
> "- **Durnan** (Masked Lords / independent) — sends a one-line message through Threestrings at the Grand Opening" — `campaign/quests/act-i/trollskull-alley/overview.md:46`

**Doom Raiders, First Meeting (Davil's rooms; the Red Sashes sidebar)**
> "> - **Davil pays.** Davil is a permanent resident who rents this room and the suite above it, and Durnan charges every paying guest the standard prices, whatever the guest does for a living. Durnan has no quarrel with the Doom Raiders, so he has no reason to turn away their money." — `campaign/quests/faction-events/doom-raiders/00-first-meeting/ev-01-first-meeting.md:170`
> "> Durnan is also the secret founder of the Red Sashes, and several regulars are sworn to his service. Nothing in this Event reveals that, and Durnan confirms it to no one." — `campaign/quests/faction-events/doom-raiders/00-first-meeting/ev-01-first-meeting.md:178`

**Lords' Alliance, Warduke (the Veterans' captain)**
> "The member can tell companions everything Jalester and Laeral said. The Veterans, the sheets, the Masked Lord requests and the audiences stay individual benefits. Durnan, the Veterans' captain and the Palace clerks will not act on a request that a companion makes in the member's name." — `campaign/quests/faction-events/lords-alliance/r25-warduke/ev-01-warduke.md:430`

**Lords' Alliance, Stingblade (the bar note)**
> "- **Contact:** the member asks Jalester at the table in the evening, or leaves a written request with Durnan at the Portal's bar, addressed to "Silvermane's friends". The request names one person from the list and gives a reason." — `campaign/quests/faction-events/lords-alliance/r10-stingblade/ev-01-stingblade.md:109`

**Bregan D'aerthe, Commander (the reachable Lords)**
> "The four reachable Lords are Mirt, Durnan, Ulkoria Stonemarrow and Jelenn Urmbrusk, each confirmed as a Masked Lord on their Notable Figures pages (Ulkoria's is "never confirmed in her presence", and Durnan's is "secret"). Zardoz never confirms any of them aloud." — `campaign/quests/faction-events/bregan-daerthe/r25-commander/design-notes.md:37`
> "> - **A Lord the company can reach (Mirt, Durnan, Ulkoria Stonemarrow or Jelenn Urmbrusk):** record that Lord's name against the member as the **Seat**. Zardoz toasts the choice." — `campaign/quests/faction-events/bregan-daerthe/r25-commander/ev-01-commander.md:326`

**Force Grey, The Trouble with Meloon (the back room)**
> "The party's way means getting Meloon alone in his room at dawn, in Durnan's back room or in Trollskull Manor, then holding him and forcing the devourer out with a ward, with Azuredge as an anchor, or with both." — `campaign/quests/faction-events/force-grey/m03-the-trouble-with-meloon/overview.md:51`

**Appendix C, the Meloon scenes (quest-time mission text)**
> "Durnan has mentioned once that Meloon used to make everyone at his table laugh within five minutes of sitting down." — `sources/Appendix_C_-_Player_Faction_Missions.md:1811`
> "Meloon Wardragon, now restored, buys the party a round at the Yawning Portal and tells them three stories about previous Force Grey operations that are so harrowing they have become funny with distance. Durnan, behind the bar, says nothing. But he charges the party nothing for the evening." — `sources/Appendix_C_-_Player_Faction_Missions.md:1929`

**Guide, Lords' Alliance Cloak rank (a standing Durnan service; a rule, not an event)**
> "| 1 | **Cloak** | Awarded at the First Meeting, with no token, because the Watch knows a member by Jalester's word. Once per tenday, a Watch officer overlooks one minor infraction by the member, ... Once per tenday, the member names one ward to Durnan and receives that ward's three daily patrol windows by note the next evening. |" — `campaign/guides/factions/03-lords-alliance.md:66` (the middle of the row is omitted, marked by "...")

---

## D. Conflicts

**D1. Masked Lord (campaign-only, by ruling)**

Every campaign line on the office:
- `campaign/setting/governance-and-guilds/open-lord-and-masked-lords.md:44`: "**Durnan** (Neutral, Illuskan Human, he/him) is the proprietor of the Yawning Portal, and in the campaign he is also a secret Masked Lord and the secret founder of the Red Sashes (campaign-only). Its fighters pose as regulars at the Portal and are magically sworn to his service. The published adventure names him only as the Portal's proprietor."
- `campaign/setting/governance-and-guilds/open-lord-and-masked-lords.md:60`: "> - **Campaign-only facts:** Durnan as a secret Masked Lord and the founder of the Red Sashes, Ulkoria as a Masked Lord and Laeral as a moon elf come from the campaign, and the published adventure names only Mirt among the Lords. Durnan does not surface in **Finding Floon** and appears in no player-facing text. Ulkoria's office is stated in **The Neighbors**, and the party does not learn it in that quest."
- `campaign/setting/governance-and-guilds/open-lord-and-masked-lords.md:67`: "> - **What a party can ask of a Lord:** At **Warduke** a member sends one written request per quest to a Masked Lord whom Jalester Silvermane will not name. The Lord is never named, and the Lord is neither Mirt nor Jelenn. At **Commander** a member of Bregan D'aerthe can ask for a private audience with a Masked Lord. The four Lords the company can reach are Mirt, Durnan, Ulkoria and Jelenn, and Zardoz never confirms any of them aloud."
- `campaign/setting/governance-and-guilds/open-lord-and-masked-lords.md:70`: "> - **Never reveal:** The name of any Masked Lord before a rank event or a quest scene gives it, and above all not Durnan. A player who asks who the Lords are gets the Overview, and the party's own evidence adds the rest."
- `campaign/setting/governance-and-guilds/open-lord-and-masked-lords.md:104`: "> - **Conflicts, Durnan:** `castle-ward.md` line 278 says Durnan as a Masked Lord "is not campaign-only" because the wiki calls him a Lord of Waterdeep. Ruling 8 says it is campaign-only, and this page follows the ruling. The Durnan wiki page is in no bundle, so the claim is unchecked." (see E1 for the line-number problem)
- `campaign/gazetteer/waterdeep/castle-ward.md:104`: "> - Durnan is a secret Masked Lord of Waterdeep and the secret founder of the Red Sashes (campaign-only). Its fighters pose as regulars at the Portal and are magically sworn to his service."
- `campaign/gazetteer/waterdeep/castle-ward.md:105`: "> - Neither fact can be found in normal play, and Durnan confirms neither under pressure. The party only notices that he often knows of a threat to the city before the Watch does."
- `campaign/gazetteer/waterdeep/castle-ward.md:268`: "- **Conflicts:** Rulings kept as the user decided. ... Durnan as a Masked Lord is campaign-only against Dragon Heist, which names only Mirt among the Castle Ward residents (ruling 8). The wiki (*Waterdeep and the North*, *City of Splendors*, 2e and 3e) does call him a Lord of Waterdeep and the secret leader of the Red Sashes. The page says Durnan is the Red Sashes' secret founder, where the wiki says secret leader." (the middle of the bullet is omitted, marked by "...")
- `campaign/quests/act-i/finding-floon/design-notes.md:23` (quoted in C2)
- `campaign/quests/act-i/finding-floon/overview.md:25` (quoted in C2): the role says "Masked Lords / independent".
- `campaign/quests/act-i/trollskull-alley/overview.md:46` (quoted in C2): "(Masked Lords / independent)".
- `campaign/quests/faction-events/doom-raiders/00-first-meeting/ev-01-first-meeting.md:178` (quoted in C2)
- `campaign/quests/faction-events/bregan-daerthe/r25-commander/design-notes.md:37` (quoted in C2)
- `campaign/setting/notable-figures/harpers/01-mirt.md:144` (the Mirt page's own conflict note, quoted in D5)
- `campaign/setting/notable-figures/independents-allies/03-durnan.md:6` (the page): "> - **Affiliation:** Independent (ally); Masked Lord of Waterdeep (secret)"
- `campaign/setting/notable-figures/independents-allies/03-durnan.md:21` (the page): "...he is a secret Masked Lord of Waterdeep..." — the Persona, as quoted from the page: "What he shows to nobody: he is a secret Masked Lord of Waterdeep, and the city's welfare is not a cause he supports — it is a charge he keeps."
- `campaign/setting/notable-figures/independents-allies/03-durnan.md:25` (the page): "He is one of the anonymous Masked Lords of Waterdeep — and the secret founder of the Red Sashes, a vigilante group whose fighters pose as regular Yawning Portal patrons and are magically sworn to his service. Neither of these facts is discoverable through normal play, and Durnan will not confirm them under any pressure."
- `docs/plans/setting-compendium-pass3-brief.md:39` (ruling 8): "8. **Campaign-only facts stay, tagged:** Durnan as a secret Masked Lord and founder of the Red Sashes; Laeral as a moon elf. The published adventure names Mirt as the Masked Lord among the Castle Ward residents; say which is which."

Published adventure:
- Names Mirt as a Masked Lord (`sources/adventure-wdh.json:1391`: "{@creature Mirt|wdh} (see {@adventure appendix B|WDH|12}), a Masked Lord who serves as {@creature Laeral Silverhand|wdh}'s advisor, ...") and (`:32293`).
- Does not name Durnan as a Lord. Manshoon's list of "Masked Lords whose identities he knows" is: "{@creature Mirt|WDH}", "Corylus Thann √", "Thardouk Starbuckler", "Jelenn Urmbrusk √", "Dorgar Adarbrent" (`sources/adventure-wdh.json:30308` to `:30312`). Durnan is not on it.
- The Lords' identities "would be hidden even from each other" (`sources/adventure-wdh.json:30477`).

Wiki:
- Calls him a Lord and secret leader (wiki extract lines 68, 89, 102; quoted in A4).

Higher ranked: the adventure (rank 2) is silent about Durnan's office and does not contradict the campaign. The campaign's own ruling (ruling 8) makes it campaign-only. The wiki (rank 4) says he is a Lord. The page follows the campaign ruling and tags it.

**D2. Stat block: "Veteran (with modifications)" against no source**
- Page: "Stat block: **Veteran (with modifications)**." (page line 5)
- Wiki: "| challenge5e    = 9" (wiki extract line 64); no class (line 65).
- Adventure: no stat block (`sources/adventure-wdh.json:32064` to `:32072`).
- `docs/plans/harpers-out-of-scope-notes.md:766`: "Durnan's Notable Figures page uses a "Veteran" block, which is not the 2024 name."
- Higher ranked: the adventure gives no block, so no source outranks the label. The wiki (rank 4) gives CR 9. The label is the page's own. A call is needed (CR 9 from the wiki, or a stat block to design).

**D3. Family (wife and daughter, wiki only)**
- Wiki: "He was married to [[Mhaere Dryndilstann]] and had a daughter with her called [[Tamsil Dryndilstann]]..." (wiki extract line 91)
- Adventure: "If {@creature Durnan|WDH} has any living family members, he doesn't speak of them." (`sources/adventure-wdh.json:32069`)
- Campaign: no name (page line 25: "If he has living family, he does not speak of them.").
- Not a conflict between the adventure and the wiki (the adventure does not say he has none). A call is needed on whether the campaign uses the wiki's names. Campaign files do not name either.

**D4. Alignment, editions**
- Campaign and adventure: neutral (page line 5; `sources/adventure-wdh.json:1505`).
- Wiki 2e and 3e: "Neutral good" (wiki extract lines 49 and 56).
- Settled: 5e neutral, which the campaign uses. No action.

**D5. The merged Mirt page (agreement check)**
- Mirt page line 18 agrees with `sources/adventure-wdh.json:31014` on the descent, "of their own free will", "laden with treasures", "Both used magic to extend their lives" and "parted ways". Agreement: yes.
- Mirt page line 18 cites "(*Dragon Heist*, 5e)" without a line; the passage is in the Castle Ward chapter, not in Mirt's entry (`sources/adventure-wdh.json:32293` to `:32302`).
- Mirt page line 38: "- **Durnan:** Mirt's old companion from the Well. Mirt does not ask him about what they saw there, and he would like Durnan to sit at his table once `[design]`." Durnan's page does not say this. No conflict. The Mirt page's "Mirt does not ask him about what they saw there" also appears in the pilot files (`campaign/pilots/01-mirt-finished-pilot.md:36`: "- **Durnan:** Mirt's old companion from the Well. Mirt does not ask him about what they saw there, and he would like Durnan to sit at his table once."). No canon source.
- Mirt page line 26 ("Durnan has turned down every invitation for years `[design]`") is the same claim as `campaign/pilots/02-mirt-ember-volo-pilot.md:37`: "- **Durnan.** Durnan, who keeps the Yawning Portal, has refused every invitation to dine at the mansion for years." No canon source. Not on the Durnan page.
- Mirt page line 144: "> - **Conflicts:** Durnan as a Lord. The wiki says Mirt proposed Durnan as a Lord (wiki line 111). The campaign makes Durnan a secret Lord whom the Lords do not know (`open-lord-and-masked-lords.md:44`, `:60` and `:62`), so the page leaves that line out." The phrase "whom the Lords do not know" is not in the governance file. `open-lord-and-masked-lords.md:62` is a general rule that the Lords' identities are hidden from each other (see E2).
- Mirt page line 26: "Durnan has turned down every invitation for years `[design]`" and Mirt page line 38 are not on the Durnan page; the Durnan page would need no change for them.

**D6. "The Veterans' captain" (Lords' Alliance)**
- `campaign/quests/faction-events/lords-alliance/r25-warduke/ev-01-warduke.md:430`: "Durnan, the Veterans' captain and the Palace clerks will not act on a request that a companion makes in the member's name."
- `campaign/quests/faction-events/lords-alliance/r25-warduke/ev-01-warduke.md:37`: "The four Veterans are seasoned Watch soldiers whom Laeral's office lends for one operation at a time. They follow the member's plan and report to their own captain afterwards."
- The page does not mention the Veterans. The governance page and the Lords' Alliance guide do not name Durnan as captain (`campaign/guides/factions/03-lords-alliance.md:39`: "Durnan points the way, and Jalester opens by asking..."). A call is needed on whether Durnan leads the Veterans.

**D7. The Red Sashes: founder or secret leader**
- Page and campaign: "secret founder" (page line 25; `castle-ward.md:104`; `open-lord-and-masked-lords.md:44`).
- Wiki: "he was their secret leader" (wiki extract line 89).
- Campaign already notes it: `castle-ward.md:268` ("The page says Durnan is the Red Sashes' secret founder, where the wiki says secret leader.")

**D8. The knot in the Weave**
- `sources/adventure-wdmm.json:302`: "Halaster and several of his apprentices fell prey to this obsession, as did many Melairkyn dwarves and Durnan, the proprietor of the Yawning Portal."
- Campaign: `campaign/setting/geography/undermountain-and-skullport.md:154`: "> - **Conflicts:** Durnan and the knot. Dungeon of the Mad Mage says Durnan "fell prey to this obsession" (`adventure-wdmm.json:302`), and `campaign/setting/notable-figures/independents-allies/03-durnan.md` says nothing of an obsession. Nothing in `campaign/` mentions the knot in the Weave. The page states the published fact in GM Notes and does not give Durnan the symptom."
- Not a conflict on the page (the page says nothing of the knot). Campaign's own note asks that Durnan's symptom not be given. The drafter decides whether a GM note states the published fact.

---

## E. Stale lines in other files (not edited)

- **E1.** `campaign/setting/governance-and-guilds/open-lord-and-masked-lords.md:104` cites "`castle-ward.md` line 278 says Durnan as a Masked Lord "is not campaign-only"". The file has no line 278 about Durnan. Line 268 says "Durnan as a Masked Lord is campaign-only against Dragon Heist" (quoted in D1). The quoted phrase "is not campaign-only" is not in `castle-ward.md`.
- **E2.** `campaign/setting/notable-figures/harpers/01-mirt.md:144` says "The campaign makes Durnan a secret Lord whom the Lords do not know (`open-lord-and-masked-lords.md:44`, `:60` and `:62`)". Line 62 of the governance file says the Lords' identities are "hidden from each other" in general, and does not name Durnan. "whom the Lords do not know" is a gloss.
- **E3.** `campaign/gazetteer/waterdeep/castle-ward.md:111` ("Hook: Mirt and Durnan went down the Well together in the old days ...") is a day-one list hook drawn from the Castle Ward passage. It is the same Well history as `sources/adventure-wdh.json:31014`. Not stale; listed because the hook sits beside quest-time items.
- **E4.** `docs/plans/harpers-out-of-scope-notes.md:766` calls the Durnan block "Veteran". The label is the page's. The note itself says it is "not the 2024 name" and does not give a source for the label.
- **E5.** `campaign/pilots/01-mirt-finished-pilot.md:36` and `campaign/pilots/02-mirt-ember-volo-pilot.md:37` carry the Durnan lines that the Mirt page uses as `[design]` (see D5). The pilots are not canon.

---

## F. Gaps a Background would need that no source gives

1. **Birth year and birthplace.** The wiki gives "1283 DR" (wiki extract line 27) and "the remote North" (line 98), citing a Candlekeep forum post. No campaign file or the adventure gives either. The page would need `[research]`.
2. **Who he was before the Well.** No source names his first adventuring party, his teacher, or his first job. The wiki says he started adventuring with Mirt at ten (wiki extract line 98).
3. **The life-extension magic.** The adventure says "Both used magic to extend their lives" (`sources/adventure-wdh.json:31014`) and names no spell or item. The wiki's "potion of longevity" (wiki extract line 86) is a web-source claim, and no campaign file uses it. Any named magic is `[research]` or `[design]`.
4. **Family.** No dead family is named anywhere. The wife and daughter are wiki-only (D3). A background with family needs `[research]` on the names and `[design]` on any loss.
5. **Why he built the Yawning Portal and the Red Sashes.** The adventure says he built "the tavern called the Yawning Portal over the Well" (`sources/adventure-wdh.json:31014`). The wiki gives "the looted wealth" (wiki extract line 100) and a girlfriend he promised to return to (wiki extract line 100). The Red Sashes' history is not in any bundle (`open-lord-and-masked-lords.md:104`).
6. **A "silent ally of Mirt".** The page says it (line 25). No source says it. Mark `[research]` or drop it.
7. **Grimvault's origin.** The adventure gives the sword's name and that it is "his magic greatsword" (`sources/adventure-wdh.json:32070`). No source gives its origin.
8. **Age in 1492 DR.** The adventure says only "middle-aged" (`sources/adventure-wdh.json:32068`). 209 by arithmetic from the wiki's 1283 DR (A1).

---

## G. Inner-life hints in the sources (exact quotes)

- **Silence about the past.** "He doesn't like talking about his past, and he won't reveal anything about his time as an adventurer." — `sources/adventure-wdh.json:32068`
- **Grief behind the warnings.** "his blunt warnings to low-level adventurers are not cruelty but grief" — page line 21 (campaign; the adventure's version is "spares no pity on those who take the risk of entering Undermountain", `sources/adventure-wdh.json:32069`)
- **Charity with the unwary.** "If he's feeling charitable, he might gently discourage likable "nobodies" from venturing into Undermountain, if he thinks they wouldn't survive." — `sources/adventure-wdh.json:32071`
- **Cool dealing with an old employee.** "She and Durnan are on civil but cool terms. If she sees him at the bar, she will serve him without comment and charge him double the going rate. He will pay it without complaint. Neither will explain this." — `sources/Appendix_D_-_Running_the_Tavern.md:123` (Perella, the former bartender)
- **The knot.** "Halaster and several of his apprentices fell prey to this obsession, as did many Melairkyn dwarves and Durnan, the proprietor of the Yawning Portal." — `sources/adventure-wdmm.json:302` (see D8)
- **Approval as a gift.** "Approval is a two-word gift ("You fought well.")." — `.claude/skills/character-voices/voices/independents-allies.md:73`
- **Never on the Lords.** "Never: He never talks about Undermountain's depths, never mentions the Masked Lords, and never raises his voice." — `.claude/skills/character-voices/voices/independents-allies.md:76`
- **The girlfriend (wiki only).** "he made a promise to his girlfriend at that time to come back to her when he managed to become rich." — wiki extract line 100
