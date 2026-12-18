# Worked examples

How answers look: the reading first, the values beside each point, the note, then the chart details.
- The chart is a made-up birth (15 January 1990, 10:30, Chennai) cast under one account's settings.
- Every value is what the tools gave for it.
- The examples show the form, not an answer for anyone: a real answer takes every value from the tools, for the chart
  asked about, under that account's settings.

## Example 1: a broad question: candidates, then a narrowing question

> I'm 36 and work as a software engineer. What kind of work really suits me?

Tools: `open_chart` (the overview, with its Settings line), `bhava_reading` 10, `graha_details` (the 10th lord and the
grahas in the 10th), `strengths`, `ashtakavarga`, `divisional_chart` 9 and 10, `positions`, `dasa_at`.

**Answer.** Work that pairs analysis with judgment: finding what is wrong and why, then advising or deciding. Three
directions fit the chart; which is closest to you?

**Why**

| Factor | Effect | Values |
|---|---|---|
| Your career house, the 10th, has more than the strength it needs | helps | Bhava Bala 135%, the chart's strongest |
| The classical rule for livelihood, read from the Sun and the Moon, runs through Jupiter: teaching, advising, law, finance | helps | Sun 132%, the strongest start; 10th lord Venus in the Pisces navamsa, lord Jupiter |
| Read from the rising sign, it runs through Saturn: steady, structured work in large organisations. The Sun leads, narrowly | mixed | lagna 130%; 10th lord Jupiter in the Capricorn navamsa, lord Saturn |
| The 10th begins in Mula, the "root" star: getting to the bottom of things. Its ruler Ketu sits in the 6th (problems, service): work through solving problems | helps | 7°06′ Sagittarius, Mula 3; Ketu in the 6th |
| That quarter of Mula is Mercury's (analysis, words, computing). Mercury sits in the 10th and is exalted in the navamsa (D-9), the chart of inner strength | helps | Mula 3 → Gemini; Mercury exalted in D-9 |
| Mars, drive and technical skill, sits in its own sign in the 10th, where it is strongest by direction, and rules earnings (2nd) and fortune (9th). It is your atmakaraka (the planet of the self): building, taking charge | helps | Shadbala 127%, own sign, 4 bindus |
| Sagittarius on the 10th is dual (two tracks, or a change midway) and fiery (direction, teaching) | mixed | dual, fire |
| Jupiter, the 10th's ruler, has the strength to act but is uneasy: a great enemy's sign, retrograde, debilitated in the navamsa. Recognition comes slowly | mixed | Shadbala 122%, retrograde, debilitated in D-9 |

**Candidates**
1. Analysis and diagnosis: data, research, testing, security, health technology (Mula, Ketu in the 6th, Mercury).
2. Building and leading technical work: engineering, systems, infrastructure, leading engineers (Mars in the 10th).
3. Advising and teaching: architecture and mentoring, training, law or finance with technology (Jupiter).

**Timing.** The Saturn sub-period (to 2029-02-06) belongs to your amatyakaraka (the planet of career, by degree):
career questions are live now, and the choices made in it last.

**How sure.** The kind of work: fairly sure (several factors agree). Which of the three: needs your answer.

> Which of the three is closest to what you do now, or keep being drawn to? And are you employed, or thinking of your
> own work?

*This is an astrological reading based on the classical texts. It isn't scientific and may or may not come true; don't base
medical, financial or legal decisions on it.*

**Chart details.** The made-up chart, 15 Jan 1990, 10:30, Chennai. Settings: sidereal zodiac, Pushya-paksha ayanamsa
(22°34′58″); bhavas Sripati, the lagna at the middle of the 1st; true nodes; dasa years sidereal solar; Tajaka years
tropical.

| House | Cusp sign · kind | Cusp · star, pada → navamsa | Lord · where | In it | Bhava Bala | SAV |
|---|---|---|---|---|---|---|
| 10th | Sagittarius · dual, fire | 7°06′ Sg · Mula 3 (star lord Ke, in the 6th house) → Gemini, Me | Ju · Gemini, 4th house, retrograde | Ma, Me | 135%, the chart's strongest | 31 |
| 10th from the Moon | Taurus · fixed, earth | 21°16′ Ta · Rohini 4 (star lord Mo) → Cancer, Mo | Ve · Capricorn, 6th from the Moon | — | | 35 |
| 10th from the Sun | Libra · movable, air | 2°12′ Li · Chitra 3 (star lord Ma) → Libra, Ve | Ve · Capricorn, with the Sun | — | | 38 |

| Graha | In · dignity | Rules: houses | House | Shadbala | D-9 · D-10 | Notes |
|---|---|---|---|---|---|---|
| Ju | Gemini · great enemy | Sg, Pi: 10th, 1st | 4th | 122% | Capricorn, debilitated · Virgo | retrograde; aspects the 10th (87) |
| Ma | Scorpio · own | Ar, Sc: 2nd, 9th | 10th | 127% | Pisces · Aries | atmakaraka |
| Me | Sagittarius · enemy | Ge, Vi: 4th, 7th | 10th | 122% | Virgo, exalted · Gemini | retrograde; Ju aspects it (93) |
| Sa | Sagittarius · enemy | Cp, Aq: 11th, 12th | 11th | 105% | Scorpio · Leo | amatyakaraka; combust |
| Ve | Capricorn · great friend | Ta, Li: 3rd, 8th | 11th | 128% | Pisces, exalted · Scorpio | 10th lord from the Moon and the Sun; combust, retrograde |
| Su | Capricorn · neutral | Le: 6th | 11th | 132% | Capricorn, vargottama · Virgo | 10th karaka |

Now: Rahu mahadasa to 2039-02-24; Saturn antardasa (the amatyakaraka) 2026-04-01 to 2029-02-06.

## Example 2: a timing question: dasa, then the years one by one, then transits

> Will I change jobs next year?

First the question, since the reply changes the reading:

> Two things first: are you looking now (applying, interviewing), or asking whether a change will come to you? And by
> "next year", do you mean 2027, or your astrological year from your birthday (15 January 2027)?

The user: "Interviewing, and 2027."

The steps (timing.md), with the chart of Example 1:
1. Promise: the 10th is the chart's strongest house (Example 1).
2. Dasa: the Saturn sub-period (the amatyakaraka) runs 2026-04-01 to 2029-02-06: the gate is open for all three years.
3. The Tajaka years 2026, 2027 and 2028, compared (`tajaka_year`; on each year's reference `bhava_reading` 10 and
   `chart_table` view sahams).
4. Months, in the best year: `dasa_periods` (pratyantardasas), the year's Mudda dasa, `transits_ahead` (areas Self and Career).

**Answer.** Likely in 2027, best between late June and August, within mid-May to early October.

**Why**

| Factor | Effect | Values |
|---|---|---|
| The Saturn sub-period runs all year, and Saturn is your planet of career: a change of work is on the table | helps | Rahu–Saturn, 2026-04-01 to 2029-02-06 |
| Venus's stretch inside it: Venus rules the career house counted from your Moon and Sun | helps | 2027-04-09 to 10-03 |
| Your year from 15 Jan 2027 is the strongest of the three: its ruling planet, Jupiter, is powerful and looks hard at the year's career house | helps | year lord Jupiter, Pancha-vargeeya 13.62 (Powerful); aspect on the year's 10th 97 |
| The year's focus point (Muntha) is in its house of effort and moves, and its ruler Mars rules the year's career house | helps | Muntha 7°00′ Aries, the year's 3rd; Mars lord of the year's 10th |
| The year's career house is well supported, with Venus in it | helps | Bhava Bala 81%, verdict Favourable (5 of 6); career saham's lord Venus in the 10th |
| No direct link between the year's ruler of self and ruler of career: the change needs your push, helped by Venus in the career house | mixed | lagna lord Saturn, 10th lord Mars: no Tajika yoga; Kuttha (Venus uplifts Saturn) |
| Saturn passes 8th from your Moon: an anxious, slow process; offers may stall before they close | hinders | 2027-03-18 to 2028-04-08 |

**The years compared**

| Year (from) | Dasa | Ithasala (lagna lord, 10th lord) | Muntha | Year lord | Karma saham's lord | Year's 10th | Mudda dasa (10th lord; year lord) | Verdict |
|---|---|---|---|---|---|---|---|---|
| 2026-01-15 | Ju, then Sa sub-period: yes | Ma, Me: Ishrafa, separating, and Manau: no | the 5th; its lord Ju in the 8th: no | Ju, 8.51 Ordinary, in the 8th, no aspect on the lagna: no | Ma in the 3rd, Ordinary: no | 151%, but Afflicted: no | Me 2026-09-30 to 11-20; Ju 06-13 to 08-02 | Weak: a chance that passed |
| 2027-01-15 | Sa sub-period, Ve stretch: yes | Sa, Ma: no yoga; Kuttha helps: no | the 3rd; its lord is the 10th lord: yes | Ju, 13.62 Powerful, aspects the 10th: yes | Ve in the 10th: yes | 81%, Favourable: yes | Ma 2027-02-21 to 03-14; Ju 05-08 to 06-27; Sa (lagna lord) 06-27 to 08-25 | Most likely: four tests |
| 2028-01-15 | Sa sub-period: yes | Me, Sa: no yoga: no | the 12th: no | Ve, 12.74 Powerful, not linked to the 10th: no | Ve in the 9th, Powerful: yes | 109%, Afflicted: no | Sa 2028-05-31 to 07-29; Ve 10-11 to 12-10 | Weak: one test |

**Windows** (in 2027 only; transits narrow, they don't choose the year)
1. Late June to early August 2027, give or take two months: the year's Saturn period (06-27 to 08-25), with Jupiter on
   the career chart's (D-10) career house 07-22 to 08-05.
2. Mid-May to early October 2027: Venus's stretch, with Rahu in the house of gains from 2027-05-17.

**How sure.** The dasa and the Tajaka year agree on 2027 (four of six tests). With no direct Ithasala and Saturn 8th
from the Moon, expect it to take longer than hoped.

> Did anything shift at work around April 2026, when the Saturn period began? If it did, that confirms Saturn as the
> trigger and the 2027 window firms up.

*This is an astrological reading based on the classical texts. It isn't scientific and may or may not come true; don't base
medical, financial or legal decisions on it.*

**Chart details: time.** Settings as in Example 1.

| Layer | What runs | Its link to work |
|---|---|---|
| Mahadasa | Ra, 2021-02-23 to 2039-02-24 | in Capricorn, in the 12th house; its sign's lord Sa is in the 11th |
| Antardasa | Sa, 2026-04-01 to 2029-02-06 | amatyakaraka; in the 11th house; lord of the 11th and 12th |
| Pratyantardasa | Me to 2027-02-08; Ke to 04-09; Ve to 10-03; Su to 11-24; Mo to 2028-02-16 | Me in the 10th; Ke the 10th cusp's star lord; Ve 10th lord from the Moon and the Sun |
| Tajaka year 2027 | 2027-01-15 to 2028-01-15 (tropical solar year), lagna 27°00′ Aquarius | 10th cusp in Scorpio, lord Ma in the year's 7th; Ve in the 10th |
| Saturn | 2027-03-18 to 2028-04-08 in the 2nd house, 8th from the Moon | pressure, delays |
| Rahu | 2027-05-17 to 2028-03-30 in the 11th house, 6th from the Moon | gains, an edge over rivals |
| D-10 | Ju in its 10th 2027-04-04 to 04-21 and 07-22 to 08-05; on natal Ve 05-23; Sa on natal Sa 05-03 | |

## Example 3: a short question: a few lines, then its row

> Is my Jupiter strong?

Tools: `graha_details` Jupiter, `dasa_periods`.

**Answer.** Strong enough to act, uneasy where it stands.

| Factor | Effect | Values |
|---|---|---|
| Its strength is more than it needs | helps | Shadbala 122% (7.95 of 6.5 rupas) |
| It sits in a great enemy's sign (Mercury's) and is at its weakest (debilitated) in the navamsa (D-9), the chart of inner strength: results come with effort, often late | hinders | Gemini; Capricorn in D-9 |
| Retrograde: what it gives comes back for a second look | mixed | retrograde |
| It rules your 1st house (you) and 10th (career) from the 4th (home, inner security): both lean on a settled base | mixed | lord of the 1st and 10th, in the 4th |
| Its states (avasthas): young but asleep, in hostile ground, starved: capable, under strain | mixed | Kumara, Sushupta, Khala, Kshudhita |

- Its periods: the Jupiter sub-period ran 2023-11-10 to 2026-04-01; Jupiter's own major period begins 2039-02-24.

> How did late 2023 to early 2026 go for you? That was Jupiter's sub-period, and it shows how Jupiter delivers for you.

*This is an astrological reading based on the classical texts. It isn't scientific and may or may not come true; don't base
medical, financial or legal decisions on it.*

**Chart details**

| Graha | In · dignity | Rules: houses | House | Shadbala · Vimsopaka | Avasthas | BAV | Star, pada | D-9 | Aspects on it |
|---|---|---|---|---|---|---|---|---|---|
| Ju | Gemini · great enemy | Sg, Pi: 10th, 1st | 4th | 122% (7.95 of 6.5 rupas) · 13.1 | Kumara, Sushupta, Khala, Kshudhita | 5 | Ardra 2 | Capricorn, debilitated | Ma 100, Me 72, Sa 53 |
