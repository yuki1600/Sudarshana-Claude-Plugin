# Playbooks: what to read for each kind of question

- Read the section for the question before the first tool call.
- Each area follows the stages of SKILL.md, "How to reason through any question": 1 promise, 2 complications, 3 kind,
  4 when, 5 deeper. Gather all of stage 1 for every question; a later stage never overrides an earlier one.
- The first answer covers stages 1 and 2 (and 4 for a "when"); offer 3 and 5 as the next step unless asked.
- Every reading still rests on the framework (SKILL.md): the lagna and its lord, the Moon, the strongest grahas, the dasa
  running.
- Houses are bhavas: from the lagna by the account's house system, and from the Moon too (for work, the Sun as well):
  `bhava_reading` with from.
- Every "4. When" row runs through references/timing.md, all its steps: the row names only the matter's own lords and saham.

Contents: Marriage · Career · Wealth · Children · Education · Health · Home, property, mother · Siblings · Father,
fortune, teachers · Foreign lands · Spiritual life · Disputes · When will it happen · The year ahead · A past event ·
Matching · Muhurta · Prasna · One graha, one yoga · The whole chart

## Marriage and partner

| | |
|---|---|
| Ask first | single, seeing someone, engaged, married, separated; whose chart (often a child's or sibling's). A known marriage is a fact, not a forecast |
| 1. Promise | the 7th (Bhava Bala, SAV); the 7th lord by the four factors; Venus; the darakaraka; for a woman's husband, Jupiter too; the Moon and the 7th from it; the D-9: its lagna and lord, the 7th lord's place in it, its 7th and lord, Venus's navamsa, vargottama; a dasa of these lords at a marriageable age |
| 2. Complications | grahas in and aspecting the 7th; the 7th lord or Venus combust, debilitated or in a dusthana; the 2nd (family life), 8th (the bond, in-laws) and 12th (the bed); combinations for more than one marriage or a troubled one (`yogas`; `knowledge_search` "second marriage", "spouse"); Kuja dosha with its cancellations. A dual 7th or 7th lord allows more than one bond: look for corroboration before saying so |
| 3. Kind | the spouse and the marriage: the 7th's sign kind (fixed: slow to begin, lasting; movable: met through travel or change) and element; its cusp's star; the 7th lord's, Venus's and the darakaraka's signs and stars; the D-9's 7th; the 5th for romance |
| 4. When | timing.md, with: the 7th lord, Venus, the darakaraka, grahas in the 7th, the lagna lord, the D-9's lagna lord; Vivaha saham; area Spouse & dharma. Status first |
| 5. Deeper | the spouse's own chart (`match_charts` for two); the D-9 in detail; the Upapada (the arudhas: `list_calculations`, then `run_calculation`) |
| Narrow | two or three pictures of the partner from the facts; ask which fits a person they know |
| Care | strains and periods that need care, never a divorce as fixed; a dosha with its cancellations |

## Career and work

| | |
|---|---|
| Ask first | studying, employed (in what), own business, or between jobs; what they are deciding. A student is read for fields, mid-career for direction and timing |
| 1. Promise | the 10th from the lagna, Moon and Sun (Bhava Bala, SAV); the 10th lord by the four factors; the karakas Sun, Mercury, Jupiter, Saturn; the amatyakaraka in the D-1, D-9 and D-10; the D-10: its lagna and lord, its 10th and lord, where the natal 10th lord falls; the dasa running and coming |
| 2. Complications | grahas in and aspecting the 10th; the 10th lord in a dusthana, combust or debilitated; the 6th (service, competition), 8th (breaks) and 12th (loss, work abroad) |
| 3. Kind | the field: the livelihood rule (below); the 10th's sign kind (movable: changes, travel, ventures; fixed: one field or institution; dual: two tracks, advising, teaching) and element; the 10th cusp's star (its lord's bhava is the channel) and its pada's navamsa lord. Employment or own business: the 6th and 10th, or the 7th and 3rd |
| 4. When | timing.md, with: the 10th lord, grahas in the 10th, the amatyakaraka, the D-10's lords; Karma saham; area Career |
| 5. Deeper | `kp`: the 10th cusp's sub lord and the houses it signifies (2, 6, 10, 11 a job; 7 business); the 2nd and 11th for earnings |
| Narrow | two or three fields with the facts behind each; ask which is closest |

**Livelihood** (Brihat Jataka 10.1; Phaladeepika 5.1-9):
1. Take the strongest of the lagna (Bhava Bala %), the Moon and the Sun (Shadbala %), and say which.
2. Find the 10th lord from it.
3. Find the navamsa sign that lord is in (`divisional_chart` 9, or its pada: signs-and-stars.md, table 3).
4. That sign's lord gives the kind of work:

| Navamsa lord | The classics (Phaladeepika 5.2-8) | Today's fields (usual reading) |
|---|---|---|
| Sun | fruit trees, wool, medicine, metals, service under a ruler | government, administration, medicine, metals, authority |
| Moon | water products, agriculture, cattle, clothes, pilgrimage | liquids, food, farming, hospitality, textiles, travel, care, the public |
| Mars | metals, fighting, cooking, land, gold, weapons, adventure | engineering, defence, police, surgery, property, fire and machines, sport |
| Mercury | poetry, scriptures, scribe and clerical work, astrology | writing, accounts, analysis, IT, trade, teaching, media |
| Jupiter | the learned, royal favour, the sastras, religious instruction, lending at interest | teaching, law, counselling, finance and banking, religion, advice to the powerful |
| Venus | women, cattle, music and dance, silver, scents, milk, ornaments, silks, poetry | arts, design, fashion, beauty, luxury goods, hospitality, entertainment |
| Saturn | physical labour, servants, roots and fruits, wood, sculpture, burdens | construction, mining, logistics, manufacturing, large organisations, service |

- A strong navamsa lord earns with ease, a weak one little.
- Own country or away: the 10th's sign with its own lord in or aspecting it, or the 10th lord's navamsa a fixed sign,
  means work in one's own country; otherwise away (Phaladeepika 5.9).
- Grahas in the 10th from the lagna or the Moon bring income through their people (Brihat Jataka 10.1): the Sun the
  father, the Moon the mother, Mars rivals, Mercury friends, Jupiter brothers, Venus the wife, Saturn servants.

## Wealth and money

| | |
|---|---|
| 1. Promise | the 2nd (savings, family wealth) and 11th (income) with their lords; the 5th and 9th (fortune), 10th (earnings); Jupiter; the dhana yogas in `yogas`; the D-2 by the account's hora variant; the Ashtakavarga rule: `ashtakavarga`, sav_by_sign_from_lagna, more bindus in the 11th sign than the 10th, fewer in the 12th than the 11th, more in the 1st than the 12th: wealth and comfort (BPHS 72.7-8; Phaladeepika 24.38) |
| 2. Complications | the 12th (spending) and 8th (debts, shared money); malefics on the 2nd and 11th; their lords in dusthanas |
| 3. Kind | the source: the 2nd and 11th's sign kinds (fixed: accumulates; movable: comes and goes), elements, cusps' stars and goods; the 8th for inheritance; Venus for comforts; the D-4 for fixed assets, the D-10 for earnings |
| 4. When | timing.md, with: the 2nd and 11th lords, the yoga's grahas; Artha and Labha sahams; areas Wealth, Gains |
| Care | no advice on what to buy or sell (sensitive-topics.md) |

## Children

| | |
|---|---|
| Steps | follow references/children.md, unasked: the marriage first, the partner's chart, then the stages |
| 1. Promise | the 5th and its lord; the 9th (5th from the 5th); Jupiter; the putrakaraka; the 5th from the Moon; the D-7 by the account's variant (name it): its lagna and lord, its 5th and lord |
| 2. Complications | malefics in or aspecting the 5th; the 5th lord or Jupiter weak or in a dusthana: delay or difficulty |
| 3. Kind | how many and which sex: reading-factors.md, "Whether, how many, which kind", and children.md |
| 4. When | timing.md, with: the 5th lord, Jupiter, the putrakaraka, the D-7's lords; Putra saham; area Children |
| Care | "most likely" for counts and sex; a doctor for fertility and health; the note |

## Education and learning

| | |
|---|---|
| Ask first | which streams they are choosing between |
| 1. Promise | the 4th (schooling), 5th (understanding), 9th (higher learning), 2nd (early learning, speech) with their lords; Mercury, Jupiter; the D-24 by the account's variant |
| 2. Complications | malefics on the 4th and 5th; Mercury or Jupiter weak: breaks or changes of course |
| 3. Kind | the subject: the 4th, 5th and 9th signs' elements; the 5th cusp's star; Mercury's and Jupiter's signs and stars |
| 4. When | timing.md, with: the 4th, 5th and 9th lords; Vidya saham; area Learning |

## Health

| | |
|---|---|
| Care first | body areas and complaints as tendencies, periods as ranges, a life span as its class and range of years (sensitive-topics.md). A doctor for anything real |
| 1. Promise (vitality) | the 1st and its lord; the Sun (vitality), the Moon (the mind); their strength; the D-27 (stamina) |
| 2. Complications | the 6th (illness), 8th (chronic, sudden) and 12th (hospital, sleep) and their lords; Mrityu bhaga (`chart_table` view mrityu); the lords of the 64th navamsa and 22nd drekkana (view malicious); the D-30 |
| 3. Kind | the body part: the sign on a troubled house, or of a troubled graha (signs-and-stars.md, table 2) |
| 4. When | timing.md, with: the 6th and 8th lords, marakas; Roga saham; Saturn or Rahu over the lagna or Moon, Sade Sati |

## Home, property, vehicles, mother

| | |
|---|---|
| 1. Promise | the 4th and its lord; the Moon (mother), Mars (land), Venus (vehicles); the D-4 (property), D-16 (vehicles), D-12 (parents) |
| 2. Complications | malefics in or aspecting the 4th; its lord in a dusthana |
| 3. Kind | a fixed 4th holds property; a movable one, moves of home |
| 4. When | timing.md, with: the 4th lord and karakas; area Home & property |

## Siblings

| | |
|---|---|
| Ask first | whether the user knows the person's siblings. A known fact beats any reading, and tests the birth time |
| 1. Promise | younger (3rd): the 3rd lord, Mars, the bhratrikaraka. A weak 3rd lord and a weak Mars (combust, debilitated, Mrita or Vriddha, in a dusthana) mean few or no younger siblings, even with grahas in the 3rd. Elder (11th): a strong 11th (Bhava Bala), a strong lord, a strong Jupiter and benefic aspects point to elder siblings, even when the house is empty. The D-3 by the account's variant |
| 2. Complications | Rahu, Saturn or Ketu in the 3rd give courage and drive but reduce younger siblings. A graha speaks for the houses it rules first: the 7th lord in the 3rd talks of marriage and effort before siblings |
| 3. Kind | sex, by weighing the male against the female grahas tied to that side in the D-1 and the D-3 alike (aspecting it, in it, its lord and, in the D-3, the natal lord's place too; Mars and the bhratrikaraka only when in, aspecting or ruling it, never by their own sex; Ketu male, Rahu female; Mercury and Saturn resolved in each chart on its own), every pointer listed before the verdict (reading-factors.md, step 5); how many only after stage 1, with Mars's bindus in the 3rd sign (`ashtakavarga`) as a cross-check, never deciding alone (reading-factors.md) |
| 4. When | timing.md, with: the 3rd and 11th lords, Mars, the bhratrikaraka; Bhratru saham; area Siblings |

The siblings rules are common Parashari practice; no verse has been checked.

## Father, fortune, teachers

| | |
|---|---|
| 1. Promise | the 9th (father, fortune, teachers) and its lord; the 10th (the father's standing); the Sun (father), Jupiter (teachers, fortune); the pitrikaraka under eight chara karakas; the D-12, D-9 |
| 2. Complications | malefics in or aspecting the 9th; the Sun or the 9th lord weak or in a dusthana |
| 4. When | timing.md, with: the 9th lord, the Sun; Pitru saham; area Parents |

## Foreign lands and travel

| | |
|---|---|
| 1. Promise | the 12th (living abroad), 9th (long journeys), 3rd (short ones), 4th (leaving home), 7th, with their lords; Rahu; the Moon for travel |
| 2. Complications | a strong fixed 4th holding the person home; the 12th lord weak |
| 3. Kind | movable and water signs on these houses or their lords favour going abroad; earning away by Phaladeepika 5.9 (Career); where: `astrocartography` |
| 4. When | timing.md, with: the 12th and 9th lords, Rahu; Paradesa saham |

## Spiritual life

| | |
|---|---|
| 1. Promise | the 12th, 9th, 5th and their lords; Ketu, Jupiter, Saturn; the atmakaraka, its navamsa sign (karakamsa) and the 12th from it; the D-20 |
| 3. Kind | the path: the karakamsa's sign and the grahas with it or aspecting it |

## Disputes, debts, rivals

| | |
|---|---|
| 1. Promise | the 6th (disputes, debts, rivals), 7th (open opponents), 8th, 12th and their lords; Mars, Saturn |
| 2. Complications | which side is stronger: the lagna and its lord against the 6th and 7th lords |
| 5. Deeper | `kp`, matter litigation (the account's KP settings say which houses give and deny) |
| Care | a lawyer for anything legal |

## When will it happen

- references/timing.md, every step: promise, dasa spans, the Tajaka years one by one, then transits for the months.

## The year ahead

- references/timing.md, "The year ahead".

## A past event ("when did …", "why did …")

- references/timing.md, "Past events and corrections".

## Matching

- `match_charts` (the girl's chart and the boy's: ask which is which).
- The kutas are a part, not the verdict. Also weigh each chart's 7th, D-9, Venus, Jupiter and darakaraka, and both
  dasas over the coming years.
- Doshas with their cancellations.

## Muhurta

- Ask: the activity, the place, the dates, whose chart.
- `find_muhurta` (with the chart, for tarabala and chandrabala), then `muhurta_day` for the chosen day, `panchanga` for
  its details.

## Prasna (a question's moment)

- `cast_chart` with no date (now, at the home place or the place given).
- Read its lagna and lord, the Moon, and the house of the matter; `cast_mode` prasna for the number methods.

## One graha, one yoga, "is it strong?"

- A graha: the four factors (reading-factors.md); Shadbala % of its need, avasthas, D-9, its aspects, its dispositor;
  what it rules and so carries; its periods' dates.
- A yoga: its grahas' rows; whether it is in force (strength, combustion, cancellation); when it gives (its grahas'
  periods).

## The whole chart

- The framework (SKILL.md), then: the lagna and its lord (the person), the Moon (the mind), the strongest themes, the
  present period.
- End by asking which area to go into.
