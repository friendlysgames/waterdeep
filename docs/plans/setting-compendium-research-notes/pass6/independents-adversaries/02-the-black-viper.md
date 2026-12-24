# Pass 6 research notes: The Black Viper (Lady Esvele Rosznar)

Page: `campaign/setting/notable-figures/independents-adversaries/02-the-black-viper.md`
Brief: `docs/plans/setting-compendium-pass6-brief.md` (rulings 1 to 19; user rulings Session 53)
Ruling used: Ches 1, 1492 DR is day one. Anything the sources narrate after that is quest-time (section C). The question "who knows she is Lady Esvele Rosznar on day one" is answered in D1 and A9.
Organization page: none. The Viper is an independent. The Doom Raiders quest overview lists her as "(Independent)" (`campaign/quests/faction-events/doom-raiders/m02-the-poisoned-delivery/overview.md:63`).
Factions Guide: none for her. `campaign/guides/factions/07-doom-raiders.md` has the Viper rank only (`:58`), which is a different thing.
Villains page: none.
Voice profile: `.claude/skills/character-voices/voices/independents-adversaries.md` lines 25 to 39 ("### The Black Viper (Lady Esvele Rosznar)").
Model notes used for format: `docs/plans/setting-compendium-research-notes/pass6/trollskull-community/01-talisolvanar-fellbranch.md`

## Method and caveats

- Campaign files: Grep and Read. Quotes are copied from tool output. Line numbers are file lines. Where a Grep result was saved to a file, I read that file.
- Published adventure: `sources/adventure-wdh.json`, quoted as the JSON string. JSON escapes are shown as plain quotes. `{@creature ...}` tags are left as written. Long matching lines were re-read with Read at the line number.
- Published adventure, Dungeon of the Mad Mage: `sources/adventure-wdmm.json` (Esvele's brother, lines 397 to 404 and 11114 to 11119), quoted the same way.
- Alexandrian: no Esvele text was found in the remix markdown files searched (Act III Arc D, Appendix B, Appendix C and Appendix D; see Not found). The Alexandrian PDFs were not opened for her.
- Wiki: `/tmp/claude-0/s/646798645033/scratchpad/wiki/02-the-black-viper.txt` (184 lines). It has two pages: "The Black Viper" (lines 2 to 92) and "Esvele Rosznar" (lines 94 to 198). Cited as "wiki extract line N". Reference tags are elided in the quotes. The wiki's Viper page is the title role, not the same as Esvele. The wiki's Esvele page cites "Waterdeep: Dragon Heist" p.196 for most of her history.
- Not readable: `sources/Other remix files/The Waterdavian's Guide to Waterdeep NPCs (...).docx` (`sources/SOURCE_GUIDE.md:695`). It is a broad NPC reference that may cover her. It needs extraction.
- `voicecheck.py` was not run. No file was edited except this notes file.

## Findings that change how the page is written

1. **The campaign's Esvele is not the adventure's Esvele in the same place.** The adventure puts her in the Old Tower in the Sea Ward. The campaign puts her Viper Den "directly above the Brandath Crypts" (structure doc and the Viper page). The Old Tower is Encounter 7 of the Dragon Heist adventure. See D4.
2. **The Viper's day-one identity is a campaign fact, and the adventure is quiet on who knows it.** The adventure says "No one knows her identity because she wears a mask" (`sources/adventure-wdh.json:3971`). It also says she "keeps her masked identity and thieving escapades a secret" (`:1088`). The Sea Ward gazetteer turns this into "keeps the double life secret from her house" (`campaign/gazetteer/waterdeep/sea-ward.md:82`), which the adventure does not say. See D1.
3. **Age seventeen is campaign-only.** The adventure says "a brash young noble" and "a young noblewoman" (`:31794` and `:9646`). "Seventeen" appears only in the structure doc and the Cassalanter location page (`campaign/structure/arc-g-cassalanter-villa.md:289`, `campaign/locations/cassalanter-villa/02-garden-mudroom.md:13`).
4. **The Viper's "Viper Den" and her crypt-mapping are not in the adventure.** The adventure's Esvele bought the old tower, found the vault entrance under it, and "doesn't know what keys are needed" (`:9662`). The Den is a campaign addition. See D4.
5. **Her brother is in the Mad Mage adventure, and no source dates his disappearance.** The Wazoo-era Mad Mage quest has her ask the party to find Kressando in Undermountain (`sources/adventure-wdmm.json:402`). The wiki says the disappearance was "around the same time" as the 1492 DR investigation (wiki extract line 170). See D6.
6. **The Viper page's stat block is "Rogue", and the page does not contain one.** The Doom Raiders quest says "Esvele uses the stat block on her Notable Figures page" (`campaign/quests/faction-events/doom-raiders/m02-the-poisoned-delivery/ev-01-the-poisoned-delivery.md:258`). The page has no stat block. See B and E3.

---

## A. Background facts by theme

### A1. Name, house and family

**Adventure, the pronunciation key**
> "Esvele Rosznar",
> — `sources/adventure-wdh.json:105` (the next line, 106, reads "EZ-veh-lay RAWJ-nar")

**Adventure, House Rosznar (Sea Ward)**
> "Once banished from Waterdeep for smuggling, slavery, and other crimes, this Tethyrian house has returned and is trying to overcome its dark past and disgraceful reputation by focusing on legitimate business ventures such as wine-making and gem trading. The family motto is \"We fly high and stoop swift.\" Rosznar Villa is situated on Thunderstaff Way between Copper Street and Shield Street in the Sea Ward, west of the High Road."
> — `sources/adventure-wdh.json:1087`

**Adventure, her place in the house and her secret**
> "Lady Esvele Rosznar (see \"The {@creature Black Viper|WDH}\" in appendix B) is a member of this house, though she keeps her masked identity and thieving escapades a secret."
> — `sources/adventure-wdh.json:1088`

**Adventure, the Viper entry (Appendix B): the myth and the adopted persona**
> "The {@creature Black Viper|wdh} was a notorious burglar, pickpocket, mugger, and assassin who died a century ago, after a long and nefarious career. Esvele Rosznar, a brash young noble, has recently adopted the {@creature Black Viper|WDH}'s persona to lead a secret life of crime. Like many other nobles, Esvele gossips about the {@creature Black Viper|WDH}'s exploits to lend credence to the villain's mystique."
> — `sources/adventure-wdh.json:31794`

**Adventure, the family's disgrace**
> "The Rosznar family was convicted of slave trading-highly illegal in Waterdeep-and banished over a hundred years ago, but has since returned. The Rosznars' inability to regain the respect they feel they deserve rankles them. The slave trade has continued in Amn and elsewhere, and it's not like other noble houses don't have skeletons in their closets. But just because of a little family squabble that went public, the Rosznar name has been said with a sneer for a century. As part of the family's constant effort to prove this conception wrong and win others' respect, Esvele has been brought up to be the most proper noble possible, partaking in lessons of etiquette, dance, and poise as befits someone of her station."
> — `sources/adventure-wdh.json:31795`

**Adventure, her rebellion and how she learned her trade**
> "In her younger days, Esvele openly rebelled, but that behavior led to locked doors at night and house guards watching her every move during the day."
> — `sources/adventure-wdh.json:31796`
> "So she taught herself how to pick locks, pluck keys from belts and pouches, clamber up walls, and sneak past guards-playing the perfect daughter by day while cutting loose at night. To hide her identity from those she met, she wore a hood and mask, exchanging her fine clothes for the kind of practical clothing her parents would never let her wear."
> — `sources/adventure-wdh.json:31797`

**Adventure, the costume and the fighting (the Appendix B entry's last paragraph)**
> "One of the things Esvele has learned is to embrace the legend of the {@creature Black Viper|WDH}. When she throws back her cloak to reveal the costume she has put together, most folk toss their purses and flee. If that doesn't work, she usually needs only to draw her dagger. Of course, some of the nobles she targets are made of sterner stuff, so Esvele has learned how to fight as well. She knows she's playing a dangerous game, but is satisfied that at least one member of the Rosznar family is earning the respect of Waterdeep's nobility."
> — `sources/adventure-wdh.json:31798`

**Adventure, her parents (a Founders' Day scene; the names are given here)**
> "Esvele Rosznar, the {@creature Black Viper|WDH} (see {@adventure appendix B|WDH|12}), is hiding in an alcove and putting on her {@creature Black Viper|WDH} mask and hood. She is wearing a sleek black leather suit, and a frilly ball gown lies at her feet. Esvele has slipped away from her overbearing parents, Rolteme and Azalea Rosznar, and is preparing to sneak through the villa and rob the Cassalanters blind."
> — `sources/adventure-wdh.json:20020` (quest-time scene at Cassalanter Villa; the parents' names are the day-one fact)

**Wiki, the parents**
> "| parents        = [[Rolteme Rosznar]],<br />[[Azalea Rosznar]]<ref name="WDH-p118">..."
> — wiki extract line 124 (the Esvele infobox; ref tags elided)

**Wiki, the brother (the sibling line; the disappearance date is in A7)**
> "| siblings       = [[Kressandro Rosznar]]<ref name="WDMM-p8">..."
> — wiki extract line 126 (ref tags elided)

**Wiki, the family's return**
> "In the late 15{{th}} century [[DR]], the Rosznar family returned from their banishment from Waterdeep after being convicted of slavery 100 years prior. But they were unable to regain the respect they'd lost due to the scandal that got them banished in the first place."
> — wiki extract line 163 (ref tags elided, the next sentence covers the slave trade in Amn)

### A2. The Viper persona and how she came to it

**Wiki, the title (the original Viper is 14th century; the title was adopted)**
> "One century after the death of the original Black Viper, in the late 15{{th}} century DR, she returned to Waterdeep to continue her criminal activities. Rumors passed between the noble houses of Waterdeep discussing how and why she'd returned, but none were true. In reality, the Black Viper's title and persona were adopted by [[Esvele Rosznar]], a brash young noble woman of Waterdeep who wanted a way to escape her day-to-day life."
> — wiki extract line 71 (ref tags elided; the Black Viper page, not the Esvele page)

**Wiki, her rebellion and the costume**
> "Esvele's escapades around the city of Waterdeep came to prominence when she embraced the title of the Black Viper, making her own costume to complete the transformation into the famous criminal who had died 100 years prior. Often she needed do nothing more than throw back her cloak and reveal her costume to have nobles throwing their money at her and running, maybe brandishing a dagger if they were brave. Though she understood the dangers of taking on such an identity, she knew how to fight if it came down to it."
> — wiki extract line 168 (ref tags elided)

**Campaign, the persona (the Viper page's own Persona, keep verbatim)**
> "**Persona.** To the world, Lady Esvele Rosznar is the dutiful younger daughter of House Rosznar: impeccably dressed, reliably present at social functions, and quietly disappointing in the marriage market. To those who see her at work, she is the Black Viper — sleek black leather, a hood and mask, and enough skill at lock, wall, and guard to make a decade of noble boredom look like excellent criminal preparation. Deep down, she is not sure whether she chose this life or whether the life chose her, and the question gets easier to ignore every time she gets away clean."
> — `campaign/setting/notable-figures/independents-adversaries/02-the-black-viper.md:21`

### A3. Her trade and her targets

**Adventure, the Wazoo's report that she robs nobles (the Rosznar day-one reputation)**
> "A notorious thief called the {@creature Black Viper|WDH}, long thought dead, has apparently returned to Waterdeep. She has already robbed at least a dozen noble estates. No one knows her identity because she wears a mask, but it was reported in The Waterdeep Wazoo that she's a noble. Find out what else the broadsheet's publisher knows about her and report back to me."
> — `sources/adventure-wdh.json:3971` (the quote is the Order's briefing, given to the party by Savra; the sentence "No one knows her identity" is the day-one fact)

**Campaign, the Rosznar secret as the Ahghairon history frames it (a `[research: wiki only]` claim)**
> "- The wiki also says Ahghairon banned slavery. Owners and traffickers had to free their slaves and stop the trade or be exiled, and all stopped, though some noble families, House Rosznar among them, kept the practice in secret (Forgotten Realms Wiki, History of Waterdeep; City of Splendors boxed set Who's Who in Waterdeep and Waterdeep: Dragon Heist p. 196). This is the root of the Rosznar secret in the published adventure. `[research: wiki only]`"
> — `campaign/setting/history/01-ahghairons-gifts.md:59` (the adventure's wording at `:31795` does not say the house kept slavery secret; see D1)

### A4. The house, the villa and the Sea Ward

**Campaign, Rosznar Villa (the head of the house is `[research]`)**
> "- On Thunderstaff Way between Copper Street and Shield Street, west of the High Road. House Rosznar is a Tethyrian house that was once banished from Waterdeep for smuggling, slavery and other crimes. It has returned and trades in wine-making and gem trading, under the motto \"We fly high and stoop swift.\" No source names the head of the house. [research]"
> — `campaign/gazetteer/waterdeep/sea-ward.md:77` (the adventure's parents are named at `sources/adventure-wdh.json:20020`; see D2)

**Campaign, the Sea Ward derived house**
> "- **Derived:** The Neverember House entry and the \"Sea Ward townhouse\" in **The Neighbors** are treated as one house. The Rosznar Villa entry and \"her estate in the Sea Ward\" in **The Poisoned Delivery** are likewise treated as one."
> — `campaign/gazetteer/waterdeep/sea-ward.md:250` (the paragraph continues with the Sea Ward's wealth; the derived rule is the point here)

### A5. Her base: the Old Tower in the Sea Ward (adventure) and the Viper Den (campaign)

**Adventure, the purchase (Encounter 7, the Old Tower, Summer)**
> "The old tower, formerly owned by a wizard, was recently bought by Esvele Rosznar, a young noblewoman with a fascinating alter ego (see \"The {@creature Black Viper|WDH}\" in appendix B)."
> — `sources/adventure-wdh.json:9646`

**Adventure, what she knows about the vault (the same encounter)**
> "Through her network of spies, Esvele learned about Lord Neverember's friendship with the tower's previous owner. Not long thereafter, she found the entrance to the Vault of Dragons beneath the tower. Unfortunately for her, she doesn't know what keys are needed to enter it or what lies within. When the characters arrive, Esvele is in {@area O2|1ab}, meeting with the following three guild representatives ({@creature commoner||commoners}):"
> — `sources/adventure-wdh.json:9662` (the three guild representatives are quest-time)

**Adventure, the vault's place under the tower (Stone's revelation)**
> "Any character who becomes attuned to the {@item Stone of Golorr|WDH} learns that the Vault of Dragons is hidden under an old tower in the Sea Ward (encounter 7, \"Old Tower\"). When they arrive at the tower, they encounter its new owner, who is discussing renovations with various local guild members."
> — `sources/adventure-wdh.json:6673`

**Adventure, her hiding of the entrance (quest-time, but the day-one fact that she is hiding a secret identity)**
> "Esvele offers to help the characters obtain the keys needed to unlock the Vault of Dragons and insists on accompanying them during their first foray into the vault, claiming all the while that she's capable of looking after herself. However this business with the party unfolds, she tries to conceal her secret identity from the characters for as long as possible."
> — `sources/adventure-wdh.json:9673` (quest-time offer; the secrecy is the day-one character trait)

**Campaign, the Viper Den above the Brandath Crypts (campaign-only; see D4)**
> "| PCs capture or expose Esvele | Bargains with information | Her Viper Den sits directly above the Brandath Crypts. She has found \"old tunnels\" beneath it. This is a **Vault of Dragons** clue path — the Viper Den becomes a backup Vault of Dragons entrance discovery. |"
> — `campaign/structure/arc-g-cassalanter-villa.md:297` (a table row; the structure doc is lower-ranked than the adventure for facts, but it is the campaign's own design)

**Campaign, the Den in the Vault quest (the same claim)**
> "- Esvele Rosznar's Viper Den (**Cassalanter Villa**) — her \"old tunnels\" beneath the villa run toward the City of the Dead; if the party's relationship with her is Ally or Rival-but-informed, she confirms the destination directly."
> — `campaign/structure/arc-j-vault-of-dragons.md:76`

**Campaign, the Den as the GM's note in the City of the Dead**
> "- **The Black Viper:** The Notable Figures page says her Viper Den sits above the Brandath Crypts and that she has mapped the crypt access for three months. She cannot open the vault and wants whatever is portable when someone else does."
> — `campaign/setting/geography/city-of-the-dead.md:100`

### A6. Her brother and the Undermountain thread

**Adventure, Esvele asks the party for her brother (Mad Mage, Undermountain; quest-time for the party)**
> "Esvele takes one or more of the adventurers aside as they prepare to make their initial descent into Undermountain and asks them to keep an eye out for Kressando, a 22-year-old man with fair skin and dark curly hair, trained in the arts of stealth and thievery. She also tells them that Kressando wears a platinum signet ring bearing the Rosznar family crest (a diving white falcon on a field of blue) and an inscription of the family motto (\"Fly high and stoop swift\")."
> — `sources/adventure-wdmm.json:402` (the next line, 403, carries the favour and the motto; the Dragon Heist entry is at that line)

**Adventure, the brother's fate (Mad Mage; the ring is in the Undermountain area)**
> "The finger upon which the ring rests once belonged to Kressando Rosznar, who came to Azrok's Hold after failing to make progress in dealings with the Xanathar Guild in Skullport. The young nobleman was looking to set up a slavery ring in Undermountain, with slaves flowing down from Waterdeep and money flowing up into House Rosznar's coffers as well as Azrok's war chest."
> — `sources/adventure-wdmm.json:11119` (the ring's inscription is at line 11118, "To Kres\u2014Fly high and stoop swift.")

**Wiki, the brother's disappearance (the wiki dates it to 1492 DR; the WDMM does not)**
> "Around the same time, she discovered that her younger brother [[Kressando Rosznar]] disappeared in [[Undermountain]] while he was conducting meeting with the [[Xanathar's Thieves' Guild]] in order to enter in slaving businesses. Esvele so hired adventurers to find and take back her brother."
> — wiki extract line 170 (ref tags elided; the same paragraph opens "In [[1492 DR]],{{Waterdeep-time}} Esvele was investigating the fate of a large sum of money embezzled by [[Dagult Neverember]]")

**Campaign, the brother's death (quest-time; the Undermountain pages)**
> "- **The Lords' Alliance:** Joroth Brighthelm, a dwarf spy for the Lords' Alliance, visits the Yawning Portal after news of Kressando Rosznar's death reaches the broadsheets."
> — `campaign/setting/geography/undermountain-and-skullport.md:94` (quest-time; the WDMM's line 444 says the same, "News of Kressando Rosznar's death is leaked...")

### A7. Who she is to the city (what the Wazoo and the city say)

**Adventure, the public's rumour (Appendix C's Gaxly, quest-time; the adventure's Gaxly note is "anonymous")**
> "The characters can meet with Gaxly Rudderbust (N male Illuskan human {@creature commoner}), the publisher of The Waterdeep Wazoo, and either succeed on a {@dc 12} Charisma (Intimidation or Persuasion) check or bribe him with at least 50 gp. If they do so, Gaxly shares his suspicions that the {@creature Black Viper|WDH} is the secret, evil twin sister of {@creature Ammalia Cassalanter|WDH} (see {@adventure appendix B|WDH|12}), and that she wears a mask to hide a disfigurement."
> — `sources/adventure-wdh.json:3972` (the Ammalia twin rumour is false; it is an Order quest, so it is quest-time)

### A8. Her cover and her manner (the Viper's voice and habits)

**Campaign, the Viper page's own Relationships paragraph is in section C; the day-one habit is in the Morale line**
> "**Morale.** In a fight, the Black Viper feints, disengages, and finds an exit. She does not kill and she does not linger. The party is more useful to her as a distraction than as a casualty."
> — `campaign/setting/notable-figures/independents-adversaries/02-the-black-viper.md:23`

**Campaign, the Viper's motives (keep verbatim; they match the adventure's Appendix B)**
> "**Motivations.** The Black Viper wants to rob the people she is forced to call peers, maintain the fiction of Lady Esvele the dutiful daughter, and stay free long enough to figure out what she actually wants."
> — `campaign/setting/notable-figures/independents-adversaries/02-the-black-viper.md:15`

### A9. Who knows she is Esvele on Ches 1, 1492 DR (day one)

This is the question the orchestrator asked. The sources say:
- The public does not know. "No one knows her identity because she wears a mask" (`sources/adventure-wdh.json:3971`). The Wazoo says only that she is a noble (same line).
- The family's knowledge is not stated in the adventure. Her parents are present at the Cassalanter event and she slips away from them (`:20020`), which implies they do not know what she is doing that night. This is a reading, not a quote. The adventure does say she "keeps her masked identity and thieving escapades a secret" (`:1088`).
- The campaign's gazetteer says "The published adventure says she keeps the double life secret from her house." (`campaign/gazetteer/waterdeep/sea-ward.md:82`). The adventure's wording is "keeps her masked identity and thieving escapades a secret" (`:1088`), with no "from her house" phrase. See D1.
- The Cassalanter household does not know: "The household does not know that Esvele is the Viper." (`campaign/quests/faction-events/order-of-the-gauntlet/m02-the-black-viper-investigation/design-notes.md:11`).
- Nobody in the Order's first mission knows: "Nobody in this Event knows who the Black Viper is. A member who read the Rosznar signet in **The Poisoned Delivery** may guess, and nothing here confirms it." (`campaign/quests/faction-events/order-of-the-gauntlet/m02-the-black-viper-investigation/ev-01-the-black-viper-investigation.md:22`)
- The Doom Raiders' cell knows her name in the quest (`campaign/quests/faction-events/doom-raiders/m02-the-poisoned-delivery/ev-01-the-poisoned-delivery.md:18`), but the Skeemo page says that customer line "has no campaign source" (`campaign/setting/notable-figures/doom-raiders/04-skeemo-weirdbottle.md:122`). Treat the Doom Raiders' knowledge as quest-time (C).
- Campaign-start GM truth: "She is Lady Esvele Rosznar, the dutiful younger daughter of House Rosznar." (`campaign/gazetteer/waterdeep/sea-ward.md:121`)

---

## B. Alignment, species, pronouns, stat block

**Name tag (for the drafter)**
- Summary: "> - *Tethyrian human noble/rogue, chaotic neutral, she/her*. Stat block: **Rogue**." — `campaign/setting/notable-figures/independents-adversaries/02-the-black-viper.md:5`

**Alignment**
- Summary: "chaotic neutral" (`02-the-black-viper.md:5`)
- Sea Ward gazetteer: "**The Black Viper (Chaotic Neutral, Tethyrian Human, she/her)**" — `campaign/gazetteer/waterdeep/sea-ward.md:115`
- Doom Raiders quest: "> Esvele Rosznar, the Black Viper (Chaotic Neutral, Tethyrian Human, she/her) :: a noblewoman turned cat burglar who is in a hurry, amused, and careful to reveal nothing." — `campaign/quests/faction-events/doom-raiders/m02-the-poisoned-delivery/ev-01-the-poisoned-delivery.md:184`
- Wiki, Esvele: "| alignment5e    = [[Chaotic neutral]]" — wiki extract line 152. Wiki, The Black Viper: "| alignment5e    = [[Chaotic Neutral]]" — wiki extract line 60.
- Adventure: no alignment line for Esvele. The adventure's House Rosznar entry does not give one.

**Species**
- Summary: "Tethyrian human" (`02-the-black-viper.md:5`)
- Sea Ward gazetteer and Doom Raiders quest: "Tethyrian Human" (`sea-ward.md:115`; `ev-01-the-poisoned-delivery.md:184`)
- Wiki: "| race           = [[Human]]<ref name="W-DH-p196" />" — wiki extract line 109.
- Adventure: "this Tethyrian house" (`sources/adventure-wdh.json:1087`). The adventure calls the house Tethyrian, not Esvele. "Tethyrian human" is a derived reading (see D5).

**Pronouns**
- Summary: "she/her" (`02-the-black-viper.md:5`)
- Wiki: "| sex            = Female<ref name="W-DH-p196" />" — wiki extract line 108 (Esvele infobox)
- Adventure: "She has already robbed at least a dozen noble estates." (`sources/adventure-wdh.json:3971`)
- No conflict.

**Stat block**
- Summary: "Stat block: **Rogue**." (`02-the-black-viper.md:5`)
- Wiki: "| class5e        = [[Rogue]]<ref name="IC">..." — wiki extract line 154 (Idle Champions citation); "| challenge5e    = 5" — wiki extract line 153.
- Adventure: no stat block for Esvele. The Appendix B entry (`:31781` to `:31800`) has no statistics line.
- Doom Raiders quest: "Skeemo uses the **Mage** stat block and Esvele uses the stat block on her Notable Figures page, and both flee from a fight." (`campaign/quests/faction-events/doom-raiders/m02-the-poisoned-delivery/overview.md:69`). The Viper page has no stat block, so the quest's pointer is stale (E3).

**Age**
- Campaign: "Esvele, age seventeen, is the Black Viper." (`campaign/structure/arc-g-cassalanter-villa.md:289`); "She is seventeen; she is not entirely sure how much trouble this is yet." (`campaign/locations/cassalanter-villa/02-garden-mudroom.md:13`)
- Adventure: "Esvele Rosznar, a brash young noble" (`sources/adventure-wdh.json:31794`); "a young noblewoman" (`:9646`). No number. Age 17 is campaign-only (see D7).

---

## C. Sentences on the current page that narrate a quest-time event or a day-one conflict

Current page: `campaign/setting/notable-figures/independents-adversaries/02-the-black-viper.md`. The page has no Background section yet. Its sections are Gamemaster's Summary, Roleplaying Information, Character Information and Overview.

| # | Line | Sentence (exact) | Status | Where the fact already lives |
|---|---|---|---|---|
| 1 | L7 | "> - **Featured in:** **Faction Outposts**, **Cassalanter Villa**, **Sea Maidens Faire**, **Vault of Dragons**, **The Black Viper Investigation**, **The Poisoned Delivery**, **Silencing Skeemo**, **Cassalanter Villa (location)**" | Quest and location list. Route under ruling 1. Four entries need checking: **Sea Maidens Faire** has no Viper scene (only `campaign/structure/arc-h-sea-maidens-faire.md:386` names Esvele, as the Cassalanter parallel); **Faction Outposts** names her once (`campaign/structure/arc-e-faction-outposts.md:450`); **The Black Viper Investigation** has her only as a rumour and a desk note (see D8) | `campaign/structure/arc-g-cassalanter-villa.md`; `campaign/structure/arc-j-vault-of-dragons.md`; `campaign/quests/faction-events/doom-raiders/m02-the-poisoned-delivery/ev-01-the-poisoned-delivery.md`; `campaign/quests/faction-events/doom-raiders/m04-silencing-skeemo/overview.md`; `campaign/quests/faction-events/order-of-the-gauntlet/m02-the-black-viper-investigation/ev-01-the-black-viper-investigation.md`; `campaign/locations/cassalanter-villa/02-garden-mudroom.md` |
| 2 | L11 | "**Resonance.** The Black Viper should inspire amusement with her irreverence toward the noble houses she robs; respect for the gap between who she is by day and what she does at night; and unease when she reveals how far she is willing to go to stay free." | Day-one register. Keep | A2, A8 |
| 3 | L13 | "**Emotions.** The Black Viper most often feels reckless glee at the work, wry self-awareness about her choices, contempt for the noble society that produced her, genuine excitement at the party's potential as allies or obstacles, and a restless hunger for something she cannot name." | "the party's potential as allies or obstacles" presumes the party exists in her world; a GM-level day-one emotion. Keep (ruling 3); drafter's call on "the party" | A8 |
| 4 | L21 | "**Persona.** ..." (full text in A2) | Day-one. Keep | A2 |
| 5 | L23 | "**Morale.** In a fight, the Black Viper feints, disengages, and finds an exit. She does not kill and she does not linger. The party is more useful to her as a distraction than as a casualty." | Day-one habit. Keep. The Poisoned Delivery shows her fleeing (`ev-01-the-poisoned-delivery.md:261`, "At the first hand on the coach, Esvele calls out to her driver, opens the far door and drops into the crowd.") | `campaign/quests/faction-events/doom-raiders/m02-the-poisoned-delivery/ev-01-the-poisoned-delivery.md:261` |
| 6 | L25 | Relationships paragraph, split into sentences below. | Mixed. See the sentences | See below |
| 7 | L29 | "The Black Viper is a masked cat burglar who robs the estates of Waterdeep's nobility, slipping past guards and wards with a skill that has made the name a byword in the Sea Ward. No one has caught her, and no one agrees on who she is." | Day-one. Keep | `campaign/gazetteer/waterdeep/sea-ward.md:115` (the page's name line) |

**Relationships paragraph (line 25), sentence by sentence (the page's text, exact)**
- R1 (day-one, with one clause to route): "The Black Viper is Lady Esvele Rosznar of House Rosznar (a member the house would prefer to forget if she were caught), an independent cat burglar with no faction affiliation, a wildcard who can be recruited for a Cassalanter Villa infiltration with a DC 14 Persuasion or Intimidation check, and a recurring complication in any noble estate the party decides to rob."
  - Route the clause "who can be recruited for a Cassalanter Villa infiltration with a DC 14 Persuasion or Intimidation check" to `campaign/structure/arc-g-cassalanter-villa.md:289-296` and `campaign/locations/cassalanter-villa/02-garden-mudroom.md:17-27` (the Esvele Interaction Table). The clause "a member the house would prefer to forget if she were caught" has no source (a `[research]` judgment).
- R2 (campaign-only claim, D4): "Her base of operations — the Viper Den — sits directly above the Brandath Crypts on the approaches to the Vault of Dragons, which means she has mapped the crypt access in more detail than any living person outside the Cassalanter household."
  - Campaign-only: `campaign/structure/arc-g-cassalanter-villa.md:297`. Adventure says otherwise: the Old Tower in the Sea Ward (`sources/adventure-wdh.json:9646`, `:6673`).
- R3 (quest-time): "In **Cassalanter Villa** she attends the Cassalanter event as a social guest and slips away mid-dinner to rob her hosts, creating a Batman/Catwoman dynamic with any party also running reconnaissance that evening."
  - Quest-time. `campaign/structure/arc-g-cassalanter-villa.md:289`; `campaign/locations/cassalanter-villa/02-garden-mudroom.md:11`; adventure `sources/adventure-wdh.json:20020`.
- R4 (quest-time): "In **Vault of Dragons** her knowledge of the crypt is an asset worth cultivating or a complication worth managing."
  - `campaign/structure/arc-j-vault-of-dragons.md:39` (the "Esvele relationship" row: "Ally / Rival / Unknown").
- R5 (campaign-only, partly contradicted): "She has been mapping the Brandath Crypts for three months and has located the vault entrance, but cannot open it — she has no Stone, no Eyes, no dragon to negotiate with."
  - The "found the entrance" half matches the adventure, but under the Old Tower (`sources/adventure-wdh.json:9662`). The "mapping the Brandath Crypts for three months" half is campaign-only (`campaign/setting/geography/city-of-the-dead.md:100`).
- R6 (day-one plan, campaign-only, contradicted in part): "Her plan is to be present when someone else opens it and take the most portable, highest-value items before the gold conversation bogs down."
  - The adventure has her willing to share: "Esvele is willing to bring them on as business partners, allowing them access to the vault (preferably when there aren't guild representatives around) in exchange for an equal share of whatever treasure it might contain." (`sources/adventure-wdh.json:9672`). Quest-time (Old Tower encounter). See D3.
- R7 (contradicted, D3): "She is not interested in the gold itself: 500,000 gp weighs ten thousand pounds and cannot be moved by a lone cat burglar."
  - Adventure: `sources/adventure-wdh.json:9672` (the equal share of "whatever treasure it might contain"). See D3.
- R8 (day-one motive, campaign-only): "She is interested in whatever magical artifacts, gems, and documentation are inside."
  - No source. A campaign design line. Drafter's call.
- R9 (quest-time): "When the party arrives at the crypts in **Vault of Dragons**, Esvele is already there doing reconnaissance."
  - Quest-time. `campaign/structure/arc-j-vault-of-dragons.md:76` (the Den's clue path) and `sources/adventure-wdh.json:9662` (the adventure's Esvele is at the Old Tower, not the crypts).
- R10 (quest-time, the party's dealings): "She does not antagonize them unless they attempt to cut her out of the take entirely."
  - Quest-time design. `sources/adventure-wdh.json:9672` (the offer to share); `campaign/quests/faction-events/doom-raiders/m02-the-poisoned-delivery/ev-01-the-poisoned-delivery.md:355`, which notes "Esvele Rosznar remembers the party's faces however the exchange went."

**Roleplaying text (verbatim lines, checked)**
- L15 Motivations (quoted in A8): day-one; keep.
- L17 Inspirations: "channel Catwoman (*DC Comics*), Lyra Belacqua (*His Dark Materials*), and Margaery Tyrell (*Game of Thrones*)." No quest-time clause.

**Voice profile, quest-time clauses (`.claude/skills/character-voices/voices/independents-adversaries.md`, lines 25 to 39)**
- Line 31 Swearing: "The Viper swears with relish, especially about her peers ("House Gralhund can go fuck itself, and I'll take the silverware on the way out.")." — **check**. It names House Gralhund, a quest faction (Gralhund Villa). No source gives the Viper a grudge against House Gralhund. Drafter's call whether a day-one insult can name a house that is a quest faction. The rest of the line ("Lord Gralhund has the spine of a boiled eel...") carries the same name.
- Line 33 Quirks: "The Viper compliments locks and insults their owners." — day-one habit. Its source wording is in the Doom Raiders quest (`campaign/quests/faction-events/doom-raiders/m02-the-poisoned-delivery/ev-01-the-poisoned-delivery.md:186`: "she compliments locks and insults their owners"), which is quest-time text describing a day-one habit. Keep.
- Line 35 Never: "She never reveals the Viper at a social event, never robs someone poor, and never lets herself be caged." — day-one.
- Line 37 Sample "As Esvele": "The Black Viper? How dreadfully exciting. Mother says she's probably a man." — day-one (mother, in the family). Keep.
- Line 39 Under pressure: "Right. Fun's over. Let me go, or I'll make sure everyone in the Sea Ward knows your face by morning." — day-one. Keep.

---

## D. Conflicts

**D1. Who knows she is Esvele (the secret, and "from her house")**
- Adventure: "No one knows her identity because she wears a mask, but it was reported in The Waterdeep Wazoo that she's a noble." (`sources/adventure-wdh.json:3971`)
- Adventure: "though she keeps her masked identity and thieving escapades a secret." (`:1088`)
- Campaign gazetteer: "The published adventure says she keeps the double life secret from her house." (`campaign/gazetteer/waterdeep/sea-ward.md:82`)
- Campaign gazetteer, the GM truth: "She is Lady Esvele Rosznar, the dutiful younger daughter of House Rosznar." (`sea-ward.md:121`)
- Higher ranked: the adventure for what is said about secrecy. The campaign's "from her house" claim goes beyond the adventure's words. The campaign's GM truth (identity) is the page's own fact and is allowed by ruling 19. The orchestrator should decide whether "from her house" stays.

**D2. The head of the house and the parents**
- Campaign gazetteer: "No source names the head of the house. [research]" (`sea-ward.md:77`)
- Adventure: "Esvele Rosznar, the {@creature Black Viper|WDH} ... is hiding in an alcove ... Esvele has slipped away from her overbearing parents, Rolteme and Azalea Rosznar" (`sources/adventure-wdh.json:20020`)
- Wiki: "| parents        = [[Rolteme Rosznar]],<br />[[Azalea Rosznar]]" (wiki extract line 124)
- Higher ranked: the adventure names the parents. The campaign's "No source names the head of the house" is contradicted only if "head of house" means a parent. Flag the gazetteer's `[research]` tag for the orchestrator.

**D3. Gold: does she want it?**
- Page, Relationships R7: "She is not interested in the gold itself: 500,000 gp weighs ten thousand pounds and cannot be moved by a lone cat burglar."
- Adventure: "Esvele is willing to bring them on as business partners, allowing them access to the vault ... in exchange for an equal share of whatever treasure it might contain." (`sources/adventure-wdh.json:9672`)
- Higher ranked: the campaign outranks the adventure, but the page's line is a quest-era design that the adventure's Old Tower encounter contradicts. The adventure's version is quest-time, so the orchestrator decides which to keep on a day-one page. The page's "cannot be moved" logic is a campaign inference.

**D4. Where her base is: Old Tower or Viper Den**
- Adventure, the tower: "The old tower, formerly owned by a wizard, was recently bought by Esvele Rosznar" (`sources/adventure-wdh.json:9646`)
- Adventure, the Sea Ward: "the Vault of Dragons is hidden under an old tower in the Sea Ward" (`:6673`)
- Adventure, the mausoleum: "The {@item Stone of Golorr|WDH} has revealed that the Vault of Dragons lies beneath the Brandath family mausoleum in the City of the Dead." (`:8358`)
- Campaign: "Her Viper Den sits directly above the Brandath Crypts." (`campaign/structure/arc-g-cassalanter-villa.md:297`)
- Campaign: "The campaign uses the mausoleum only." (`campaign/setting/lore/vault-of-dragons.md:30`)
- Higher ranked: the campaign. The campaign's lore uses the mausoleum, so the Den above the crypts is consistent with the campaign's vault. The adventure's Old Tower is a Sea Ward site the campaign drops (`vault-of-dragons.md:30`). The Den is a campaign addition, not an adventure fact.

**D5. Species: "Tethyrian" for her or for the house**
- Adventure: "this Tethyrian house" (`sources/adventure-wdh.json:1087`)
- Campaign: "(Chaotic Neutral, Tethyrian Human, she/her)" (`sea-ward.md:115`)
- Higher ranked: the campaign for the page's species tag. The adventure's word is about the house. Mark "Tethyrian human" as derived ([research]) on the drafter's list.

**D6. The brother's disappearance date**
- Wiki: "Around the same time, she discovered that her younger brother [[Kressando Rosznar]] disappeared in [[Undermountain]]" (wiki extract line 170), where "Around the same time" is the 1492 DR investigation.
- Adventure (Mad Mage): "Esvele takes one or more of the adventurers aside as they prepare to make their initial descent into Undermountain" (`sources/adventure-wdh.json` is silent; `sources/adventure-wdmm.json:402`).
- Higher ranked: the WDMM for the sequence (the brother's search starts when the party descends). The wiki's "1492 DR" date is `[research: wiki only]`. The campaign has no brother on the Viper page.

**D7. Age**
- Campaign: "Esvele, age seventeen, is the Black Viper." (`campaign/structure/arc-g-cassalanter-villa.md:289`)
- Adventure: "Esvele Rosznar, a brash young noble" (`sources/adventure-wdh.json:31794`)
- Higher ranked: the adventure says "young", not seventeen. The campaign's number is a design choice (`arc-g:481`: "Esvele's age — seventeen — is a deliberate characterization choice."). Keep as campaign-only.

**D8. The Black Viper Investigation: is she in it?**
- Page's Featured-in list: "**The Black Viper Investigation**" (`02-the-black-viper.md:7`)
- Quest: "Nobody in this Event knows who the Black Viper is." (`campaign/quests/faction-events/order-of-the-gauntlet/m02-the-black-viper-investigation/ev-01-the-black-viper-investigation.md:22`) and "The story is false. The Black Viper is not Lady Ammalia's twin, and nobody in this mission knows who she is." (`campaign/quests/faction-events/order-of-the-gauntlet/m02-the-black-viper-investigation/overview.md:26`)
- Higher ranked: the quest files. She is a rumour and a desk note in that mission, not a character who appears.

**D9. The Viper's stat block**
- Summary: "Stat block: **Rogue**." (`02-the-black-viper.md:5`)
- Quest: "Esvele uses the stat block on her Notable Figures page" (`campaign/quests/faction-events/doom-raiders/m02-the-poisoned-delivery/overview.md:69`)
- Page: no stat block in the file.
- Higher ranked: none ruled. The page's summary is the only "Rogue" statement in the campaign. The quest's pointer is stale (E3).

---

## E. Stale lines in other files (not edited) and routed quest references

**E1. Campaign pages that mention her in a Cassalanter-tied way (routed; do not restate on the page)**
- `campaign/guides/trollskull-manor/06-tavern-time.md:47`: "| **Cassalanter Villa** | Lady Esvele Rosznar, as herself |" (quest-time table row).
- `campaign/setting/notable-figures/cassalanters/02-ammalia-cassalanter.md:143`: "> - **Conflicts:** The Black Viper. `Appendix_C_-_Player_Faction_Missions.md:1013` has a rumor that the Black Viper is Ammalia's hidden twin, and `quests/faction-events/order-of-the-gauntlet/m02-the-black-viper-investigation/overview.md:26` calls the story false. The page gives her no twin."
- `campaign/locations/cassalanter-villa/17-stream-and-pool.md:23`: "If the Esvele Rosznar rooftop escape route is not available, this is the safe extraction path." (quest-time, Cassalanter Villa)

**E2. The Poisoned Delivery (quest-time facts that are not restated on the page)**
- "Esvele Rosznar ordered the vials through the Black Network so she could dose the brandy of Cevin Rallygar, a merchant who has been ruining small carters and who is suing a Sea Ward trading company that House Rosznar holds shares in." (`campaign/quests/faction-events/doom-raiders/m02-the-poisoned-delivery/ev-01-the-poisoned-delivery.md:18`). Quest-time (Doom Raiders mission 2).
- "> Any character who watches her hand while she counts out the pouch and makes a successful DC 14 Intelligence (History) check sees the edge of a signet ring turned face-inward on her glove, carved with the crest of House Rosznar." (`ev-01-the-poisoned-delivery.md:193`). Quest-time; the signet ring's crest is the day-one house crest only if a source gives it. The adventure does not name the crest; the WDMM gives "a diving white falcon on a field of blue" (`sources/adventure-wdmm.json:402`).
- "Silencing Skeemo" reads the outcomes (`campaign/quests/faction-events/doom-raiders/m04-silencing-skeemo/overview.md:21`).

**E3. Stale: the Doom Raiders' pointer to a Viper stat block**
- `campaign/quests/faction-events/doom-raiders/m02-the-poisoned-delivery/overview.md:69`: "Esvele uses the stat block on her Notable Figures page". The page has none (see D9).
- `campaign/quests/faction-events/doom-raiders/m02-the-poisoned-delivery/ev-01-the-poisoned-delivery.md:258`: "> Esvele uses the stat block on her Notable Figures page, and she wants no fight with anyone."

**E4. Stale: the Skeemo page's wiki line**
- `campaign/setting/notable-figures/doom-raiders/04-skeemo-weirdbottle.md:122`: "> - **Research:** The wiki's Esvele Rosznar customer line (`:73`, citing p. 40) has no campaign source, and the Cassalanter secrecy rule makes it unsafe, so the page leaves it out." Consistent with D1; it shows the Doom Raiders' knowledge of her name is not sourced at day one.

**E5. Sea Ward gazetteer: the house head (see D2)**
- `campaign/gazetteer/waterdeep/sea-ward.md:77` has "No source names the head of the house. [research]". The adventure names the parents at `:20020`.

**E6. A second Esvele reference that is not the Viper**
- None found. The Doom Raiders informant "Tally" is a different character (`campaign/quests/faction-events/doom-raiders/r25-ardragon/ev-01-ardragon.md:191`), not relevant here.

**E7. Mad Mage (routed)**
- `campaign/setting/geography/undermountain-and-skullport.md:158` lists "Kressando Rosznar" as "Names with no Notable Figure page, kept as plain text". The brother's rescue is a Mad Mage quest, not a Ches 1 fact (see A6).

---

## F. Gaps a Background needs that no source gives

For each gap: what the sources say, and what the drafter must stay consistent with. Invented material carries `[design]` and is listed in the Draft Notes.

1. **Her age on Ches 1.** Campaign: seventeen (`campaign/structure/arc-g-cassalanter-villa.md:289`). Adventure: "young". The drafter uses seventeen as a campaign fact with `[research]`, or leaves it.
2. **How she learned the trade.** Adventure: "So she taught herself how to pick locks, pluck keys from belts and pouches, clamber up walls, and sneak past guards" (`sources/adventure-wdh.json:31797`). No teacher. Do not name one.
3. **Her first heist and when she began.** No source dates it. The wiki's "Around the same time" for the brother is the only date (wiki extract line 170).
4. **Her brother's life.** The WDMM gives his age, looks and ring (`sources/adventure-wdmm.json:402`). His life before the disappearance is not in any file. He is a Mad Mage thread, so do not invent his history beyond the sourced facts.
5. **Her parents' characters.** Adventure: "overbearing parents" (`sources/adventure-wdh.json:20020`). The campaign has no more. Keep to that.
6. **Her faith.** No source. Do not give her one.
7. **Her relationship with the family's servants or friends.** No source.
8. **The Old Tower's history.** The adventure: "formerly owned by a wizard" (`:9646`). The wiki says the wizard tower was bought in 1492 DR (wiki extract line 170 "purchased the wizard's tower"). Do not name the wizard.
9. **Where she lives on Ches 1.** Adventure: the Rosznar Villa on Thunderstaff Way (`sources/adventure-wdh.json:1087`), the Old Tower (`:9646`), and the Viper Den (campaign, `arc-g:297`). The sources conflict (D4). The drafter's call.
10. **Her plan for the Vault.** Campaign only (see R5 to R7).

---

## G. Inner-life hints in the sources (exact quotes)

These are the sourced hints a Background or the personal goals may use. They must not be contradicted.

- **Being the perfect daughter by day.** "So she taught herself how to pick locks, pluck keys from belts and pouches, clamber up walls, and sneak past guards-playing the perfect daughter by day while cutting loose at night." — `sources/adventure-wdh.json:31797`
- **Satisfaction in the family's name.** "She knows she's playing a dangerous game, but is satisfied that at least one member of the Rosznar family is earning the respect of Waterdeep's nobility." — `sources/adventure-wdh.json:31798`
- **The family's wound.** "But just because of a little family squabble that went public, the Rosznar name has been said with a sneer for a century." — `sources/adventure-wdh.json:31795`
- **Her rebellion.** "In her younger days, Esvele openly rebelled, but that behavior led to locked doors at night and house guards watching her every move during the day." — `sources/adventure-wdh.json:31796`
- **Her image of the myth.** "Esvele gossips about the {@creature Black Viper|WDH}'s exploits to lend credence to the villain's mystique." — `sources/adventure-wdh.json:31794`
- **Her wish for the Rosznar name.** "Esvele has been brought up to be the most proper noble possible" (see the full paragraph at `:31795`).
- **Her brother.** "Esvele takes one or more of the adventurers aside ... and asks them to keep an eye out for Kressando" (`sources/adventure-wdmm.json:402`). "She promises that if the characters can facilitate Kressando's safe return or deliver proof of his whereabouts to Esvele, she will owe them a favor, adding that \"You can trust in House Rosznar.\"" (`:403`). "Returning Kressando's ring to Esvele completes the quest and places her in the party's debt." (`:404`)
- **Her parents at the villa.** "Esvele has slipped away from her overbearing parents, Rolteme and Azalea Rosznar" (`sources/adventure-wdh.json:20020`).
- **Her secrecy.** "she tries to conceal her secret identity from the characters for as long as possible." (`:9673`). The adventure's Lord Neverember connection: "Esvele learned about Lord Neverember's friendship with the tower's previous owner." (`:9662`).
- **Her fear, in the page's voice.** "Deep down, she is not sure whether she chose this life or whether the life chose her, and the question gets easier to ignore every time she gets away clean." — `campaign/setting/notable-figures/independents-adversaries/02-the-black-viper.md:21` (the page's own Persona; keep verbatim).
- **Her tone, in the voice file.** "Reckless glee and contempt for her own class. Her wry self-awareness shows in jokes about her double life. Unease surfaces when someone threatens her freedom, and the voice goes flat and serious." — `.claude/skills/character-voices/voices/independents-adversaries.md:32`. "Esvele yawns behind a fan when anyone discusses the Viper." — same file, line 33.
- **Personal goals already in the page (Motivations, keep verbatim).** "The Black Viper wants to rob the people she is forced to call peers, maintain the fiction of Lady Esvele the dutiful daughter, and stay free long enough to figure out what she actually wants." — `02-the-black-viper.md:15`
