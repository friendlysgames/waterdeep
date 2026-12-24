# Pass 6 research notes: Aurinax

Page: `campaign/setting/notable-figures/independents-allies/19-aurinax.md`
Brief: `docs/plans/setting-compendium-pass6-brief.md` (rulings 1 to 19; user rulings Session 53)
Ruling used: Ches 1, 1492 DR. Everything the adventure or the Alexandrian narrates after that date is routed in section C.
Organization page: none. The page gives "**Affiliation:** Independent" (`19-aurinax.md:6`). No file under `campaign/setting/organizations/` covers him.
Factions Guide: none. Villains page: none.
Voice profile: `.claude/skills/character-voices/voices/independents-allies.md` lines 354 to 368 ("### Aurinax").
Model notes used for format: `docs/plans/setting-compendium-research-notes/pass6/trollskull-community/01-talisolvanar-fellbranch.md`

## Method and caveats

- Campaign files: Grep and Read. Quotes are copied from tool output. Line numbers are file lines. Long Grep lines were re-read with Read.
- Published adventure: `sources/adventure-wdh.json`. Quoted as the JSON string, with escapes shown as plain quotes. `{@...}` tags are left as written.
- Alexandrian PDFs were read as page images with the Read tool's `pages` parameter. There was no shell, so `pdftotext` was not run. Every PDF quote below is a transcription from the image and must be checked with `pdftotext -layout` before it goes into prose. Pages read: `sources/28. Addendum The Dragon of Dragon Heist.pdf` (printed pp.219 to 224), `sources/20. The Vault.pdf` (printed pp.136 to 141), `sources/18. Golorr Artifacts.pdf` (printed pp.125 to 129, all five pages), `sources/13. Clues and Timelines.pdf` (printed pp.97 to 99), `sources/19. The Brandath Crypts.pdf` (printed pp.130 to 132).
- Alexandrian markdown: `sources/Act_III_Arc_D.md`. It does not name Aurinax (Grep, all lines).
- Appendix B, C and D markdown: Grep for Aurinax. No match.
- Wiki: `/tmp/claude-0/s/646798645033/scratchpad/wiki/19-aurinax.txt`, read in full (114 lines). Cited as "wiki extract line N". The wiki is a secondary source and ranks last.
- Not read: the research bundles under `sources/research/` (secondary extracts). Not opened: the `.docx` files (see Not readable).
- `SOURCE_GUIDE.md` descriptions of PDFs are not sources. Where they disagree with the PDF text I read, the disagreement is listed under D.
- `voicecheck.py` was not run. No file was edited except this notes file.

## Findings that change how the page is written

1. **Pronouns: he/him, sourced.** The adventure says: "{@creature Aurinax|WDH} is a male {@creature adult gold dragon} who can freely ignore {@i Ahghairon's dragonward} (see \"Ahghairon's Dragonward,\") and reside in the city." (`sources/adventure-wdh.json:31745`). The page already says "he/him" (`19-aurinax.md:5`). Two campaign files say the page has no pronouns. Both are stale (E1, E2).
2. **The oath, and who he gave it to.** The adventure says: "In exchange for the staff, {@creature Aurinax|WDH} promised to guard the gold until such time as Neverember or his appointed vassals removed it." (`sources/adventure-wdh.json:454`). The campaign word "oath" was settled by the user in Session 51 (`campaign/setting/lore/vault-of-dragons.md:165`). Only Neverember and his appointed vassals may remove the gold: "The only individuals authorized to remove the gold under {@creature Aurinax|WDH}'s watch are Dagult Neverember and his appointed vassals, none of whom are currently in Waterdeep." (`sources/adventure-wdh.json:14751`). The guide's contrary reading is at D1.
3. **How long he has been in the vault: no source gives a count of years.** The adventure dates the bargain only to "When Dagult Neverember became the Open Lord of Waterdeep" (`sources/adventure-wdh.json:31746`). The campaign places the bargain after the vault was found, and it says the discovery is undated: "Undated, between the start of the tenure and 1489 DR" (`campaign/setting/history/06-the-open-lords-fall.md:131`). The Alexandrian timeline (PDF 13, printed p.98) does not mention Aurinax. Arithmetic from the sources' own dates, not a source statement: the start of Neverember's tenure is about 1467 DR (`campaign/setting/history/06-the-open-lords-fall.md:16` and the wiki), and the ouster is 1489 DR. That gives a bargain between about 1467 and 1489 DR, which is 3 to 25 years before Ches 1, 1492 DR. The campaign's own wording is "Aurinax has waited alone beneath the mausoleum for years" (`campaign/setting/history/06-the-open-lords-fall.md:57`).
4. **The dragonstaff.** The adventure's descriptions, in the order the page needs them: the staff "has the power to prevent other dragons from entering the city" (`sources/adventure-wdh.json:454`). A creature touched by it "can ignore {@i Ahghairon's dragonward} and move through the city freely" (`sources/adventure-wdh.json:495`). The staff is "carved and painted to resemble a pair of entwined dragons-one red, one gold" (`sources/adventure-wdh.json:14747`). It is Aurinax's payment with the gemstones (`sources/adventure-wdh.json:14763`). Jarlaxle wants it (`sources/adventure-wdh.json:14786`). The adventure has no Appendix A entry that describes it beyond the list (`sources/adventure-wdh.json:31616`, `:31631`). PDF 18 has no staff description. `SOURCE_GUIDE.md:464` says it does (D6).
5. **What Aurinax knows on day one.** He knows the gold's source: "Deep down, {@creature Aurinax|WDH} knows where the gold came from, but the dragon has allowed his greed and his agreement with Lord Neverember to cloud his moral judgment." (`sources/adventure-wdh.json:14753`). He remembers Renaer as a child and knows nothing of the feud: "the dragon remembers meeting Renaer when he was but a child" and "The dragon knows nothing of the animosity between Renaer and his father." (`sources/adventure-wdh.json:14752`). He is fond of Hlam (`sources/adventure-wdh.json:14846`). Nobody else in the city knows: "there's no one left in Waterdeep who knows about {@creature Aurinax|WDH} or the whereabouts of the dragonstaff." (`sources/adventure-wdh.json:31747`). The wiki says otherwise (D2).
6. **The Alexandrian's view of the character.** "Aurinax and his relationship with Lord Neverember is not previously established in the campaign." (PDF 28, printed p.219). The Alexandrian suggests a red dragon in his place (PDF 28, printed p.220: "First, it shouldn't be a gold dragon."; PDF 20, printed p.139). The campaign keeps the gold dragon (`campaign/setting/lore/vault-of-dragons.md:103`). This is a remix change, not a day-one fact.
7. **Alignment and stat block.** The wiki gives "lawful good" (wiki extract line 59) and "Adult in 1492 DR" (line 18). PDF 28 (printed p.220) says "Gold dragons are Lawful Good". The adventure lines read here give no alignment word for him. The stat block is "adult gold dragon" (`sources/adventure-wdh.json:14750`, `:31754`). The Bestiary entry does not exist (`campaign/structure/arc-j-vault-of-dragons.md:328`).

## A. Background facts by theme

### A1. Origin, species and age

**Adventure, Appendix B, Aurinax entry**
> "{@creature Aurinax|WDH} is a male {@creature adult gold dragon} who can freely ignore {@i Ahghairon's dragonward} (see \"Ahghairon's Dragonward,\") and reside in the city."
> — `sources/adventure-wdh.json:31745`

**Adventure, Game Statistics**
> "{@creature Aurinax|WDH} is an {@creature adult gold dragon}. He often assumes the form of an elderly gold dwarf named Barok Clanghammer, who uses the dragonstaff as a walking stick."
> — `sources/adventure-wdh.json:31754`

**Wiki**
> "| age            = [[Dragon aging|Adult]] in [[1492 DR]]{{WDH-time}}"
> — wiki extract line 18

> "'''Aurinax''' ({{Pronounce|OR|ah|nax|refs=<ref name=\"WDH5e-p4\">{{Cite book/Waterdeep: Dragon Heist|4}}</ref>}}) was a [[gold dragon]] resident of the [[Dragon Tower]] of [[Waterdeep]] in the late 15{{th}} century [[DR]].<ref name=\"WDH5e-p194\" />"
> — wiki extract line 64

**Campaign, arc-j Overview**
> "Aurinax, an adult gold dragon, had lived openly in Waterdeep for decades — a privilege granted by the dragonstaff of Ahghairon, which let him ignore the dragonward that kept every other creature of his kind out of the city."
> — `campaign/structure/arc-j-vault-of-dragons.md:15`

### A2. Maaril and the staff

**Adventure, Appendix B**
> "Maaril, the archmage who last wielded the {@item dragonstaff of Ahghairon|WDH}, was {@creature Aurinax|WDH}'s friend, and invited the dragon to stay with him in the city's Dragon Tower. Shortly before the Spellplague, Maaril went mad and left Waterdeep, entrusting the {@item dragonstaff of Ahghairon|WDH} to {@creature Aurinax|WDH}. (See {@adventure appendix A|WDH|11} for information on the dragonstaff.)"
> — `sources/adventure-wdh.json:31745`

**Wiki**
> "He was good friends with [[Maaril|Maaril the Dragon Mage]]."
> — wiki extract line 79

**Campaign, arc-j Overview**
> "The staff had come to him from Maaril, the last archmage to wield it, who went mad shortly before the Spellplague and fled the city, leaving the staff in Aurinax's care rather than see it fall to someone who might misuse it."
> — `campaign/structure/arc-j-vault-of-dragons.md:15`

**Campaign, history of the staff**
> "The dragonstaff of Ahghairon passed from the archmage Maaril to Aurinax before the Spellplague, and Jarlaxle wants it as leverage over Waterdeep. See **Aurinax** and **Jarlaxle Baenre**."
> — `campaign/setting/history/01-ahghairons-gifts.md:89`

**Alexandrian, PDF 20 printed p.139, read as image**: "I considered trying to drop some lore into earlier sections of the scenario regarding Aurinax and his relationship with Lord Dagult, but it still ended up feeling like an unneeded complication." PDF 20 does not name Maaril in pp.136 to 141. PDF 28 printed pp.219 to 224 does not name Maaril either.

### A3. The staff itself

**Adventure, Ahghairon's Dragonward**
> "Waterdeep is blanketed by an undispellable magical effect called {@i Ahghairon's dragonward}. The effect originates from somewhere under Ahghairon's Tower in the Castle Ward and is permanent. Dragons and all other creatures of the dragon type are physically unable to enter the city (or its sewers) as long as the dragonward persists. The effect doesn't extend to the harbor or into Undermountain."
> — `sources/adventure-wdh.json:494`

> "A creature of the dragon type that is touched by the {@item dragonstaff of Ahghairon|WDH} (see {@adventure appendix A|WDH|11}) can ignore {@i Ahghairon's dragonward} and move through the city freely. The effect lasts until the creature is touched again by the staff, or until the passage of a period of time specified by one who is attuned to the staff."
> — `sources/adventure-wdh.json:495`

> "The {@i dragonstaff} is currently in the possession of an adult gold dragon named {@creature Aurinax|WDH} (see {@adventure appendix B|WDH|12}), who guards a hidden vault under the city."
> — `sources/adventure-wdh.json:496`

**Adventure, Aurinax stat section**
> "{@creature Aurinax|WDH} won't give up his gemstones or the {@item dragonstaff of Ahghairon|WDH} willingly, since they are his payment for guarding the gold. If need be, however, the dragon is willing to use the staff's power on behalf of the city in exchange for more gemstones."
> — `sources/adventure-wdh.json:14763`

**Adventure, Appendix A list**
> "{@creature Aurinax|WDH} has the {@item dragonstaff of Ahghairon|wdh}."
> — `sources/adventure-wdh.json:31616`

**Campaign, dragonward page**
> "- **Who holds the dragonstaff:** Aurinax, an adult gold dragon, holds the dragonstaff of Ahghairon and guards the hidden vault under the city. He can ignore the ward himself and lives in the city as the dwarf Barok Clanghammer. He stays in humanoid form until a fight starts, because he cannot easily carry the staff in dragon form."
> — `campaign/setting/geography/dragonward-and-walking-statues.md:110`

> "- **How Aurinax treats it:** He attacks only to defend himself, the staff or the gold. He will not give the staff up willingly, because it is his payment, but he will use its power on behalf of the city in exchange for more gemstones."
> — `campaign/setting/geography/dragonward-and-walking-statues.md:113`

**Stone imagery (Alexandrian, PDF 18, printed p.129, read as image)**: "A golden dragon, aging so rapidly that scales shed from its skin." This is a Stone vision, not a fact about Aurinax.

### A4. The bargain with Neverember

**Adventure, Appendix B**
> "When Dagult Neverember became the Open Lord of Waterdeep, he cut a deal with the dragon. Under its terms, {@creature Aurinax|WDH} could keep the {@item dragonstaff of Ahghairon|WDH} in exchange for guarding a vault beneath the city. When Neverember eventually removed the treasure from the vault, {@creature Aurinax|WDH} and the {@i dragonstaff} could return to the Dragon Tower."
> — `sources/adventure-wdh.json:31746`

**Adventure, vault description (the terms)**
> "The dwarf, who calls himself Barok Clanghammer, is really the {@creature adult gold dragon} {@creature Aurinax|WDH} (see {@adventure appendix B|WDH|12}) in disguise. He guards the gold for Lord Dagult Neverember and holds the {@item dragonstaff of Ahghairon|WDH} (see {@adventure appendix A|WDH|11}) in exchange for his services."
> — `sources/adventure-wdh.json:14750`

**Campaign, history/06**
> "- Aurinax, an adult gold dragon, holds the dragonstaff of Ahghairon and can ignore the dragonward. Neverember let him keep the staff in exchange for guarding the vault until Neverember or his appointed vassals came to remove the gold."
> — `campaign/setting/history/06-the-open-lords-fall.md:55`

> "- No vassal was ever named. Aurinax has waited alone beneath the mausoleum for years, and he is unsure what his oath to a former Open Lord is worth now that the office is gone."
> — `campaign/setting/history/06-the-open-lords-fall.md:57`

**Campaign, vault lore**
> "- **The bargain:** Neverember let Aurinax keep the dragonstaff in exchange for guarding the vault until Neverember or his appointed vassals came to remove the gold. Dragon Heist places the deal when Neverember became Open Lord, and the campaign places it after he found the vault. No vassal was ever named."
> — `campaign/setting/lore/vault-of-dragons.md:65`

**Campaign, arc-j Overview**
> "No one has come. Neverember's embezzlement was exposed, his lordship stripped, his ousting from Waterdeep made permanent and public. The vassals he might have named were never named. Aurinax has spent years alone in the dark beneath a mausoleum, watching from a distance as the man who bound him fell from every height he once held, waiting for an authorization that time has made increasingly unlikely to ever arrive — and increasingly uncertain, in the small ways a dragon allows himself to be uncertain, whether the oath he swore to Dagult Neverember still means anything, now that the man is only the Lord of Neverwinter and has lost the office that made the promise worth keeping."
> — `campaign/structure/arc-j-vault-of-dragons.md:17`

### A5. The vault and where he lives

**Adventure, vault description**
> "Built long ago by dwarves, the vault is warded against all forms of magical detection and intrusion. Its current protector is an adult gold dragon named {@creature Aurinax|WDH}, who is also the current wielder and guardian of the {@item dragonstaff of Ahghairon|WDH}, which has the power to prevent other dragons from entering the city. In exchange for the staff, {@creature Aurinax|WDH} promised to guard the gold until such time as Neverember or his appointed vassals removed it."
> — `sources/adventure-wdh.json:454`

**Adventure, Appendix B**
> "As it happens, no one has come to remove the treasure, and the faithful {@creature Aurinax|WDH} has remained in the vault. The vault is warded against scrying magic, and there's no one left in Waterdeep who knows about {@creature Aurinax|WDH} or the whereabouts of the dragonstaff."
> — `sources/adventure-wdh.json:31747`

**Adventure, Stone's vision (the vault and the dragon)**
> "At the end of an encounter chain, a character who is attuned to the {@item Stone of Golorr|WDH} can learn the location of the Vault of Dragons and what three keys are needed to open its doors. The artifact also reveals that an adult gold dragon named {@creature Aurinax|WDH} guards the vault."
> — `sources/adventure-wdh.json:13470`

**Adventure, vault entry**
> "Out of the dusty gloom steps an aged dwarf clutching a staff carved and painted to resemble a pair of entwined dragons-one red, one gold. Despite the dwarf's age, his eyes are steady and bright."
> — `sources/adventure-wdh.json:14747`

**Campaign, vault lore**
> "- **Who he is:** Aurinax is an adult gold dragon who lives in the vault as a stocky dwarf named Barok Clanghammer. Dragon Heist calls him male, and he stays in humanoid form until a fight starts because he cannot easily carry the dragonstaff of Ahghairon in dragon form. The staff and its hold on the dragonward are on **The Dragonward and Walking Statues**."
> — `campaign/setting/lore/vault-of-dragons.md:64`

**Alexandrian, PDF 20 printed p.137, read as image**: "The notes pertaining to the Melairkyn vault held by Kalain (see Part 5C) also reveal the necessary ritual." (Kalain's lockbox, see the Kalain note.)

### A6. The Alexandrian's own frame

**Alexandrian, PDF 20 printed p.139, read as image**: "You can run the main vault exactly as written. Personally, I found the back story of Aurinax and the dragonstaff of Aghairon to be a fairly convoluted bit of continuity at literally the last moments of the scenario." Then: "So when I run the campaign I'll simply be dropping a red dragon down there to end Dragon Heist!"

**Alexandrian, PDF 28 printed p.219, read as image**: "Aurinax and his relationship with Lord Neverember is not previously established in the campaign."

**Alexandrian, PDF 28 printed p.220, read as image**: "Gold dragons are Lawful Good and explaining why one is down here guarding stolen gold inevitably leads to some sort of weird, convoluted continuity that the players aren't going to care about at this point."

## B. Alignment, species, pronouns, stat block

**Pronouns (he/him)**
- Page: "*Adult gold dragon (disguised as \"Barok Clanghammer\"), lawful good, he/him*. Stat block: **Adult Gold Dragon**." (`19-aurinax.md:5`)
- Adventure: "is a male {@creature adult gold dragon}" (`sources/adventure-wdh.json:31745`)
- Wiki: "| sex            = Male" (wiki extract line 14)
- Vault lore: "Dragon Heist calls him male" (`campaign/setting/lore/vault-of-dragons.md:64`)
- Settled in the campaign, Session 51 (`campaign/setting/lore/vault-of-dragons.md:165`). Stale denials at E1 and E2.

**Alignment (lawful good)**
- Page: "lawful good" (`19-aurinax.md:5`)
- Wiki: "| alignment5e    = [[Lawful good]]" (wiki extract line 59)
- Alexandrian PDF 28, printed p.220 (read as image): "Gold dragons are Lawful Good"
- Adventure: no alignment word in the Aurinax lines read. The adventure calls him "the noble dragon" (`sources/adventure-wdh.json:14753`), and says "{@creature Aurinax|WDH} is patient, wise, merciful, and vigilant." (`sources/adventure-wdh.json:14751`)

**Species (adult gold dragon)**
- Page: "Adult gold dragon" (`19-aurinax.md:5`)
- Adventure: "an adult gold dragon named {@creature Aurinax|WDH}" (`sources/adventure-wdh.json:454`)
- Wiki: "race           = [[Gold dragon]]" (wiki extract line 15); age "Adult in 1492 DR" (line 18)

**Disguise**
- Adventure: "The dwarf, who calls himself Barok Clanghammer, is really the {@creature adult gold dragon} {@creature Aurinax|WDH} (see {@adventure appendix B|WDH|12}) in disguise." (`sources/adventure-wdh.json:14750`)

**Stat block**
- Page: "Stat block: **Adult Gold Dragon**." (`19-aurinax.md:5`)
- Wiki: "| challenge5e    = 17" (wiki extract line 60)
- Campaign: "Boss stat block needed: Aurinax (see boss-design notes below)." (`campaign/structure/arc-j-vault-of-dragons.md:328`). The Bestiary is not drafted. The page's Morale follows the adventure: "Aurinax attacks only in defense of himself, the dragonstaff, or the gold." (`19-aurinax.md:23`), matching `sources/adventure-wdh.json:14751`.

**Affiliation**
- Page: "**Affiliation:** Independent" (`19-aurinax.md:6`). No source names an affiliation.

## C. Sentences on the current page that narrate a quest-time event or a day-one conflict

Current page: `campaign/setting/notable-figures/independents-allies/19-aurinax.md`. Its sections are Gamemaster's Summary, Roleplaying Information, Character Information and Overview. It has no Background yet.

| # | Line | Sentence (exact) | Status | Where it already lives |
|---|---|---|---|---|
| 1 | L7 | "> - **Featured in:** **Fireball!**, **Xanathar's Lair**, **Cassalanter Villa**, **Kolat Towers**, **Vault of Dragons**" | List of quests. Routed | `campaign/quests/act-ii/fireball/ev-07-kalainsalley-tower.md:53` (the dragon clue); `campaign/structure/arc-f-xanathars-lair.md:274`; `campaign/structure/arc-g-cassalanter-villa.md:337`; `campaign/structure/arc-i-kolat-towers.md:259`; `campaign/structure/arc-j-vault-of-dragons.md:136` |
| 2 | L25 | "**Relationships.** Aurinax is the guardian of the Vault of Dragons (placed by Dagult Neverember), the wielder of the dragonstaff of Ahghairon, an old acquaintance of Hlam, and the final gatekeeper for the 500,000 gp resolution in **Vault of Dragons**." | Day-one except the last clause, which is the quest's resolution | Gatekeeper role: `campaign/setting/lore/vault-of-dragons.md:68` ("Scene 4 of **Vault of Dragons** gives four resolutions and picks none in advance.") |
| 3 | L29 | "\"Barok Clanghammer\" is a stocky, unremarkable dwarf who sits on a stone and says little — until negotiations begin and his patience proves more stubborn than any leverage brought against it." | Overview. "until negotiations begin" points at the quest's scene | `campaign/structure/arc-j-vault-of-dragons.md:136` (Scene 4) |
| 4 | L23 | "**Morale.** Aurinax attacks only in defense of himself, the dragonstaff, or the gold. Intimidation checks against him automatically fail; a failed charm attempt gives all subsequent Charisma checks disadvantage. He uses Legendary Resistance against charm effects and does not drop his disguise until combat begins." | Day-one rules text, from the published adventure | `sources/adventure-wdh.json:14751`, `:14754`, `:14755` |
| 5 | L21 | "To those who negotiate with him honestly, Aurinax is a gold dragon who has kept an oath to a man he respected for years and finds the absence of that man's authorized representatives both unfortunate and philosophically interesting." (second sentence of the Persona line) | Day-one | `campaign/setting/lore/vault-of-dragons.md:67` |
| 6 | L15 | "**Motivations.** Aurinax wants to keep his oath to Dagult Neverember, retain the dragonstaff of Ahghairon as his agreed payment, and see the gold legitimately transferred before he considers his duty discharged." | Day-one | `campaign/setting/lore/vault-of-dragons.md:67` |

### C2. Quest-time facts about Aurinax, routed (do not restate on the day-one page)

- **Fireball!, ev-07 (Kalain's Tower), lockbox list**: "**1. Neverember's crossed-out task list.** A page of notes in a cramped, efficient hand, most items struck through. One entry near the bottom is unfinished: *\"move the dragon to the Melairkyn ceremonial vault.\"* The entry was never struck out. Pays off in Vault of Dragons: the dragon is Aurinax." — `campaign/quests/act-ii/fireball/ev-07-kalainsalley-tower.md:53`
- **Alexandrian, Kalain's lockbox list (Act III markdown)**: "- A crossed-out task list that includes the entry *\"move the dragon to the Melairkyn ceremonial vault.\"*" — `sources/Act_III_Arc_D.md:595`. Also PDF 16 printed p.120 (read as image): "A list of otherwise banal, crossed out tasks includes \"move the dragon to the Melairkyn ceremonial vault.\""
- **Harpers, m06 finding**: "> - **The guardian.** The vault's guardian is a gold dragon called Aurinax. He is bound by an oath to Neverember's authority, and anyone with real authority can release him from it. Threats won't move him, and this finding is always given." — `campaign/quests/faction-events/harpers/m06-the-stones-other-master/ev-01-the-stones-other-master.md:319`. The same finding, spoken: "Sit. Nothing in it has moved. Ivara has two findings, and the first is about the vault. Its guardian is a gold dragon called Aurinax, bound by oath to Neverember's authority. A real release from that authority frees him, and a threat won't." (`ev-01-the-stones-other-master.md:334`)
- **Vault lore, the guardian**: "- **The guardian:** Dragon Heist offers a DC 18 Persuasion check or a fight. The campaign gives four paths. The Alexandrian suggests replacing Aurinax with a red dragon, and the campaign keeps the gold dragon." — `campaign/setting/lore/vault-of-dragons.md:103`. The four paths are at `campaign/setting/lore/vault-of-dragons.md:69` to `:72`.
- **Vault of Dragons, the approach**: "Aurinax has spent years alone in the dark beneath a mausoleum" — `campaign/structure/arc-j-vault-of-dragons.md:17` (a day-one state; see A4).
- **Kolat Towers, arrival**: "The party arrives at **Vault of Dragons** facing Aurinax without a third-party obstacle." — `campaign/structure/arc-i-kolat-towers.md:259`.
- **Vault confrontation (Stone's Reaction)**: "*The Stone's Reaction.* If the attuned holder is present for the confrontation, this is one of the moments Scene 1 flagged for the Stone's rare, brief interjections. A single unsettling aside — not dialogue, not explanation, just a flicker of something ancient registering something else ancient — is enough. Do not let it compete with Aurinax for the scene's attention." — `campaign/structure/arc-j-vault-of-dragons.md:174`. Quest-time (the confrontation).
- **Treasure, Scene 4 (structure doc)**: "*Treasure.* Choose two alcoves. One holds the full 500,000 gp, weighing 10,000 pounds combined. The other holds sixty-five gemstones worth 100 gp each — the last of Aurinax's food supply, and not something he surrenders willingly; they are his payment, same as the staff, for services he considers still owed until the moment his oath is formally discharged." — `campaign/structure/arc-j-vault-of-dragons.md:176`.

## D. Conflicts

**D1. Whom the oath binds (guide versus adventure and campaign)**
- `sources/SOURCE_GUIDE.md:494` (describing `20. The Vault.pdf`): "Aurinax the gold dragon: occupant and guardian, his relationship to the dragonstaff (is bound to guard the vault by the staff, but the binding is an oath to the dragonstaff's holder, not to Neverember personally — a morally interesting detail)"
- `sources/SOURCE_GUIDE.md:631` (describing `28. Addendum The Dragon of Dragon Heist.pdf`): "bound to the dragonstaff's holder, not to Neverember personally — the holder is now absent, leaving Aurinax in a liminal position"
- Adventure, higher ranked: "In exchange for the staff, {@creature Aurinax|WDH} promised to guard the gold until such time as Neverember or his appointed vassals removed it." (`sources/adventure-wdh.json:454`) and "He guards the gold for Lord Dagult Neverember" (`sources/adventure-wdh.json:14750`).
- PDF 20 and PDF 28, as read (printed pp.136 to 141 and 219 to 224), say nothing about the holder.
- Campaign, higher ranked: "Settled by the user (Session 51): Aurinax's hold. He guards the vault under an oath." (`campaign/setting/lore/vault-of-dragons.md:165`)
- Ruling: the guide's line is not borne out by the PDFs read, and it conflicts with the adventure and the campaign. The page follows the adventure and the campaign (Neverember). For the orchestrator to note.

**D2. Who knows where the staff is (campaign versus wiki)**
- Adventure: "there's no one left in Waterdeep who knows about {@creature Aurinax|WDH} or the whereabouts of the dragonstaff." (`sources/adventure-wdh.json:31747`)
- Campaign: "- **Aurinax:** Nobody left in Waterdeep knows he exists or where the dragonstaff is." (`campaign/setting/lore/vault-of-dragons.md:93`)
- Wiki (lower rank; a video-game story): "During [[Wintershield]] festivities, Aurinax's apprentice [[Chadwick (person)|Chadwick]] drunkenly revealed the location of the ''dragonstaff of Ahghairon'' to the [[Cult of the Dragon]]. He was promptly kidnapped as the Cult prepared to raid Aurinax's vault, but was rescued shortly after by a group of adventurers passing by." (wiki extract line 86, citing Idle Champions of the Forgotten Realms)
- Ruling: the adventure and the campaign agree; the wiki's story is a video-game addition and is not in the campaign. Do not carry it onto the page.

**D3. The seeding claim (campaign versus campaign files)**
- `campaign/structure/arc-j-vault-of-dragons.md:353`: "Note on source material: the Alexandrian's own \"Addendum: The Dragon of Dragon Heist\" recommends replacing Aurinax with a straightforward red dragon, on the grounds that his backstory is convoluted continuity to introduce at the very end of a campaign. That concern does not apply here — this remix has been seeding Aurinax's existence, the dragonstaff's significance, and Dagult Neverember's role in the Grand Game since **Finding Floon**."
- No Aurinax, dragonstaff or Ahghairon line in `campaign/quests/act-i/` (Grep of the folder). The Neverember lines there concern Renaer, for example `campaign/quests/act-i/finding-floon/ev-03-zhentarim-warehouse.md:103`: "The party cleared the Candle Lane warehouse, found Renaer Neverember alive in a back room, and learned that Floon was dragged through a sewer grate half a block east."

**D4. When the bargain was struck (adventure versus campaign)**
- Adventure: "When Dagult Neverember became the Open Lord of Waterdeep, he cut a deal with the dragon." (`sources/adventure-wdh.json:31746`)
- Campaign: "The published adventure says Neverember made the bargain when he became Open Lord. The campaign has him make it after he found the vault, and the second order is the one this page follows." (`campaign/setting/history/06-the-open-lords-fall.md:56`)
- Campaign, the discovery: "Undated, between the start of the tenure and 1489 DR: the embezzlement begins, Neverember acquires the Stone, Alethea Brandath dies, he finds the vault and stores the gold, he blinds the Stone and he binds Aurinax. The order is the Alexandrian author's, and no source dates any step." (`campaign/setting/history/06-the-open-lords-fall.md:131`)
- Alexandrian timeline, PDF 13 printed p.98 (read as image): the bullets on the vault and the Stone name no dragon. Aurinax is not named on pp.98 or 99.
- Ruling: the sources conflict on order. The campaign's order is the one the vault lore and history pages follow.

**D5. "Years" versus "decades"**
- `sources/SOURCE_GUIDE.md:630` (describing PDF 28): "Aurinax's history: decades guarding Neverember's vault, his growing doubt about the legitimacy of his oath, what it means for a good dragon to serve a corrupt politician's interests"
- Campaign: "Aurinax has waited alone beneath the mausoleum for years" (`campaign/setting/history/06-the-open-lords-fall.md:57`) and "Aurinax has spent years alone in the dark beneath a mausoleum" (`campaign/structure/arc-j-vault-of-dragons.md:17`)
- Campaign, pre-bargain: "had lived openly in Waterdeep for decades" (`campaign/structure/arc-j-vault-of-dragons.md:15`) refers to his time in the city before the bargain, not the vault.
- No source gives a count. The guide's word is not in the PDF text read.

**D6. The guide's dragonstaff entry**
- `sources/SOURCE_GUIDE.md:464` (describing `18. Golorr Artifacts.pdf`): "The dragonstaff of Ahghairon: in the vault, connected to Aurinax's service. Full mechanical description."
- PDF 18 printed pp.125 to 129 is five pages, all on the Stone of Golorr. None gives a staff description. Ruling: the guide's claim is wrong for this PDF. The adventure is the only text read with staff detail.

**D7. Red dragon (Alexandrian versus campaign)**
- Alexandrian: "So when I run the campaign I'll simply be dropping a red dragon down there to end Dragon Heist!" (PDF 20 printed p.139, read as image). PDF 28 printed p.220: "First, it shouldn't be a gold dragon." (read as image)
- Campaign: "The Alexandrian suggests replacing Aurinax with a red dragon, and the campaign keeps the gold dragon." (`campaign/setting/lore/vault-of-dragons.md:103`)
- Ruling: the campaign's choice, not a source conflict. Listed because the remix changes the source.

## E. Stale lines in other files (not edited)

- **E1.** `campaign/setting/lore/vault-of-dragons.md:173`: "- **Derived:** \"Dragon Heist calls him male\" for Aurinax comes from `adventure-wdh.json:31745`. His Notable Figures page gives no pronouns. The alignment and species line comes from its Gamemaster's Summary, and the page puts no name tag on him." Stale: `19-aurinax.md:5` gives "lawful good, he/him".
- **E2.** `campaign/setting/geography/dragonward-and-walking-statues.md:172`: "Aurinax's page gives no pronouns, so \"he\" comes from Dragon Heist, which calls him male (`adventure-wdh.json:31745`)." Stale, same reason.
- **E3.** `campaign/setting/lore/vault-of-dragons.md:165` cites "`19-aurinax.md:16`" for the oath. The oath line is now line 15 (Motivations). Line 16 is blank.
- **E4.** `campaign/structure/arc-j-vault-of-dragons.md:353` (D3) claims the seeding began at Finding Floon. Not supported by the Act I files searched.
- **E5.** `campaign/guides/gm-guide/design-notes-running-the-campaign.md:105`: "Aurinax is a gold dragon who swore an oath to Dagult Neverember and spent years in the dark beneath a mausoleum waiting for an authorization that grows less likely every month." Consistent with the page; listed because it says "years", against the guide's "decades" (D5).
- **E6.** `sources/SOURCE_GUIDE.md:464`, `:494`, `:630`, `:631`: descriptions of PDFs that do not match the PDF text read (D1, D5, D6).

## F. Gaps a Background needs

1. **Age and hatch.** No source gives his age beyond "Adult in 1492 DR" (wiki extract line 18). Nothing on when he hatched.
2. **How he came to Waterdeep and the Dragon Tower.** The adventure says Maaril "invited the dragon to stay with him in the city's Dragon Tower" (`sources/adventure-wdh.json:31745`). No date, no route.
3. **When he met Hlam.** "He and {@creature Aurinax|WDH} met each other many years ago, and they are on fair speaking terms." (`sources/adventure-wdh.json:14846`). No date, no place.
4. **The bargain's date and words.** See D4. No source gives the terms beyond "in exchange for the staff" and "guard the gold" (`sources/adventure-wdh.json:454`).
5. **The appointed vassals.** None named: "The vassals he might have named were never named." (`campaign/structure/arc-j-vault-of-dragons.md:17`)
6. **Maaril's fate.** "Maaril went mad and left Waterdeep" (`sources/adventure-wdh.json:31745`). Where Maaril went: no source.
7. **The gemstones.** "sixty-five 100 gp gemstones-all that remains of {@creature Aurinax|WDH}'s current food supply." (`sources/adventure-wdh.json:14762`). Who supplies his food: no source.
8. **Faith.** No source gives him a deity. Do not give him one. `campaign/setting/deities/bahamut.md:128` says "No file ties Aurinax to Bahamut", and `campaign/setting/deities/moradin.md:117` says "No file ties them".

## G. Inner-life hints in the sources (exact quotes)

- **Patience and the wait.** "{@creature Aurinax|WDH} is patient, wise, merciful, and vigilant." (`sources/adventure-wdh.json:14751`). "I have waited a very long time. I can wait through your anger, too." (`.claude/skills/character-voices/voices/independents-allies.md:368`)
- **Greed.** "Deep down, {@creature Aurinax|WDH} knows where the gold came from, but the dragon has allowed his greed and his agreement with Lord Neverember to cloud his moral judgment." (`sources/adventure-wdh.json:14753`). Wiki: "Although he understood that the gold he guarded had been obtained unfairly, he had let his greed cloud his judgement and agreed to guard the treasure." (wiki extract line 84)
- **Doubt about the oath.** "increasingly uncertain, in the small ways a dragon allows himself to be uncertain, whether the oath he swore to Dagult Neverember still means anything" (`campaign/structure/arc-j-vault-of-dragons.md:17`). "He is unsure what his oath to a former Open Lord is worth now that the office is gone." (`campaign/setting/history/06-the-open-lords-fall.md:57`)
- **Renaer.** "the dragon remembers meeting Renaer when he was but a child" (`sources/adventure-wdh.json:14752`). "The dragon knows nothing of the animosity between Renaer and his father." (same line)
- **Hlam.** "{@creature Aurinax|WDH} is fond of the monk" (`sources/adventure-wdh.json:14846`)
- **Food and the staff as payment.** "{@creature Aurinax|WDH} won't give up his gemstones or the {@item dragonstaff of Ahghairon|WDH} willingly, since they are his payment for guarding the gold." (`sources/adventure-wdh.json:14763`)
- **Maaril.** "Maaril, the archmage who last wielded the {@item dragonstaff of Ahghairon|WDH}, was {@creature Aurinax|WDH}'s friend" (`sources/adventure-wdh.json:31745`). Wiki: "He was good friends with [[Maaril|Maaril the Dragon Mage]]." (wiki extract line 79)
- **The Stone's vision.** "A golden dragon, aging so rapidly that scales shed from its skin." (PDF 18 printed p.129, read as image). A Stone image, not a fact about his life.
- **Motivations (verbatim on page; sources agree):** "keep his oath to Dagult Neverember, retain the dragonstaff of Ahghairon as his agreed payment, and see the gold legitimately transferred before he considers his duty discharged." The vault lore states the same as "His doubt" (`campaign/setting/lore/vault-of-dragons.md:67`).

## Cross-references (every other file where the topic appears, with its line)

- `campaign/guides/gm-guide/about-this-campaign.md:21`: "**Aurinax has four paths to resolution.** The adult gold dragon guarding the vault is not a mandatory fight. Oath-release, negotiation, legal argument, and combat are all live, weighted by what the party brings to the conversation."
- `campaign/guides/gm-guide/running-the-villains.md:32`: "**The Vault of Dragons** — 500,000 gold dragons, guarded by the adult gold dragon Aurinax under an oath, beneath the Brandath Mausoleum in the City of the Dead. The vault opens only when someone presents the complete Stone of Golorr, with all three Eyes restored, and speaks the command phrase the Stone reveals."
- `campaign/guides/gm-guide/design-notes-running-the-campaign.md:103`: "The original Aurinax is a guardian who blocks the vault. He's explicitly described as a combat encounter."
- `campaign/setting/history/01-ahghairons-gifts.md:68`: "- The dragonstaff of Ahghairon is the one known object that lets a dragon ignore the ward. Aurinax holds it."
- `campaign/setting/history/06-the-open-lords-fall.md:23`: "- During his tenure he embezzled 500,000 gp from the city and hid it in a dwarf-built vault beneath the Brandath Mausoleum. The vault's location is locked inside the Stone of Golorr. He blinded the Stone by removing its three Eyes, and he bound the gold dragon Aurinax to guard the vault."
- `campaign/setting/history/06-the-open-lords-fall.md:26`: "- At campaign start Neverember still wants the gold, and Aurinax is still bound to a man who no longer holds the office."
- `campaign/setting/notable-figures/independents-adversaries/01-dagult-neverember.md:25`: "**Relationships.** Dagult is the estranged father of Renaer Neverember, the man who bound Aurinax to guard the Vault of Dragons in exchange for the dragonstaff of Ahghairon, the disgraced former Open Lord whose fall from power set the Grand Game in motion, and the reason the Stone of Golorr was ever blinded in the first place."
- `campaign/setting/notable-figures/independents-allies/14-hlam.md:30`: "- **Aurinax:** An old acquaintance, the gold dragon bound in the Vault of Dragons. PCs negotiating with Aurinax in Hlam's presence gain advantage."
- `campaign/setting/lore/stone-of-golorr-and-the-eyes.md:80`: "- **At the vault:** After the Full Awakening the Stone has nothing left to reveal about the vault. It offers a few brief, unsettling asides at moments such as the vault doors opening, and they never compete with Aurinax for the scene."
- `campaign/setting/deities/bahamut.md:81`: "> - **Who qualifies:** A character who says at the vault that they follow Bahamut gets the advantage." (the same line cites `sources/adventure-wdh.json:14846`)
- `campaign/setting/deities/moradin.md:117`: "> - **Aurinax:** The wiki lists gold dragons among the creatures associated with Moradin (`wiki.txt:100`), and **Aurinax** is an adult gold dragon in the campaign (`campaign/setting/notable-figures/independents-allies/19-aurinax.md:6`). No file ties them, so the page names no link."
- `campaign/quests/act-ii/fireball/ev-07-kalainsalley-tower.md:53`: quoted in C2.
- `campaign/quests/faction-events/harpers/m06-the-stones-other-master/ev-01-the-stones-other-master.md:319`: quoted in C2.
- `campaign/structure/arc-j-vault-of-dragons.md:327`: "- **Notable Figures** — Existing profiles used directly: Aurinax, Renaer Neverember, Hlam, Sir Ambrose Everdawn, Laeral Silverhand, Mirt, Jalester Silvermane, Vajra Safahr, Savra Belabranta, Jarlaxle, Manshoon. New profile added: Dagult Neverember."
- `campaign/structure/arc-c-fireball.md:346`: "- `sources/16. Backtracking Dalakhar & Kalain.pdf` — Inn of the Dripping Dagger detail, Xanathar death mark, Kalain's letter and tower description, Lord Dagult's papers, animated painting mechanic."
- `sources/Act_III_Arc_D.md`: no Aurinax line (Grep, all lines).
- `sources/SOURCE_GUIDE.md:464`, `:494`, `:630`, `:631`: quoted in D.

## Not found

- Aurinax in Appendix B, C and D markdown (Grep, all three files).
- Aurinax in `sources/Act_III_Arc_D.md` (Grep, all lines).
- Aurinax in `campaign/quests/act-i/` (Grep). Quoted in D3.
- An alignment word for Aurinax in the adventure lines containing his name (Grep, all lines).
- A count of years in the vault in any source. Searched: the adventure, Act III, PDF 13, PDF 18, PDF 20, PDF 28, the wiki, and the campaign lore, history and structure files.
- A date for Maaril's madness, or a year for the Spellplague, in the files read.
- A full description of the dragonstaff in PDF 18 or the adventure's Appendix A (D6).

## Not readable

- `sources/Other remix files/*.docx`: none of the listed files names Aurinax. `SOURCE_GUIDE.md:695` lists "The Waterdavian's Guide to Waterdeep NPCs (my notes of a bunch of NPCs all in one place ...).docx" as a broad NPC reference that may cover him. It could not be opened.
- `sources/8. The Eyes of the Stone.pdf`: one page read (printed p.62, read as image). It says the Eyes are "currently held by the Cassalanters, Manshoon, and Xanathar". The rest was not read. It is not in the brief's PDF list.
