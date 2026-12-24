# Pass 6 research notes: Dagult Neverember

Page: `campaign/setting/notable-figures/independents-adversaries/01-dagult-neverember.md`
Brief: `docs/plans/setting-compendium-pass6-brief.md` (rulings 1 to 19; user rulings Session 53)
Ruling used: Ches 1, 1492 DR is day one. Anything the sources narrate after that is quest-time (section C).
Organization page: none for an independent. The Lords' Alliance page lists him as a member "at odds" (`campaign/setting/organizations/02-lords-alliance.md:97`). `campaign/setting/organizations/11-open-lords-watch.md` was not opened.
Factions Guide: none for him. `campaign/guides/factions/12-open-lords-watch.md` and `03-lords-alliance.md` mention him (see D11 and E2).
Villains page: none. `campaign/setting/villains/jarlaxle.md` also names him (listed at `organizations/02-lords-alliance.md:137`), not opened.
Voice profile: `.claude/skills/character-voices/voices/independents-adversaries.md` lines 7 to 21 ("### Dagult Neverember").
Model notes used for format: `docs/plans/setting-compendium-research-notes/pass6/trollskull-community/01-talisolvanar-fellbranch.md`

## Method and caveats

- Campaign files: Grep and Read. Quotes are copied from tool output. Line numbers are file lines.
- Published adventure: `sources/adventure-wdh.json`, quoted as the JSON string. JSON escapes are shown as plain quotes. `{@creature ...}` tags are left as written. Several matching lines were too long for Grep ("[Omitted long matching line]"); I re-read them with Read, using the line number as the offset.
- Alexandrian PDFs, opened with the Read tool as page images. This session has no `pdftotext`, so every PDF quote is a transcription and must be checked before it goes into prose.
  - `sources/13. Clues and Timelines.pdf`: printed p.98 is PDF page 2 and printed p.99 is PDF page 3 (printed = PDF page + 96). Quoted as "PDF 13, p.98".
  - `sources/19. The Brandath Crypts.pdf`: printed p.130 is PDF page 1 and printed p.131 is PDF page 2. Quoted as "PDF 19, p.131".
  - `sources/28. Addendum The Dragon of Dragon Heist.pdf`: printed p.219 is PDF page 1.
  - Not opened: PDFs 1, 8, 18, 20, 29 and 30.
- Alexandrian remix markdown: `sources/Act_III_Arc_D.md` (line numbers from Grep).
- Wiki: `/tmp/claude-0/s/646798645033/scratchpad/wiki/01-dagult-neverember.txt` (250 lines). Cited as "wiki extract line N". The page is very long. I took the life up to 1492 DR and read the later sections only for dates. Wiki reference tags (`<ref ...>`) are elided in the quotes and marked "(ref tags elided)". Wiki editions are named where the page names them.
- Wiki spelling: "Brandarth" (wiki lines 115 and 151). The adventure and the campaign use "Brandath".
- Not readable: `sources/Other remix files/Renaer Neverember Guide, his backstory and family secrets.docx` (`sources/SOURCE_GUIDE.md:693`) and `sources/Other remix files/The Waterdavian's Guide to Waterdeep NPCs (...).docx` (`sources/SOURCE_GUIDE.md:695`, a broad NPC reference). Both can hold Dagult material. They need extraction.
- `voicecheck.py` was not run. No file was edited except this notes file.

## Findings that change how the page is written

1. **The day-one whereabouts are Neverwinter.** Laeral's page says she believes the gold is in Neverwinter (`campaign/setting/notable-figures/city-officials/01-laeral-silverhand.md:24`). The adventure's Renaer entry calls him "the current Lord of Neverwinter" (`sources/adventure-wdh.json:32546`), and the Vault chapter says his appointed vassals are "none of whom are currently in Waterdeep" (`:14751`). The page's Persona already says "now Lord of Neverwinter", which fits.
2. **The vault's place is a campaign ruling, and the adventure has two places.** The campaign uses the Brandath Mausoleum only (`campaign/setting/lore/vault-of-dragons.md:30`). The adventure also puts the vault under an old tower in the Sea Ward (`adventure-wdh.json:6673`). See D4.
3. **The Stone's origin is not settled.** The adventure has Dagult hire a wizard to make the Stone and hide it in the Palace (`adventure-wdh.json:814`). PDF 13 p.98 has him discover it in Neverwinter. No campaign page rules on it. See D3.
4. **"Illuskan" and "Lawful Neutral" are campaign-only for species, and only the alignment is in the wiki.** The governance page gives both (`campaign/setting/governance-and-guilds/open-lord-and-masked-lords.md:48`). The wiki gives "Human" and "Lawful neutral" (wiki lines 17 and 62). See B.
5. **"Stat block: Noble" has no source.** The adventure gives no stat block for Dagult. The wiki gives class "Fighter" (wiki line 64). See B and D12.
6. **The Renaer estrangement has an adventure quote.** "My father and I haven't spoken in years." (`adventure-wdh.json:2121`). Use it over the campaign's "three years" outline (`campaign/setting/history/06-the-open-lords-fall.md:77`, an old outline the campaign marks as unsupported).
7. **The Alethea Brandath name is Alexandrian, not adventure.** The adventure never names her. The Alexandrian names her (PDF 19, p.131; `sources/Act_III_Arc_D.md:579`). The campaign has also added "Lord Anri" and a "simple tomb", which no file read supports (see D8).
8. **Secret callout candidate.** The three Eye placements are a hidden fact that changes play (campaign lore and PDF 13 p.98). The page has no Secret callout now. Ruling 19 allows one only where a hidden fact changes play, so the drafter decides.

---

## A. Background facts by theme

### A1. Origin and early life

**Wiki, Early Life (the birth date is wiki-only)**
> "Dagult Neverember was born into the noble Neverember family in the {{YearlinkName|1429}}. He grew up in Neverwinter, and even from a young age, he began to dream about creating a mercantile empire for himself. At some point he moved to Waterdeep and firmly established himself there, so much so that the people of Neverwinter did not see him as one of their own when he eventually returned."
> — wiki extract line 147 (ref tags elided)

**Wiki, infobox birth date**
> "| dob            = 1429"
> — wiki extract line 25

**Wiki, Waterdeep wealth (no date given)**
> "From Waterdeep, he achieved his goal of building a mercantile empire, and became obscenely rich and thus influential."
> — wiki extract line 149 (ref tags elided; the same paragraph names Mintarn and the White Sails company)

Adventure and campaign files give no birth year, upbringing or move to Waterdeep. See F1.

### A2. Waterdeep, the marriage and the tax

**Wiki, marriage (the wife's family is spelled "Brandarth" here)**
> "In Waterdeep, he married into the noble Brandarth family, adding his wife's broad property holdings and wealth to his own. She bore him a son, Renaer, before dying when the boy was still in his youth and leaving everything to him instead of to Dagult."
> — wiki extract line 151 (ref tags elided)

**Wiki, marriage motive**
> "His wife had been a member of the noble [[Brandarth]] family of Waterdeep. Dagult had married her for her money, but when she passed away, she left everything to Renaer instead, which contributed to Dagult's rocky relationship with his son."
> — wiki extract line 115 (ref tags elided). The same paragraph gives the will's rule on the halfling servants (see G).

**Adventure, the Brandath marriage**
> "The {@item Stone of Golorr|WDH} has revealed that the Vault of Dragons lies beneath the Brandath family mausoleum in the City of the Dead. The characters are unlikely to know it, but the Brandath family is an old one. Lord Dagult Neverember married into it for its wealth, and Lady Brandath gave birth to his son, Renaer. It's a dark irony that Neverember entrusted the location of his embezzled gold to his dead wife's family. {@creature Renaer Neverember|wdh} would be horrified but not surprised to learn the truth."
> — `sources/adventure-wdh.json:8358` (Renaer's mother is not named in the adventure)

**Adventure, the tax (first year of his reign)**
> "As established in the first year of the reign of the previous Open Lord, Dagult Neverember, Waterdeep collects a monthly tax from all who live within its official wards. The tax is 1 shard per person above the age of ten years, and is collected door-to-door by patrols of the City Guard on the last day of each month."
> — `sources/adventure-wdh.json:30643`

**Campaign, the tax and the start of his office**
> "- He set a monthly tax of one shard per person above the age of ten, collected door to door by the City Guard. The published adventure dates it to the first year of his reign and describes it as still in force. A person who pays one dragon receives a writ that exempts them for twelve months."
> — `campaign/setting/history/06-the-open-lords-fall.md:32`

**Wiki, office**
> "Neverember became the Open Lord of Waterdeep ''circa'' the {{YearlinkName|1467}}."
> — wiki extract line 153 (the rest of the paragraph covers his wealth and political acumen; the date is a wiki date)

**Alexandrian timeline, the start date and the Neverwinter claim (PDF 13, p.98)**
> "1467 DR: Lord Dagult Neverember, Open Lord of Waterdeep, proclaims himself ruler of Neverwinter and begins the New Neverwinter movement to rebuild the city."
> — PDF 13, p.98 (transcription)

**Adventure, the Kalain portrait (1475 DR)**
> "{@creature Kalain|wdh}, a famous Waterdavian painter, was commissioned to paint a portrait of Lord Dagult Neverember, then Waterdeep's Open Lord, in 1475 DR. Her meeting with Neverember marked the beginning of a torrid love affair that lasted over a year. One of the many gifts he lavished on her was an estate in the Sea Ward."
> — `sources/adventure-wdh.json:13256`

**Adventure, what he did to Kalain afterward**
> "Ultimately, Neverember used his influence to ruin {@creature Kalain|wdh} and divorce her from Waterdeep's high society. She was allowed to keep her home, but her works and her reputation were destroyed, slowly and methodically. {@creature Kalain|WDH}'s spirit was broken, leading to the onset of madness. Now she locks herself away, content to let time erode the last of her conscience. She always saw Dagult and Waterdeep as one and the same, and now they are both her mortal enemies."
> — `sources/adventure-wdh.json:13258`

### A3. Neverwinter

**Wiki, the rebuilding and the title (the wiki dates it 1468 DR; the Alexandrian has 1467)**
> "He started the "[[New Neverwinter]]" movement to rebuild the city, claiming himself to be the "Lord Protector of Neverwinter"."
> — wiki extract line 163 (ref tags elided; the same paragraph opens "In the {{YearlinkName|1468}}, Neverember turned his attention to the ruined city of Neverwinter")

**Adventure, the day of the vote**
> "Dagult was off rebuilding the city of Neverwinter when the other Lords of Waterdeep voted him out of office. He immediately made plans to retrieve the {@item Stone of Golorr|WDH} and smuggle his cache of dragons out of Waterdeep. His spies plucked the stone from the palace but were killed while trying to leave the city. The stone was stolen and passed from one hand to another like a common jewel until it wound up in the clutches of {@creature Xanathar|WDH}."
> — `sources/adventure-wdh.json:452`

**Campaign, the Lords' Alliance's view of the Lord Protector**
> "**Neverwinter and Dagult Neverember** (member, at odds): Neverwinter is one of the Alliance's named cities, and its Lord Protector is the former Open Lord whose hidden gold the Alliance wants back for the treasury (*Dragon Heist*, 5e; **Dagult Neverember**; Forgotten Realms Wiki, *Lords' Alliance*, citing the *Sword Coast Adventurer's Guide*, 5e)."
> — `campaign/setting/organizations/02-lords-alliance.md:97`

### A4. The embezzlement and the vault

**Adventure, the theft and the vault (the Dragon Heist background, in the Waterdeep section)**
> "In Waterdeep, a gold coin is called a dragon. Before he was ousted from his position as the Open Lord of Waterdeep, Dagult Neverember embezzled half a million dragons and hid them in a secret vault. As a security precaution, he arranged for all knowledge of the vault's location and defenses to be magically erased from his mind and the minds of his subordinates. The wizard who performed the procedure trapped this knowledge within an artifact called the {@item Stone of Golorr|WDH}. The wizard disappeared shortly thereafter, and Dagult hid the stone in the Palace of Waterdeep."
> — `sources/adventure-wdh.json:451`

**Adventure, the Adventure Background flowchart (the timeline steps, one per line)**
> "Lord Dagult Neverember embezzles half a million gold pieces and hides them in the Vault of Dragons."
> — `sources/adventure-wdh.json:806`
> "Dagult hires a wizard to create the Stone of Golorr, then hides the artifact in the Palace of Waterdeep."
> — `sources/adventure-wdh.json:814` (see D3)
> "Dagult leaves Waterdeep to rebuild Neverwinter and is ousted as Open Lord of Waterdeep."
> — `sources/adventure-wdh.json:822`

**Adventure, the vault's guard (the same passage as the Stone)**
> "Built long ago by dwarves, the vault is warded against all forms of magical detection and intrusion. Its current protector is an adult gold dragon named {@creature Aurinax|WDH}, who is also the current wielder and guardian of the {@item dragonstaff of Ahghairon|WDH}, which has the power to prevent other dragons from entering the city. In exchange for the staff, {@creature Aurinax|WDH} promised to guard the gold until such time as Neverember or his appointed vassals removed it."
> — `sources/adventure-wdh.json:454`

**Alexandrian, how he found the vault (PDF 19, p.131)**
> "When Lady Alethea Brandath died, however, her husband, Lord Neverember, discovered the existence of the vault while making preparations for her internment in the old mausoleum. Gaining access to the inner vault, he realized it would be a perfect place to store the money he was embezzling from the city."
> — PDF 19, p.131 (transcription)

**Alexandrian, the concealment (PDF 19, p.131)**
> "Once the money was safely ensconced, Neverember concealed the location of the vault using the *Stone of Golorr*. After blinding the *Stone*, he hid one of the Eyes in a crypt near his wife's. His logic was that no one knew where the Vault was located except him, so no one would look there."
> — PDF 19, p.131 (transcription; the italics are in the file)

**Alexandrian, the vault and the gold (PDF 13, p.98)**
> "Lord Neverember gains access to the old Melairkyn Vault beneath the Brandath Mausoleum. He begins storing the embezzled money (eventually totaling half a million gold dragons) in the Vault and uses the *Stone of Golorr* to hide its existence."
> — PDF 13, p.98 (transcription)

**Campaign, the vault's place (the mausoleum only)**
> "- **Where it lies:** Beneath the Brandath family mausoleum in the City of the Dead. Dragon Heist offers three other sites for the vault, depending on the villain. They are a theater called the Pink Flumph in the Castle Ward, and an old windmill and an old tower in the Sea Ward. The campaign uses the mausoleum only."
> — `campaign/setting/lore/vault-of-dragons.md:30`

**Campaign, the Lore Summary (day one, one bullet)**
> "- During his tenure he embezzled 500,000 gp from the city and hid it in a dwarf-built vault beneath the Brandath Mausoleum. The vault's location is locked inside the Stone of Golorr. He blinded the Stone by removing its three Eyes, and he bound the gold dragon Aurinax to guard the vault."
> — `campaign/setting/history/06-the-open-lords-fall.md:23`

**Campaign, the Eyes (the placements)**
> "- **Where Neverember put them:** He kept one with him in Neverwinter. He gave one to his son Renaer inside an ivory mourning locket made in honor of Renaer's mother, and Renaer never knew what it held. He hid one in the Brandath Crypts near Alethea Brandath's tomb."
> — `campaign/setting/lore/stone-of-golorr-and-the-eyes.md:34`

**Alexandrian, the Eye placements (PDF 13, p.98)**
> "As an additional security precaution, Lord Neverember blinds the *Stone of Golorr*. Leaving the Stone in Waterdeep Palace, he keeps one of the Eyes with him in Neverwinter, secretly gives one to his son (hidden inside a mourning locket), and hides the last within the Brandath Mausoleum."
> — PDF 13, p.98 (transcription)

**Campaign, the embezzlement is the Game's prize (day one)**
> "The Game running when the campaign opens is fixed on Neverember's Enigma, the 500,000 gold dragons that Dagult Neverember embezzled and hid, and four villain factions are competing for it. Other factions take part as well, the party among them."
> — `campaign/setting/the-grand-game/the-grand-game.md:16`

### A5. The Stone of Golorr

**Adventure, what the Stone is**
> "The {@item Stone of Golorr|WDH} is actually an aboleth transformed by magic. In this inanimate state, the aboleth can read the mind of any creature that attunes to the stone, as well as modify that creature's memory. A creature attuned to the stone can also extract information from the aboleth, including lore about Neverember's vault."
> — `sources/adventure-wdh.json:453`

**Alexandrian, where he found the Stone (PDF 13, p.98; see D3)**
> "Lord Neverember discovers the *Stone of Golorr* in Neverwinter."
> — PDF 13, p.98 (transcription)

**Alexandrian, the theft in the transition (PDF 13, p.98)**
> "In the confusion of the transition of power, Lord Neverember sends agents to retrieve the *Stone of Golorr* from the palace. As those agents leave the city, they are ambushed by Xanatharian agents who steal the *Stone*."
> — PDF 13, p.98 (transcription)

**Adventure, a second version of who took it (adventure-internal; see D15)**
> "Who actually stole the {@item Stone of Golorr|WDH}? The answer: a rock gnome named Dalakhar. After Lord Neverember used magic to discern the gemstone's location, he sent forth a succession of spies to infiltrate {@creature Xanathar|WDH}'s lair and obtain it. Dalakhar succeeded where many others before him had failed, but his success turns out to be short-lived."
> — `sources/adventure-wdh.json:474`

**Wiki, the 1492 retrieval attempt (the wiki gives the year but not the month)**
> "In the {{YearlinkName|1492}}, Neverember sent his spies, among them the rock gnome Dalakhar, to Waterdeep to retrieve the ''Stone of Golorr''. None of them succeeded, and the ''Stone'' instead fell into the hands of others."
> — wiki extract line 235 (the campaign's own date is `campaign/setting/history/06-the-open-lords-fall.md:120`, "Dalakhar's mission in 1492 DR")

### A6. Aurinax and the dragonstaff

**Adventure, the dragon's terms (Appendix B, Aurinax)**
> "When Dagult Neverember became the Open Lord of Waterdeep, he cut a deal with the dragon. Under its terms, {@creature Aurinax|WDH} could keep the {@item dragonstaff of Ahghairon|WDH} in exchange for guarding a vault beneath the city. When Neverember eventually removed the treasure from the vault, {@creature Aurinax|WDH} and the {@i dragonstaff} could return to the Dragon Tower."
> — `sources/adventure-wdh.json:31746` (the bargain's timing is in D6)

**Adventure, the dragon's wait (Appendix B, Aurinax)**
> "As it happens, no one has come to remove the treasure, and the faithful {@creature Aurinax|WDH} has remained in the vault. The vault is warded against scrying magic, and there's no one left in Waterdeep who knows about {@creature Aurinax|WDH} or the whereabouts of the dragonstaff."
> — `sources/adventure-wdh.json:31747`

**Adventure, whose order the dragon answers to (the Vault chapter)**
> "The only individuals authorized to remove the gold under {@creature Aurinax|WDH}'s watch are Dagult Neverember and his appointed vassals, none of whom are currently in Waterdeep."
> — `sources/adventure-wdh.json:14751`

**Alexandrian, a critique of the original (PDF 28, p.219)**
> "Aurinax and his relationship with Lord Neverember is not previously established in the campaign."
> — PDF 28, p.219 (transcription; this is the Alexandrian's complaint about the original, and the remix must establish the bond on the page)

**Campaign, the oath and its holder (day one)**
> "Aurinax wants to keep his oath to Dagult Neverember, retain the dragonstaff of Ahghairon as his agreed payment, and see the gold legitimately transferred before he considers his duty discharged."
> — `campaign/setting/notable-figures/independents-allies/19-aurinax.md:15`

### A7. The ouster (1489 DR) and the years after

**Campaign, the office since the vote**
> "Laeral Silverhand has held the office since the other Lords voted Dagult Neverember out a few years ago."
> — `campaign/setting/governance-and-guilds/open-lord-and-masked-lords.md:16`

**Campaign, the ouster and the Lords' vote**
> "- The Masked Lords voted Neverember out of office in 1489 DR, while he was in Neverwinter. The published adventure gives no date and says it happened \"a few years ago\"."
> — `campaign/setting/history/06-the-open-lords-fall.md:61`

**Alexandrian timeline, the date (PDF 13, p.98)**
> "1489 DR: Laeral Silverhand returns to Waterdeep and Lord Neverember is deposed."
> — PDF 13, p.98 (transcription)

**Alexandrian, the audit (PDF 13, p.99; not used by the campaign, see D5)**
> "Laeral Silverhand's auditors discover Lord Neverember's embezzlement. The news soon leaks."
> — PDF 13, p.99 (transcription)

**Adventure, the Open Lord's page (Laeral's Appendix B entry)**
> "A few years ago, Dagult Neverember was ousted as Open Lord of Waterdeep. Laeral reluctantly stepped into the vacancy at the request of the Masked Lords, and has served as Waterdeep's Open Lord ever since. Initially overwhelmed by the demands of the nobles and guildmasters, she has settled nicely into her new role. She uses her magic sparingly and relies on trusted advisors and deputies. As time allows, she likes to venture outside the Palace of Waterdeep in disguise, just to clear her head or check up on old friends (and enemies)."
> — `sources/adventure-wdh.json:32204`

**Campaign, the place he was when voted out**
> "Neverember stayed in Neverwinter, where he governs as its lord. The campaign pages call his removal an exile and call it public. The published adventure says only that he was ousted, and the wiki says the vote effectively exiled him."
> — `campaign/setting/history/06-the-open-lords-fall.md:63` (the "exile" wording is disputed; see D10)

**Campaign, Laeral's belief about the gold (day one)**
> "On Ches 1, 1492 DR she believes that the gold Neverember took lies in Neverwinter, and her agents are working to recover it there. She does not know that the Stone of Golorr has resurfaced in Waterdeep (**A City Watching Itself**)."
> — `campaign/setting/notable-figures/city-officials/01-laeral-silverhand.md:24`

**Campaign, Laeral's intelligence on the vault (day one)**
> "- **Laeral's intelligence:** Laeral believes the vault is in Neverwinter, and she does not know the Stone has resurfaced or that four villain factions are active. Her information comes largely from the Watch and from Jalester, and it runs about three moves behind the factions."
> — `campaign/setting/organizations/02-lords-alliance.md:115`

**Wiki, what the vote did (the wiki's version; see D10)**
> "The decision to depose Neverember from the Open Lordship occurred while he was in Neverwinter and effectively exiled him from Waterdeep,"
> — wiki extract line 213 (ref tags elided; the sentence continues into the Neverwinter refocus)

**Wiki, after the vote, Neverwinter (the wiki's version, dated 1489 DR onward; check the campaign's date rules)**
> "Blaming the nobles and guilds of Waterdeep for betraying him, he enacted high taxes and harsh regulations to constrain the Neverwintian nobility and abolish any Neverwintian guilds in an effort to stifle all political competition."
> — wiki extract line 216 (ref tags elided)

**Wiki, illness (after day one; do not use on a day-one page)**
> "For all of his power, Lord Neverember suddenly took ill in the late 1490s DR, causing him to slip into a vegetative state."
> — wiki extract line 242 (quest-era or later; the 1496 and 1501 dates on lines 239 and 248 are also after day one)

### A8. Where he is on Ches 1, 1492 DR

- Neverwinter: "the current Lord of Neverwinter" (`sources/adventure-wdh.json:32546`, quoted in A9); "Neverember stayed in Neverwinter, where he governs as its lord." (`campaign/setting/history/06-the-open-lords-fall.md:63`); "Laeral believes the vault is in Neverwinter" (`campaign/setting/organizations/02-lords-alliance.md:115`).
- Not in Waterdeep: "none of whom are currently in Waterdeep" (`sources/adventure-wdh.json:14751`).
- Neverwinter residence: "owned a "modest" villa in Neverwinter, from where he conducted much of his official business" (wiki extract line 96, ref tags elided).
- He still wants the gold: "Neverember still wants the gold back or, failing that, vindication. The vault's location was erased from his mind, so he cannot find it himself, and Aurinax will release the gold only to Neverember or his appointed vassals." (`campaign/setting/history/06-the-open-lords-fall.md:90`)

### A9. The son and the break

**Adventure, the estrangement (Renaer's Appendix B entry)**
> "Renaer is the estranged son of Dagult Neverember, the former Open Lord of Waterdeep and the current Lord of Neverwinter. Father and son detest one another, and Renaer is least happy when he finds himself forced to deal with some mess his father left behind. Qualities that both share include striking good looks, a love of drink, and a flair for diplomacy. What Renaer lacks is his father's belligerence, ill temper, and bad judgment."
> — `sources/adventure-wdh.json:32546`

**Adventure, Renaer's own words (Finding Floon)**
> "\"The Zhentarim thinks that my father embezzled a large amount of gold while he was Open Lord, and that he hid the dragons somewhere in the city. They think they can find it by using an artifact called the Stone of Golorr, which was in the hands of the Xanathar Guild until recently. Apparently, someone stole it. The Zhents thought I knew something about all of this, but I don't. My father and I haven't spoken in years.\""
> — `sources/adventure-wdh.json:2121`

**Adventure, Renaer's house (under his father's watch)**
> "Renaer lives off a sizable inheritance left to him by his mother. Approaching middle age, he has given up adventuring and settled down somewhat. As a Harper, he spends a lot of time defending Waterdavians against those who, like his father, would deprive them of their coin and rights. He owns Neverember House, a four-story residence in the Sea Ward. Renaer spends as little time there as possible, however, since it's constantly under surveillance by spies loyal to his father. His friends have an open invitation to use the house as they please, while Renaer spends most of his free time in taverns and festhalls."
> — `sources/adventure-wdh.json:32547`

**Adventure, the dragon's memory of Renaer (the Vault chapter)**
> "The characters can try to convince {@creature Aurinax|WDH} that they have come on Neverember's behalf. Since he has never met them before or heard Neverember mention them by name, {@creature Aurinax|WDH} is doubtful of their story."
> — `sources/adventure-wdh.json:14752` (first sentence; the passage continues: "Fooling the dragon requires each character within his line of sight to succeed on a Charisma (Deception) check contested by the dragon's Wisdom (Insight) check. If even one character loses the contest, {@creature Aurinax|WDH} senses that the group is lying to him. These checks are made with advantage if {@creature Renaer Neverember|wdh} is with the party, since the dragon remembers meeting Renaer when he was but a child and can easily imagine a scenario in which Dagult Neverember might use his son as his vassal. (The dragon knows nothing of the animosity between Renaer and his father.)")

**Alexandrian, the treant at the Brandath door (PDF 19, p.131)**
> "If Renaer Neverember (of Brandath blood) is present, the treant allows him and his companions to pass unmolested. It says to Renaer in passing, \"Your mother was a lovely person.\""
> — PDF 19, p.131 (transcription; the adventure's version is at `sources/adventure-wdh.json:8368`)

**Campaign, the Renaer page (his father's current post)**
> "**Relationships.** Renaer is the estranged son of Dagult Neverember (former Open Lord, current Lord of Neverwinter), the devoted friend of Floon Blagmaar, the closest living friend of Meloon Wardragon (whose changed behavior has him alarmed), a man who rescued Vajra Safahr from Khondar Naomal's agents and left the Blackstaff permanently in his debt, a Harper-adjacent ally of Mirt and Remi Haventree, and the leader of the Black Tears (his personal circle of trusted companions)."
> — `campaign/setting/notable-figures/independents-allies/02-renaer-neverember.md:25`

**Campaign, the inheritance (the history page's own note)**
> "- Renaer Neverember is Dagult's son by Lady Alethea Brandath. His mother died when Renaer was still in his youth and left her property to Renaer and nothing to Dagult (Forgotten Realms Wiki, Dagult Neverember and Renaer Neverember; Blackstaff Tower)."
> — `campaign/setting/history/06-the-open-lords-fall.md:73`

### A10. Lovers and the other women

**Wiki, the other affairs**
> "While Open Lord, Neverember had a lover in [[Kalain]], an eccentric [[half-elf]] painter. He had at least one other secret paramour, and also often flirted with and sent valuable gifts to [[Talanna Taenfeather]], although she apparently was not his lover. Even in old age, he was widely regarded as a desirable bachelor."
> — wiki extract line 117 (ref tags elided)

**Campaign, Kalain (day one, 1475 DR)**
> "- In 1475 DR he commissioned a portrait from the painter Kalain, and the two had an affair that lasted more than a year. He later used his influence to ruin her reputation and her work."
> — `campaign/setting/history/06-the-open-lords-fall.md:36`

### A11. Politics, rivals and the Alagondar claim

**Adventure, Jarlaxle's plan against him (Appendix B, Jarlaxle)**
> "Jarlaxle, the leader of Bregan D'aerthe, sees membership in the Lords' Alliance as his path to power beyond Luskan. As the secret lord of a city with an unsavory reputation, he has had a hard time getting a seat at the table with other cities of the North when it comes to trade and defense of the region. Thus, he plans to use the stolen gold to bargain with {@creature Laeral Silverhand|WDH} for inclusion in the alliance, and to oust Neverwinter and its lord Dagult Neverember-Jarlaxle's fiercest political opponent-from the group."
> — `sources/adventure-wdh.json:22941`

**Wiki, the lineage claim (a personal goal source; see F2 and G)**
> "Neverember was a member of the noble [[Neverember]] family, and claimed to be a descendant of [[Vers Never]], the supposed bastard son of [[Nasher Alagondar]] and brother to [[Bann Alagondar]], who served as Neverwinter's first kings. In order to cement his relations to the royal line, Neverember paid scribes to find or create books that gave legitimacy to his birthright, and to burn any books that cast doubts on it."
> — wiki extract line 111 (ref tags elided)

**Wiki, the lineage aim**
> "However, Neverember aimed to prove that he himself was a descendant of Neverwinter's former kings and thus a rightful king of Neverwinter."
> — wiki extract line 165 (ref tags elided)

**Wiki, Indrina's exposure (in the 1492 paragraph; the wiki gives no month)**
> "When [[Indrina Lamsensettle]], a noblewoman and actress, assembled genealogical information which proved that Neverember was not legitimately descended from Nasher Alagondar, she feared that he would seek to make her disappear. However, by this time he was confident enough in his position to casually dismiss her claim as lacking evidence."
> — wiki extract line 237 (ref tags elided; cites Vecna: Eve of Ruin)

**Adventure, a public voice in Waterdeep (Appendix D, the patron Embric)**
> "2. Ask for an introduction to Renaer Neverember. Embric was a vocal supporter of Lord Dagult and assumes Renaer shares his father's politics. He does not."
> — `sources/Appendix_D_-_Running_the_Tavern.md:1258`

---

## B. Alignment, species, pronouns, stat block

**Alignment**
- Summary: "> - *Illuskan human noble, lawful neutral, he/him*. Stat block: **Noble**." — `campaign/setting/notable-figures/independents-adversaries/01-dagult-neverember.md:5`
- Governance (the campaign's source for both species and alignment): "**Dagult Neverember** (Lawful Neutral, Illuskan Human, he/him) was Open Lord until the other Lords voted him out, and he is now Lord of Neverwinter. His history belongs to **The Open Lord's Fall**." — `campaign/setting/governance-and-guilds/open-lord-and-masked-lords.md:48`
- Wiki: "| alignment5e    = [[Lawful neutral]]" — wiki extract line 62
- Adventure: no alignment line for Dagult.

**Species**
- Summary: "Illuskan human" (`01-dagult-neverember.md:5`)
- Governance: "Illuskan Human" (`open-lord-and-masked-lords.md:48`)
- Wiki: "| race           = [[Human]]" — wiki extract line 17. The wiki does not say Illuskan.
- Adventure: no species line for Dagult. The adventure calls his son "an Illuskan human" (`sources/adventure-wdh.json:32555`, on Renaer's stat-block line).
- Treat "Illuskan" as campaign-only (see D13).

**Pronouns**
- Summary: "he/him" (`01-dagult-neverember.md:5`)
- Governance: "he/him" (`open-lord-and-masked-lords.md:48`)
- Wiki: "| sex            = Male" — wiki extract line 15
- Adventure: "Lord Dagult Neverember married into it for its wealth, and Lady Brandath gave birth to his son, Renaer." (`sources/adventure-wdh.json:8358`); the adventure's pronoun for him is "his" ("his appointed vassals", `sources/adventure-wdh.json:14751`). No conflict.

**Stat block**
- Summary: "Stat block: **Noble**." (`01-dagult-neverember.md:5`). No source in the campaign files or the adventure gives a Noble stat block for him. (The adventure gives Renaer a swashbuckler stat block at `sources/adventure-wdh.json:32555`.)
- Wiki: "| class5e        = [[Fighter]]" — wiki extract line 64; "| class4e        = {{class table|edition=4e|Soldier|7|}}" — wiki extract line 60; "| challenge5e    = " — wiki extract line 63 (blank).
- The page's Morale ("not a frontline combatant") has no source line. The wiki's "Neverember did not back down from a fight" (wiki extract line 90) points the other way on the duel, not on his tactics. Keep it as a judgment call.

---

## C. Sentences on the current page that narrate a quest-time event or a day-one conflict

Current page: `campaign/setting/notable-figures/independents-adversaries/01-dagult-neverember.md`. The page has no Background section yet. Its sections are Gamemaster's Summary, Roleplaying Information, Character Information and Overview.

| # | Line | Sentence (exact) | Status | Where the fact already lives |
|---|---|---|---|---|
| 1 | L7 | "> - **Featured in:** **Finding Floon**, **Trollskull Alley**, **Fireball!**, **Gralhund Villa**, **Faction Outposts**, **Cassalanter Villa**, **Vault of Dragons**, **The Stone's Other Master**, **Gralhund Villa (location)**, **Zhentarim Warehouse**, **Cassalanter Villa (location)**" | Quest and location list. Route under ruling 1. Every entry is quest-time or location-time | `campaign/quests/act-i/finding-floon/ev-03-zhentarim-warehouse.md`; `campaign/quests/act-i/trollskull-alley/overview.md`; `campaign/quests/act-ii/fireball/overview.md`; `campaign/quests/act-ii/gralhund-villa/ev-01-what-the-factions-say.md`; `campaign/structure/arc-e-faction-outposts.md` (Faction Outposts, structure doc); `campaign/structure/arc-g-cassalanter-villa.md`; `campaign/structure/arc-j-vault-of-dragons.md`; `campaign/quests/faction-events/harpers/m06-the-stones-other-master/ev-01-the-stones-other-master.md`; `campaign/locations/gralhund-villa/g11-oronds-study.md`; `campaign/locations/zhentarim-warehouse/area-overview.md`; `campaign/locations/cassalanter-villa/03-reading-room.md` |
| 2 | L11 | "**Resonance.** Dagult should inspire recognition before the party ever meets him — Renaer's stories will have shaped an impression already — then grudging respect for his genuine political competence, and finally discomfort at how easily his self-justification holds together under scrutiny." | Day-one register. "before the party ever meets him" is the GM's framing, not a quest event. Keep (ruling 3) | Renaer: `campaign/setting/notable-figures/independents-allies/02-renaer-neverember.md:25` |
| 3 | L21 | "**Persona.** To the world, Dagult is the disgraced former Open Lord of Waterdeep, now Lord of Neverwinter, a man attempting — with mixed success — to rehabilitate a reputation he insists was never as damning as his critics claim." | Day-one. Keep | A7, A8 |
| 4 | L23 | "**Morale.** Dagult is not a frontline combatant — he arrives at any confrontation with hired muscle and Watch loyalists rather than fighting personally, and he strongly prefers legal threat and political leverage over violence. If directly and publicly humiliated, however, he will not back down; losing face in front of witnesses costs him more than losing the argument itself." | Day-one as a habit. "Watch loyalists" matches a Vault of Dragons setup, so the drafter should keep it general | `campaign/guides/factions/12-open-lords-watch.md:141` (Vault of Dragons row: "Dagult Neverember arrives with Watch loyalists.") |
| 5 | L25 | "**Relationships.** Dagult is the estranged father of Renaer Neverember, the man who bound Aurinax to guard the Vault of Dragons in exchange for the dragonstaff of Ahghairon, the disgraced former Open Lord whose fall from power set the Grand Game in motion, and the reason the Stone of Golorr was ever blinded in the first place." | Day-one facts (the bargain, the blinding). "set the Grand Game in motion" is a framing claim, not a dated event. Keep with care | A4, A6; `campaign/setting/history/06-the-open-lords-fall.md:54` |
| 6 | L29 | "Dagult Neverember is the disgraced former Open Lord of Waterdeep who embezzled 500,000 gp from the city before his removal from office; the gold he hid is the prize every faction in the Grand Game is chasing, and he intends to reclaim it — or at least to ensure no one else profits cleanly from his theft." | Day-one (the Overview is a GM summary under ruling 19). "the prize every faction ... is chasing" matches `the-grand-game.md:16` | `campaign/setting/history/06-the-open-lords-fall.md:23`; `campaign/setting/the-grand-game/the-grand-game.md:16` |

**Roleplaying text (verbatim lines, checked)**
- L13 Emotions, L15 Motivations, L17 Inspirations: no quest-time clause. Motivations (L15): "Dagult wants his stolen gold back — or failing that, some measure of vindication that what he did was defensible — wants to repair, or at least stabilize, what is left of his relationship with Renaer, and wants to ensure the fortune he hid does not simply enrich whichever faction gets to it first." Day-one.

**Voice profile, quest-time clauses (`.claude/skills/character-voices/voices/independents-adversaries.md`, lines 10 to 21)**
- Line 19 Greeting: "*Greeting:* "You've been handling matters that concern me. Sit down. Let's discuss what you think you know."" — **quest-time flavour**. "handling matters that concern me" presumes the party is already investigating him. Drafter's call whether to restate it as a day-one greeting.
- Line 13 Swearing: "Rare and ice-cold, when his control slips ("That treacherous little shit of a gnome."), then immediately smoothed over." — **possible quest-time reference**. "that treacherous ... gnome" could mean Dalakhar, whose death is a quest event (PDF 13, p.99: "Dalakhar is killed by the Gralhund Nimblewright."). The profile does not name him. Flag for the orchestrator; the line may be left as a general insult.
- Line 20 Business: "That reserve was held for the city's protection, and I intend to see it protected, with or without your cooperation." — day-one. Keep.
- Line 21 Under pressure: "You think history will side with you? History sides with whoever writes it. I intend to." — day-one. Keep.

---

## D. Conflicts

**D1. Start year (no conflict in the body, but three dates)**
- Campaign: "Dagult Neverember was Open Lord of Waterdeep from about 1467 DR to about 1489 DR, some 21 to 22 years." (`campaign/setting/history/06-the-open-lords-fall.md:22`)
- Alexandrian: "1467 DR: Lord Dagult Neverember, Open Lord of Waterdeep, proclaims himself ruler of Neverwinter ..." (PDF 13, p.98)
- Adventure: "in 1475 DR" for the portrait (`sources/adventure-wdh.json:13256`). The adventure gives no start year.
- Higher ranked: the campaign page (`history/06:16`) keeps "about 1467" and says the adventure only confirms 1475. Use "about 1467 DR" with the 1475 portrait.

**D2. Neverwinter at the vote**
- Adventure: "Dagult was off rebuilding the city of Neverwinter when the other Lords of Waterdeep voted him out of office." (`sources/adventure-wdh.json:452`)
- Alexandrian: "proclaims himself ruler of Neverwinter" in 1467 DR (PDF 13, p.98).
- Wiki: "claiming himself to be the "Lord Protector of Neverwinter"" (wiki extract line 163) while he was still Open Lord.
- Campaign: "Neverember stayed in Neverwinter, where he governs as its lord." (`history/06:63`)
- Higher ranked: the campaign (`history/06:147` notes the conflict and sides with the adventure's "off rebuilding"). The page's "now Lord of Neverwinter" is consistent with all four.

**D3. Where the Stone was made and hidden**
- Adventure: "Dagult hires a wizard to create the Stone of Golorr, then hides the artifact in the Palace of Waterdeep." (`sources/adventure-wdh.json:814`); "The wizard who performed the procedure trapped this knowledge within an artifact called the {@item Stone of Golorr|WDH}." (`:451`)
- Alexandrian: "Lord Neverember discovers the *Stone of Golorr* in Neverwinter." (PDF 13, p.98)
- Campaign: no ruling. `campaign/setting/history/06-the-open-lords-fall.md:152` records the conflict: "The Alexandrian has Neverember find it in Neverwinter and a Netherese arcanist make it centuries ago (`Act_III_Arc_E.md` line 849)." That Act III line was not opened for this note.
- Higher ranked: none ruled. The campaign outranks both the adventure and the Alexandrian, but it does not decide this point, so the orchestrator decides.

**D4. Where the vault is**
- Campaign: "The campaign uses the mausoleum only." (`campaign/setting/lore/vault-of-dragons.md:30`)
- Adventure: "The {@item Stone of Golorr|WDH} has revealed that the Vault of Dragons lies beneath the Brandath family mausoleum in the City of the Dead." (`sources/adventure-wdh.json:8358`)
- Adventure, the other site: "Any character who becomes attuned to the {@item Stone of Golorr|WDH} learns that the Vault of Dragons is hidden under an old tower in the Sea Ward (encounter 7, \"Old Tower\")." (`sources/adventure-wdh.json:6673`)
- Alexandrian: "The vault in which Lord Neverember hid his stolen wealth was, in fact, constructed by the Melairkyn dwarves thousands of years ago and, today, lies beneath the Brandath family crypts." (PDF 19, p.130)
- Higher ranked: the campaign (`vault-of-dragons.md:30`). The Old Tower is the adventure's alternative, which the campaign drops.

**D5. Who found the embezzlement**
- Alexandrian: "Laeral Silverhand's auditors discover Lord Neverember's embezzlement. The news soon leaks." (PDF 13, p.99)
- Campaign: `history/06:149` says the old outline had the Masked Lords investigating, and that "the Alexandrian author has Laeral's auditors find the embezzlement after she took office, so the investigation claim is unsupported."
- Adventure: no line names who found it. It says only that he was "voted ... out of office" (`:452`).
- Higher ranked: the campaign's history page, which records the Alexandrian finding and drops the outline's claim.

**D6. When Aurinax's bargain was made**
- Adventure: "When Dagult Neverember became the Open Lord of Waterdeep, he cut a deal with the dragon." (`sources/adventure-wdh.json:31746`)
- Campaign: "The published adventure says Neverember made the bargain when he became Open Lord. The campaign has him make it after he found the vault, and the second order is the one this page follows." (`campaign/setting/history/06-the-open-lords-fall.md:56`)
- Higher ranked: the campaign (`history/06:56`).

**D7. The wife's family name**
- Adventure: "Brandath" (`sources/adventure-wdh.json:8358`)
- Alexandrian: "Brandath" (PDF 19, p.131)
- Wiki: "Brandarth" (wiki extract line 115, line 151)
- Campaign: "Brandath" (`campaign/setting/lore/vault-of-dragons.md:33`)
- Higher ranked: the campaign and the adventure agree on "Brandath". The wiki's spelling is a variant.

**D8. Alethea's burial, and "Lord Anri"**
- Campaign, lore: "While arranging her burial, Neverember took over the oldest family mausoleum, moved the remains of Lord Anri to a new crypt nearby and buried Alethea in his place." (`campaign/setting/lore/vault-of-dragons.md:33`). The same line attributes the story to "Dragon Heist": "Dragon Heist says Neverember married into the old Brandath family for its wealth, and Lady Alethea Brandath bore his son Renaer. Alethea asked for a simple tomb among her ancestors."
- Adventure: no line names Alethea, Anri or a "simple tomb". A Grep of `sources/adventure-wdh.json` for "Anri", "simple tomb" and "interment" returned no match on those words. The "tomb" matches are unrelated (Xanathar's tombs and the City of the Dead).
- Alexandrian: "When Lady Alethea Brandath died, however, her husband, Lord Neverember, discovered the existence of the vault while making preparations for her internment in the old mausoleum." (PDF 19, p.131). Pages 130 and 131 do not mention Anri or a simple tomb.
- Campaign, history: "He moved the remains of Lord Anri out of the oldest family mausoleum and buried her there, and he found the passage the Brandaths had forgotten." (`campaign/setting/history/06-the-open-lords-fall.md:51`), with no source on that line.
- Higher ranked: PDF 19 p.131 for the burial. "Lord Anri" and "simple tomb" have no source in any file read. The vault lore's "Dragon Heist says" attribution is wrong (see E3).

**D9. Renaer's estrangement**
- Adventure: "My father and I haven't spoken in years." (`sources/adventure-wdh.json:2121`); "Father and son detest one another" (`:32546`).
- Campaign outline (old): "has spent three years working to separate his name from his father's" (`history/06:77`, marked `[research]`).
- Higher ranked: the adventure. The three-year figure is an old-outline claim the campaign already marks as unsupported.

**D10. "Exile" or "voted out"**
- Adventure: "Dagult was off rebuilding the city of Neverwinter when the other Lords of Waterdeep voted him out of office." (`sources/adventure-wdh.json:452`)
- Campaign governance: "The only recorded removal is Dagult Neverember, whom the other Lords voted out while he was in Neverwinter." (`campaign/setting/governance-and-guilds/open-lord-and-masked-lords.md:31`)
- Campaign Arc J: "exile to Neverwinter made permanent and public" (`campaign/structure/arc-j-vault-of-dragons.md:17`, per the history page's Draft Notes at `history/06:148`).
- Higher ranked: the campaign's governance page. The "exile" wording is in a structure doc (lower rank), and the history page keeps "exile" for the campaign's wording (see E1).

**D11. Where the gold lies**
- Laeral's belief: "On Ches 1, 1492 DR she believes that the gold Neverember took lies in Neverwinter" (`campaign/setting/notable-figures/city-officials/01-laeral-silverhand.md:24`)
- Factions Guide, unqualified: "Neverember's gold lies in Neverwinter. Jalester's field reports and the Watch's contacts placed it there." (`campaign/guides/factions/12-open-lords-watch.md:25`)
- Campaign, the truth: "Beneath the Brandath family mausoleum in the City of the Dead." (`campaign/setting/lore/vault-of-dragons.md:30`)
- Higher ranked: the Laeral page and the vault lore. The Factions Guide line states a belief as a fact (see E2).

**D12. Dagult's stat block**
- Summary: "Stat block: **Noble**." (`01-dagult-neverember.md:5`)
- Wiki: "| class5e        = [[Fighter]]" (wiki extract line 64)
- Adventure: no Dagult stat block.
- Higher ranked: none. The campaign's "Noble" has no source. The wiki is the only class statement.

**D13. Species: Illuskan or human**
- Campaign: "Illuskan Human" (`open-lord-and-masked-lords.md:48`)
- Wiki: "| race           = [[Human]]" (wiki extract line 17). The wiki says nothing about Illuskan for him.
- Adventure: silent for Dagult.
- Higher ranked: the campaign (`open-lord-and-masked-lords.md:48`) for the species call. Mark "Illuskan" as campaign-only on the drafter's list.

**D14. Alignment**
- Campaign: "Lawful Neutral" (`open-lord-and-masked-lords.md:48`).
- Wiki: "| alignment5e    = [[Lawful neutral]]" (wiki extract line 62).
- No conflict. Both agree.

**D15. Who took the Stone from the palace (adventure-internal)**
- Adventure, the Vault background: "His spies plucked the stone from the palace but were killed while trying to leave the city." (`sources/adventure-wdh.json:452`)
- Adventure, the Xanathar chapter: "After Lord Neverember used magic to discern the gemstone's location, he sent forth a succession of spies to infiltrate {@creature Xanathar|WDH}'s lair and obtain it." (`sources/adventure-wdh.json:474`)
- Alexandrian: "As those agents leave the city, they are ambushed by Xanatharian agents who steal the *Stone*." (PDF 13, p.98)
- Higher ranked: none ruled. The two adventure passages disagree with each other. Orchestrator's call.

---

## E. Stale lines in other files (not edited) and routed quest references

**E1. Bad citations in `campaign/setting/history/06-the-open-lords-fall.md`**
- Line 98: "`campaign/setting/history.md`, the Era 6 block (lines 51-56)". The history hub is now a folder (`campaign/setting/history/00-the-history.md`). The citation is stale.
- Line 148: "`guides/factions/03-lords-alliance.md` line 7 ("Lord Neverember's exile") say exile." The file's line 7 reads: "The Lords' Alliance wants the 500,000 gold pieces returned to Waterdeep's city treasury. In Laeral Silverhand's framing, the gold was taxed from Waterdhavian citizens and merchants, and Lord Neverember's ouster doesn't change who owns it. She will see it recovered and properly disbursed, and she will credit those who made the recovery possible, but she won't bend institutional procedure to do it." The word "exile" is not on that line. The citation is stale.
- Line 51: "He moved the remains of Lord Anri out of the oldest family mausoleum and buried her there" has no source (see D8).

**E2. Factions Guide: flat statement of the gold's place**
- `campaign/guides/factions/12-open-lords-watch.md:25`: "- Neverember's gold lies in Neverwinter. Jalester's field reports and the Watch's contacts placed it there."
- It matches the Laeral page only if read as the Watch's belief. The line is stated as fact. Lower-ranked file. See D11.

**E3. Vault-of-dragons lore: the "Dragon Heist says" attribution**
- `campaign/setting/lore/vault-of-dragons.md:33` attributes the Alethea burial story to "Dragon Heist". No adventure line carries it (see D8).

**E4. Sea Ward gazetteer (derived Neverember House)**
- `campaign/gazetteer/waterdeep/sea-ward.md:250`: "The Neverember House entry and the 'Sea Ward townhouse' in **The Neighbors** are treated as one house." The adventure's "Neverember House" (`sources/adventure-wdh.json:32547`) is the same residence, which the gazetteer's "derived" note records.

**E5. Routed quest references (quest-time facts, cross-references only; not restated on the page)**
- Victoro disguised as Dagult: "Armed with the {@item Stone of Golorr|WDH} and the keys to unlock the Vault of Dragons, {@creature Victoro Cassalanter|WDH} enters the vault, uses a {@spell disguise self} spell to appear as Lord Dagult Neverember, and tricks {@creature Aurinax|WDH} the gold dragon into relinquishing the gold." (`sources/adventure-wdh.json:22896`). Quest-time (Vault of Dragons; the adventure's version, not the campaign's).
- The Cassalanter search for the cache: "While Victoro hunts for Dagult Neverember's lost cache of gold, Ammalia makes plans to host a {@condition poisoned} feast in celebration of Founders' Day." (`sources/adventure-wdh.json:31716`). Quest-time (Cassalanter Villa).
- Kalain's lockbox letter: "- An unsigned letter written to Neverember four years ago: *\"The last of the three Eyes has been secured.\"*" (`sources/Act_III_Arc_D.md:598`). Found in Fireball! (quest-time; the letter's date is pre-campaign).
- Dalakhar's 1492 mission and Ches 20 theft: `campaign/setting/history/06-the-open-lords-fall.md:120` and `:162` (routed to The Players Arrive).
- The locket: `campaign/setting/history/06-the-open-lords-fall.md:87`: "Manshoon's cell took Renaer's locket from him the night before the campaign opens, during **Finding Floon**, and pried it open at the Candle Lane warehouse." The locket's placement is pre-campaign; its handover is a Finding Floon event. The page should not say how the locket was taken. See `campaign/quests/act-i/finding-floon/ev-03-zhentarim-warehouse.md`.

---

## F. Gaps a Background needs that no source gives

For each gap: what the sources say, and what the drafter must stay consistent with. Invented material carries `[design]` and is listed in the Draft Notes.

1. **Birth date and age on Ches 1.** The wiki gives 1429 (wiki extract line 25 and line 147). No campaign file gives an age. A 1492 DR age (63) would be the drafter's arithmetic and should carry `[research]`.
2. **His parents and early family.** Wiki: "He grew up in Neverwinter" (line 147). No source names his parents. Wiki line 111 gives his claimed Alagondar descent.
3. **How he made his first fortune.** Wiki line 149 gives Mintarn and White Sails, and line 147 gives "he began to dream about creating a mercantile empire for himself." No campaign page uses these.
4. **Marriage date and the Brandath wife.** The wife is "Alethea Brandath" in the Alexandrian (PDF 19, p.131) and the campaign. The adventure does not name her, and the wiki gives no first name (line 115: "Brandarth"). The marriage date is in no file. `campaign/setting/history/06-the-open-lords-fall.md:144` says: "The date of Alethea's death, the dates of each step between the embezzlement and the blinding of the Stone, and when the Stone reached Xanathar are all undated in every source."
5. **Renaer's birth year and his age when his mother died.** `campaign/setting/history/06-the-open-lords-fall.md:144` continues: "The Alexandrian order has Neverember find the vault while arranging her interment, which puts her death inside his tenure, and no source gives Renaer's age at the time."
6. **The vault's build history and "Lord Anri".** Not in any file read (see D8).
7. **What Dagult was like as a father.** The adventure's Renaer entry gives "Father and son detest one another" (`:32546`). The wiki gives pride in "his son's actions and good heart" (wiki extract line 113) and the will (wiki line 115). No source gives a childhood scene.
8. **Where he lives on Ches 1.** Neverwinter (see A8). The Neverwinter residence is "a "modest" villa" in the wiki (wiki extract line 96). The adventure gives no address.
9. **Faith.** No source gives a deity. Do not give him one.
10. **His health and age in 1492 DR.** The wiki's illness is "late 1490s DR" (wiki extract line 242), after day one. Do not use it.
11. **Appearance.** Wiki line 70: "Neverember was tall, broad-shouldered, and strikingly good-looking" (ref tags elided). The "pumpkin-brown" hair is from Lost Crown of Neverwinter (wiki extract line 70, ref tags elided). The campaign has no physical description.
12. **His money on Ches 1.** Wiki line 218: "At some point, his seemingly bottomless pockets had begun to run dry" (ref tags elided). The campaign's day-one state is "still wants the gold" (`history/06:90`). Use the campaign.
13. **Who serves him now.** Wiki line 143 names Sabine, Soman Galt, Drijm Stoneaxe and others. None of them is in the campaign files for Ches 1. Do not name them without a Notable Figure page (ruling 19 bars new named figures without a source).
14. **Dalakhar, the spy.** A named employee of his, dead on Ches 22 (PDF 13 p.99). Day-one employment is sourced (`campaign/setting/notable-figures/independents-allies/06-dalakhar.md:6`: "Affiliation: Agent of Dagult Neverember"). The death is quest-time.

---

## G. Inner-life hints in the sources (exact quotes)

These are the sourced hints a Background or the personal goals may use. They must not be contradicted.

- **Pride in his son.** "Even so, Neverember was said to have shown a certain pride in his son's actions and good heart, even calling him a "hero" at one point." — wiki extract line 113 (ref tags elided)
- **The dragon's view of the son.** "(The dragon knows nothing of the animosity between Renaer and his father.)" — `sources/adventure-wdh.json:14752`
- **Legitimacy and the throne.** "In order to cement his relations to the royal line, Neverember paid scribes to find or create books that gave legitimacy to his birthright, and to burn any books that cast doubts on it." — wiki extract line 111 (ref tags elided). "However, Neverember aimed to prove that he himself was a descendant of Neverwinter's former kings and thus a rightful king of Neverwinter." — wiki extract line 165 (ref tags elided).
- **The city as an ambition.** "His ambition was for the city to surpass Waterdeep in grandeur." — wiki extract line 103 (ref tags elided; the same paragraph says "He was also highly motivated to maintain his grip on power")
- **A fear of the Spellplague.** "He had a morbid fascination with the effects of the Spellplague, which included a healthy fear of its dangers." — wiki extract line 88 (ref tags elided)
- **Drink.** "Neverember was rarely seen without a stiff drink in hand." — wiki extract line 86 (ref tags elided)
- **Not a man who backs down.** "Neverember did not back down from a fight, and would hurl taunts at his opponents in combat." — wiki extract line 90 (ref tags elided)
- **His wife's will and his servants.** "Her will also stipulated that Dagult was not allowed to fire the halfling servants at his manor, whom Dagult vocally disliked for "sneaking" around the house. Most of his abuse was heaped on his halfling butler, Madrak." — wiki extract line 115 (ref tags elided)
- **Kalain's view.** "She always saw Dagult and Waterdeep as one and the same, and now they are both her mortal enemies." — `sources/adventure-wdh.json:13258`
- **Kalain's memory of him (pre-campaign, but written as quest-era testimony; use with care).** "During their final days together, Lord Neverember was obsessed with something he called a "Melairkyn ceremonial vault." He talked about it constantly." — `sources/Act_III_Arc_D.md:589`
- **The treant's welcome to the mother's line.** "Your mother was a lovely person." — PDF 19, p.131 (transcription); `sources/adventure-wdh.json:8368`
- **Public voice.** "Embric was a vocal supporter of Lord Dagult and assumes Renaer shares his father's politics. He does not." — `sources/Appendix_D_-_Running_the_Tavern.md:1258`
- **Self-justification (the page's own Persona, keep verbatim).** "Deep down, he is afraid history will remember him as nothing but a thief, and Renaer's estrangement feels like proof that the fear is already coming true." — `campaign/setting/notable-figures/independents-adversaries/01-dagult-neverember.md:21`
- **Voice, as written.** "He calls the gold "my reserve" and never "stolen"." — `.claude/skills/character-voices/voices/independents-adversaries.md:12`. "Anxiety about his legacy leaks as questions about how people talk about him." — same file, line 14.
- **Personal goals already in the page (Motivations, keep verbatim).** "Dagult wants his stolen gold back — or failing that, some measure of vindication that what he did was defensible — wants to repair, or at least stabilize, what is left of his relationship with Renaer, and wants to ensure the fortune he hid does not simply enrich whichever faction gets to it first." — `01-dagult-neverember.md:15`
