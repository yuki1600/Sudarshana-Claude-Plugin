# Playbooks: what to read for each kind of question

Read the section for the question asked. Each says what to ask first, what to read, which sign and star features
narrow it, how to time it, and the question that narrows it with the user. Every reading still rests on the lagna and
its lord, the Moon and the dasa running, and every answer leads with the reading, the values beside each point (SKILL.md, "How an answer looks").
Houses are bhavas: from the lagna by the account's house system, and from the Moon as well (for work, also from the
Sun) by its system for grahas: `bhava_reading` with from.

Contents: Career · Marriage · Wealth · Children · Education · Health · Home, property, mother · Siblings · Father,
fortune, teachers · Foreign lands · Spiritual life · Disputes, debts, rivals · When will it happen · The year ahead ·
A past event · Matching · Muhurta · Prasna · One graha, one yoga · The whole chart

## Career and work

- **Ask first**, unless the life facts or the question say: studying, employed (in what), own business, or between
  jobs; and what they are deciding. A student's chart is read for fields, a mid-career one for direction and timing.
- **Houses**: the 10th from the lagna, the Moon and the Sun. Then the 2nd (earnings), 6th (service, daily work,
  competition), 11th (gains), 7th (business, partners, clients), 3rd (own effort, skills of the hands, media).
- **Livelihood** (Brihat Jataka 10.1; Phaladeepika 5.1-9). Take the strongest of the lagna (its Bhava Bala %), the Moon
  and the Sun (their Shadbala %), and say which. Find the 10th lord from it, the navamsa sign that lord is in
  (`divisional_chart` 9, or its pada: signs-and-stars.md, table 3), and that sign's lord. Its nature is the kind of work:

  | Navamsa lord | The classics (Phaladeepika 5.2-8) | Today's fields (usual reading) |
  |---|---|---|
  | Sun | fruit trees, wool, medicine, metals, service under a ruler | government, administration, medicine, metals, authority |
  | Moon | water products, agriculture, cattle, clothes, pilgrimage | liquids, food, farming, hospitality, textiles, travel, care, the public |
  | Mars | metals, fighting, cooking, land, gold, weapons, adventure | engineering, defence, police, surgery, property, fire and machines, sport |
  | Mercury | poetry, scriptures, scribe and clerical work, astrology | writing, accounts, analysis, IT, trade, teaching, media |
  | Jupiter | the learned, royal favour, the sastras, religious instruction, lending at interest | teaching, law, counselling, finance and banking, religion, advice to the powerful |
  | Venus | women, cattle, music and dance, silver, scents, milk, ornaments, silks, poetry | arts, design, fashion, beauty, luxury goods, hospitality, entertainment |
  | Saturn | physical labour, servants, roots and fruits, wood, sculpture, burdens | labour-heavy and long-haul work: construction, mining, logistics, manufacturing, large organisations, service |

  A strong navamsa lord earns with ease, a weak one little. If the 10th's sign has its own lord in or aspecting it, or
  the 10th lord's navamsa is a fixed sign, the work is in one's own country; otherwise away (Phaladeepika 5.9).
- **Grahas in the 10th** from the lagna or the Moon bring income through their people (Brihat Jataka 10.1): the Sun the
  father, the Moon the mother, Mars rivals, Mercury friends, Jupiter brothers, Venus the wife, Saturn servants.
- **Karakas**: Sun, Mercury, Jupiter, Saturn (`bhava_reading` 10 lists them); the amatyakaraka (`positions`) in the
  D-1, D-9 and D-10.
- **Vargas**: D-10 (its lagna and lord; its 10th and lord; where the natal 10th lord and the amatyakaraka fall), D-9.
- **Signs and stars**: the 10th's sign kind (movable: changes, travel, ventures; fixed: one field or institution;
  dual: two tracks, advising, teaching) and element (the field); the 10th cusp's nakshatra (its lord's bhava is the
  channel; its trades), its pada's navamsa lord; the 10th lord's own sign and star.
- **KP, as a check**: `kp`: the 10th cusp's sub lord and the houses it signifies (2, 6, 10, 11 a job; 7 business),
  under the account's KP settings.
- **Timing**: periods of the 10th lord, grahas in the 10th, the amatyakaraka and the D-10's lords; Saturn and Jupiter
  on the 10th or its lord (`transits_ahead` area Self for the birth chart, area Career for the D-10).
- **Narrow**: name two or three fields with the facts behind each, and ask which is closest to what they do or are drawn
  to. Then: employment or own business (6th and 10th, or 7th and 3rd), and the role.

## Marriage and partner

- **Ask first**: single, seeing someone, engaged, married, separated; whose chart (often a child's or a sibling's).
- **Houses**: the 7th (the partner), 2nd (family life), 8th (the marriage's bonds and in-laws), 12th (the bed), 5th
  (romance); the same from the Moon.
- **Karakas**: Venus; for a woman's husband, Jupiter too; the darakaraka.
- **Vargas**: D-9: its lagna, its 7th and lord, Venus's and the 7th lord's navamsa, vargottama.
- **Signs and stars**: the 7th's sign kind and element and its cusp's star describe the partner and how the bond runs
  (a fixed 7th: slow to begin, lasting; movable: meeting through travel or change; dual: more than one serious bond is
  possible, so look for corroboration before saying so). The 7th lord's and Venus's sign, star and pada.
- **Timing**: periods of the 7th lord, Venus, the darakaraka, grahas in the 7th, the lagna lord and the D-9's lagna
  lord; the double transit on the 7th or its lord; Jupiter over Venus or the 7th lord; the Tajaka year (Muntha in the
  7th, the year lord, the marriage saham in `chart_table` view sahams).
- **Narrow**: for timing, the current status first. For description, two or three pictures of the partner from the
  facts; ask which fits a person they know, if any.
- **Care**: speak of strains and periods that need care, never of a divorce as fixed; a dosha comes with its
  cancellations.

## Wealth and money

- **Houses**: the 2nd (savings, family wealth), 11th (income, gains), 5th and 9th (fortune, speculation), 10th
  (earnings from work), 8th (inheritance, shared money), 12th (spending).
- **Karaka**: Jupiter; Venus for comforts.
- **Yogas**: the dhana yogas in `yogas`.
- **Ashtakavarga**, counted by sign from the lagna's, as the texts count it (`ashtakavarga`, sav_by_sign_from_lagna):
  more bindus in the 11th sign than the 10th, fewer in the 12th than the 11th and more in the 1st than the 12th: wealth
  and comfort (BPHS 72.7-8; Phaladeepika 24.38). The tool's SAV includes the lagna's row, as the app shows it (good
  from 32, weak under 29): compare signs with each other. An absolute classical threshold is for the SAV without it
  (subtract the Lagna row of its bav).
- **Vargas**: D-2, read by the account's hora variant (the Sun-hora and Moon-hora reading holds only for Parasara's
  hora); D-4 for fixed assets; D-10 for earnings.
- **Signs and stars**: the 2nd and 11th's sign kinds (fixed: accumulates; movable: comes and goes) and elements; their
  cusps' stars and goods.
- **Timing**: periods of the 2nd and 11th lords and of the yoga's grahas; Jupiter over the 2nd or 11th.
- **Care**: no advice on what to buy or sell; a financial adviser for that (sensitive-topics.md).

## Children

- **Follow references/children.md**: the marriage first (its range, checked with the user), the partner's chart, then
  the Tajaka years of the window one by one. Do these steps unasked.
- **Houses**: the 5th; the 9th (5th from the 5th).
- **Karakas**: Jupiter; the putrakaraka.
- **Vargas**: D-7, by the account's variant (name it: variants count the even signs differently).
- **Timing**: periods of the 5th lord, Jupiter, the putrakaraka; Jupiter over the 5th, its lord or natal Jupiter; the
  Tajaka year's children's saham.
- **Number and sex**: as "most likely" (children.md). For fertility and health, a doctor; end with the note.

## Education and learning

- **Houses**: the 4th (schooling), 5th (understanding), 9th (higher learning), 2nd (early learning, speech).
- **Karakas**: Mercury, Jupiter.
- **Vargas**: D-24, by the account's variant.
- **Signs and stars**: the 4th, 5th and 9th signs' elements and the 5th cusp's star; Mercury's and Jupiter's signs and
  stars suggest the subject.
- **Narrow**: ask which streams they are choosing between, then weigh those.

## Health

- **Care first**: body areas and kinds of complaint as tendencies, periods that need care as ranges, a life span as
  its class and range of years (sensitive-topics.md); never a date of death. A doctor for anything real.
- **Houses**: the 1st and its lord (body, vitality), 6th (illness), 8th (chronic, sudden), 12th (hospital, sleep); the
  Moon (the mind), the Sun (vitality).
- **Body**: the sign on a troubled house, or of a troubled graha, is the part of the body (signs-and-stars.md, table 2).
- **Vargas**: D-30 (misfortune), D-27 (stamina).
- **Special degrees**: Mrityu bhaga (`chart_table` view mrityu); the lords of the 64th navamsa and 22nd drekkana
  (view malicious).
- **Timing**: periods of the 6th and 8th lords and of marakas; Saturn or Rahu over the lagna or the Moon; Sade Sati.

## Home, property, vehicles, mother

- **Houses**: the 4th. **Karakas**: the Moon (mother), Mars (land), Venus (vehicles).
- **Vargas**: D-4 (property), D-16 (vehicles, comforts), D-12 (parents).
- **Signs and stars**: a fixed 4th holds property; a movable one, moves of home.
- **Timing**: periods of the 4th lord and karakas; Jupiter and Saturn on the 4th or its lord.

## Siblings

- **Houses**: the 3rd (younger), 11th (elder). **Karakas**: Mars; the bhratrikaraka. **Varga**: D-3, by the account's
  variant.

## Father, fortune, teachers

- **Houses**: the 9th (father, fortune, teachers), 10th (the father's standing). **Karakas**: the Sun (father),
  Jupiter (teachers, fortune); the pitrikaraka under eight chara karakas. **Vargas**: D-12, D-9.

## Foreign lands and travel

- **Houses**: the 12th (living abroad), 9th (long journeys), 3rd (short ones), 4th (leaving home), 7th.
- **Karakas**: Rahu; the Moon for travel.
- **Signs and stars**: movable and water signs on these houses or their lords favour going abroad; earning away from
  home by Phaladeepika 5.9 (Career).
- **Where**: `astrocartography`.

## Spiritual life

- **Houses**: the 12th, 9th, 5th. **Karakas**: Ketu, Jupiter, Saturn; the atmakaraka, its navamsa sign
  (karakamsa) and the 12th from it. **Varga**: D-20.

## Disputes, debts, rivals

- **Houses**: the 6th (disputes, debts, rivals), 7th (open opponents), 8th, 12th. **Karakas**: Mars, Saturn.
- **KP**: `kp`, matter litigation (the account's KP settings say which houses give and deny).
- **Care**: a lawyer for anything legal.

## When will it happen

- **Ask first** for near-term timing: the deciding context (engaged? applying? already in talks?).
- **Promise, period, trigger.** The natal chart and the matter's varga must promise it. The dasa lords connected to the
  matter bring it: lords of its house, grahas in or aspecting it, its karakas and chara karaka, the varga's lords; a
  dasa lord gives too the houses its star lord rules and occupies. Transits trigger it: Jupiter and Saturn both on the
  house or its lord (the double transit), Jupiter over the natal Moon, lagna or the matter's lord.
- **Windows**: where dasa, transit and the Tajaka year agree; about two months' margin either way; the strongest first.
- A graha in a head-rising sign tends to give its results early in its period, in a back-rising one late, in Pisces
  in the middle (BPHS 50.88).

## The year ahead

- `tajaka_year` (no year: the one running today). Name the year: its span, and the account's solar year (sidereal or
  tropical; the return moment, and so the year's chart, differ by hours between them).
- Read: the Muntha (sign, house from the year's lagna and from the natal lagna, its lord), the year lord (the
  strongest of the candidates), the Tajika yogas, the year chart's house and lord for each matter, its vargas
  (`divisional_chart` on the year's reference) and sahams (`chart_table` view sahams).
- The Mudda dasa: its list starts with its first period's own start, which is before the year begins (as a birth's
  first mahadasa starts before the birth); only the part inside the year counts.
- With it: the natal dasa running through the year (`dasa_at` at its start and middle), `transits_ahead` for one
  year. Sum up by area, with dates.

## A past event ("when did …", "why did …")

- It happened: don't forecast it. Ask for the date if not given. Find the dasa and transits of that time, and say which
  factors fit.
- A confirmed date tests the birth time: say whether the chart fits it, and what a small change of birth time would do.

## Matching

- `match_charts` (girl's chart and boy's: ask which is which). The kutas are a part, not the verdict: weigh too each
  chart's 7th, D-9, Venus, Jupiter and darakaraka, and both dasas over the coming years. Doshas with their
  cancellations.

## Muhurta

- Ask: the activity, the place, the dates, whose chart. `find_muhurta` (with the chart, for tarabala and
  chandrabala), then `muhurta_day` for the chosen day, `panchanga` for its details.

## Prasna (a question's moment)

- `cast_chart` with no date (now, at the home place or the place given). Read its lagna and lord, the Moon, and the
  house of the matter; `cast_mode` prasna for the number methods.

## One graha, one yoga, "is it strong?"

- Facts: the graha's row (SKILL.md), its aspects, its dispositor's condition. Reading: dignity and bhava, Shadbala % of
  its need, avasthas, D-9, what it rules and so what it carries; its period's dates. A yoga: its grahas' rows, whether
  the yoga is in force (strength, combustion, cancellation), and when it gives (its grahas' periods).

## The whole chart

- Facts: the lagna, its lord, the Moon and Sun, the strongest and weakest grahas by Shadbala %, the yogas, the dasa
  running. Reading: the lagna and its lord (the person), the Moon (the mind), the strongest themes, the present period.
  End by asking which area to go into.
