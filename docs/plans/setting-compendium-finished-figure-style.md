# Notable Figures: the Finished Style

Binding for the prose pass that turns each merged draft page into its finished form. The user approved it on Mirt's page, `campaign/pilots/02-mirt-ember-volo-pilot.md` (v4), and that pilot is the model. Drafting still follows `setting-compendium-pass6-brief.md`: a page is drafted with its sources first and converted afterward.

## Who is speaking

- **Volo writes the whole setting guide.** The infobox, the introduction, Background, Personality, Connections and Overview are his account. He is the author of the entry, so nothing of his is set apart as an aside or signed.
- **Elminster corrects him.** Where Volo is wrong, flattering or uninformed, a short signed correction follows the paragraph and gives the GM the truth.
- **The GM block below the rule is ours.** It is plain GM text with no narrator.

## Page order

1. `# Name`. No banner.
2. Infobox, five bullets: Occupation, Period, Affiliation, Ancestry, Known for. It gives the public answer. "Period" uses Ember's form, for example "(Unknown - Present)".
3. Introduction: one paragraph, reputation first, with one personal detail from Volo.
4. `## Background`: the draft's Background, retold as what Volo has heard.
5. `### Personality`: one paragraph from someone who has met the figure, or who says plainly that he has not.
6. `### Connections`: every bullet of the draft, bold name first, one to three sentences each.
7. `## Overview`: one or two sentences.
8. `---`
9. `> [!gamemaster]**Gamemaster's Summary**`, `## Roleplaying Information` with `### Voice`, `## Character Information`, `> [!gamemaster]**Secret**` and `> [!gamemaster]**Personal Goals**`. Resonance through Relationships and the Voice block move across unchanged.

Gone from the finished page: the "Structuring draft." banner, the name tag, `**Tone:**`, inline citations, `[design]` and `[research]` tags, Source References, Cross-References and Draft Notes. Facts tagged `[design]` or `[research]` stay as ordinary facts.

## Register

- Ember's plain encyclopedic prose comes first, with Volo's manner on top of it. Ember labels a person with a few adjectives, leads with reputation ("is considered", "was said to be"), admits thin sources and keeps paragraphs short.
- Volo marks hearsay as hearsay, gives a price or a rating where he has one, and undercuts himself in a parenthesis: about one per section and four on a long page. He may address the reader once.
- He knows only what a well-connected gossip could have learned by Ches 1, 1492 DR. He guesses, and he is sometimes wrong. He never states a secret as fact.
- The full voice is in `character-voices` (`voices/independents-allies.md`, "Volo's written voice" and "Elminster's corrections").

## Elminster's corrections

- Format: a blockquote in italics, then `> *~Elminster*` on its own line.
- As many as the page needs, up to four on a major figure and one or two on a minor one. A page where Volo has nothing wrong has none.
- Two to four sentences each. The correction says what is true, and it may include a secret, because these pages are for the GM.
- **Secrets he does not write.** Some secrets have a closed list of people who know them, and Elminster is not on it: the Cassalanters' pact and their cult, who Captain Zardoz Zord is, and where the Stone and the Eyes are. Those go in the Secret callout, and at most he says that somebody is hiding something.

## Length

| Role | Infobox to Overview |
|---|---|
| Major (heads of factions, villains, lieutenants, Trollskull neighbors) | 800 to 1,100 words |
| Mid | 500 to 700 words |
| Minor | 330 to 450 words, Ember's own length |

## Before a page is converted

1. Copy the draft to `docs/plans/setting-compendium-drafts/pass6/<folder>/<page>.md`, so that its sources and Draft Notes survive outside the finished page.
2. Move every open conflict in its Draft Notes that needs the user into the open rulings list.
3. Convert, run `voicecheck.py`, and check that every Connections bullet, every Background fact and every personal goal of the draft appears somewhere on the finished page.
