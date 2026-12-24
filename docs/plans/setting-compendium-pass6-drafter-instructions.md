# Pass 6: Drafter Instructions

Binding for every `prose-drafter` agent drafting a Pass 6 page. Read `setting-compendium-pass6-brief.md` first (scope, target shape, rulings), then this file, then the approved pilot page `campaign/setting/notable-figures/xanathars-guild/06-ott-steeltoes.md` and two merged pages of the same shape, `xanathars-guild/09-grinda-garloth.md` and `xanathars-guild/11-gorath.md`. Voice comes from `ember-voice`, `ember-setting-style` and `ttrpg-sourcebook-style`. Load `character-voices` for the figure's group when a page quotes speech or describes how the figure talks.

## Inputs

- The target file (path in your task): its old text moves into the new shape.
- The figure's voice profile in `.claude/skills/character-voices/voices/<group>.md` (brief ruling 16).
- Your research note in `docs/plans/setting-compendium-research-notes/pass6/<folder>/<page>.md`, the faction's organization page, the Villains page where one exists, the Factions Guide page and the quest events named in the summary. The notes are Haiku output and a few quotes are misplaced: open the cited file and line before you use a name, date, alignment or pronoun.

## Work order

1. Read the brief's "Target shape" and compare the pilot page with the old page. List what the old page lacks (name tag, Personality, Connections, Tone, Source References, Draft Notes) before you write.
2. Move text first, then add. Roleplaying Information and Character Information keep their wording except for retargets, the rulings in the brief and the removal of quest-time lines. Diff your result against the old page and check that every other sentence survived.
3. Draft the name tag, Background, Personality and Connections from the old Persona, Relationships and Overview and from the notes. Each new claim takes a source or `[research]`.
3a. Background (brief ruling 15): move an existing history verbatim, expand a thin one from the bundles, adventure files, Alexandrian PDFs and wiki, tag any inference `[research]`, and report what was moved and what was added. Day-one history only.
3b. Voice (brief ruling 16): copy the figure's profile into `### Voice` under Roleplaying Information, restate any quest-time clause as a day-one fact, and report each change so the main session can update the skill's profile to match. If no profile exists, draft one in the same format and say so.
3c. Backstory and personal goals (brief ruling 17): after the sourced history, give the figure a life of their own and close the Background with a `**Personal goals.**` paragraph (one to three wants that belong to the person, not the faction or the quest). Invent where the sources are silent, tag each invented sentence `[design]`, list them in Draft Notes under a `Design:` bullet, and keep within the limits in ruling 17 (no contradiction of a source, no secret or quest outcome changed, no new named Notable Figure).
3d. Background subject (brief ruling 18): in every Background paragraph the person is the grammatical subject, and a reader never wonders whether a sentence is about the person or about the faction, household or company. Faction facts belong on the organization page; the Background gives at most one short sentence on what the group means for this person. Recast "the family keeps...", "the household...", "the company..." into what the person did, saw, wanted or was told. Rank, duties and post are person facts and stay.
4. Write the Overview last (brief ruling 19): a short GM summary of two to four sentences, 21 words or fewer each, with no punchline closer. It is GM text, so it may state a secret allegiance, a hidden role or a plan. The Secret callout stays for facts a GM should find at a glance.
5. Fill Source References with files and lines for campaign sources, and with the page title and edition for wiki sources. Fill Draft Notes with Research, Conflicts, Settled and Routed to quests.

## Page specifics

- **Quest-time lines:** arrests, missions, captures, rescues, deaths and "once the party" wording are restated as day-one facts or routed. The pages most affected are Davil, Tashlyn, Yagra, Skeemo and Senna Vael (`doom-raiders`), Chirada and Hurv Taldred (`gralhunds`), Yalah (`01-yalah-gralhund.md:21`) and Bonnie (`04-bonnie.md:6` and `:25`).
- **User rulings (Session 53):** read "User rulings" in the brief. Ott is free and tends Sylgar on day one and is kidnapped during the campaign; Yalah's Stone has both branches; Hrabbaz can die or stand down depending on the confrontation and is alive on day one; Bonnie and Nessa Vayle keep their own labels, and Zelifarn has no Bregan D'aerthe affiliation. Hrabbaz's species is still open: list it under Conflicts.
- **Villain figures** (Xanathar, Manshoon, the Cassalanters, Jarlaxle): the Villains page owns phases, goals and relationships. Link to it and do not copy it.
- **Zardoz Zord:** J.B. Nevercott and Captain Zardoz Zord are two figures in any public Overview.
- **Tags:** wiki-only lines carry `[research: wiki only]` and cite the wiki page and edition as the Ott page does ("edition not tagged" where the wiki prints none). A bridging inference is small and carries `[research]`. Each invented sentence carries `[design]`. Where a wiki claim conflicts with the campaign, follow the campaign and list the conflict.
- **Alexandrian PDF quotes** in the notes were transcribed from page images. Use the facts, and do not quote them in the body.
- **Other figures' pronouns.** Every other figure your page mentions keeps the pronouns in their own page's Summary, so open that page before you write "he" or "she" about anyone. Fala Lefaliir is they/them.
- **Bold names** must match the H1 of an existing page. Check the target file.
- **Conflicts:** follow the page-specific calls in your task and decide nothing beyond them. Record each conflict in Draft Notes with both `file:line`. A conflict only the user can settle goes first in the Conflicts bullet.

## Voice

Plain, procedural GM text: one instruction per sentence, bullets for procedures. No punchlines, fragment stacks, tricolons, "not X but Y", epigrams or noir subtext. Merge short fragments into full sentences (target 4% of sentences at seven words or fewer). Contractions are allowed where a person would say them ("he doesn't", "she's"). Never hang one on a name or a noun ("Davil's a sun elf", "the drow's since become", "the two've shared"): `voicecheck.py` does not count contractions, and those read as mistakes. Keep the body free of source talk, because sources live in Source References and Draft Notes. Never write "no source records...", "no file says..." or "the adventure calls him..." in the page text: leave the gap out, or fill it with a small `[research]` or `[design]` line, and list it in Draft Notes. Do not write the word "tapestry". Quoted character dialogue is exempt from the W-codes. "Xanathar's Guild", Xanathar is "it", "GM", bold cross-references only, no `.md` links.

## What to return

The report format in the brief. Do not commit. Say that `voicecheck.py` was not run. The main session runs it, runs the stale-word grep and the cross-reference check, then merges your page.

Keep the final reply under 40 lines: the file written; each changed sentence in the verbatim blocks and in `### Voice` (before and after, one line each); the `[design]` themes in one line each; conflicts by name with `file:line`; other stale files by `path:line`; and the statement that `voicecheck.py` was not run. Do not paste page text, because the page is the deliverable.
