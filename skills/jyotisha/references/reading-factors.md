# Reading factors: what to weigh, and the settings it rests on

Think through every factor here before answering: the thinking is long, the answer short. Never conclude from one or
two factors. When they disagree, weigh which counts more and say so. `graha_details` and `bhava_reading` give most of a
graha's and a bhava's at once.

## Settings: always the account's own

Every tool uses the settings the user chose in the app, read again on every call. The overview's Settings line names
them; `settings` lists them all, marking the ones changed.

| Setting | The rule |
|---|---|
| Overrides | Never, unless the user asks for another setting here. Then pass it for those calls only, and say the answer isn't under their settings. Never assume Lahiri, whole-sign houses or any other default |
| Zodiac, ayanamsa | Sidereal with the account's ayanamsa, or tropical. Name it when a sign or nakshatra boundary is within about 1° |
| Houses | A house is a bhava, never a sign. From the lagna by the account's house system (Sripati unless changed); from the Moon, Sun or any graha by its system for grahas (`bhava_reading` with from). A count of signs is "the 9th sign from the lagna", never a house. In a varga each sign is one house, from the varga's lagna |
| A house's lord | The lord of the sign its cusp falls in. Sripati houses are unequal: a sign can hold two cusps (its lord rules both) or none (no house for its lord). Example: Aries lagna, the 8th cusp in Scorpio: Mars rules the 1st and 8th |
| The cusp | The account sets whether a cusp is its house's middle (the 10th's then the midheaven) or its start |
| Yogas | Report the ones `yogas` lists, and none it doesn't. A yoga about houses reads bhavas (a kendra is the 1st, 4th, 7th or 10th house). Mars in its own sign in the 12th house makes no Ruchaka. Call one "near" only with what it lacks |
| Years | The dasa year (sidereal, tropical, savana …) moves every dasa date; the Tajaka year (sidereal or tropical) moves the year's chart by hours. Name the one in use with a date that rests on it |
| Variants | Vargas (D-2, D-3, D-7, D-10, D-24 …), chara karakas (seven or eight), nodes, aspects, combustion. Read a varga by the variant in use: the D-2 as the Sun's and Moon's horas holds only under Parasara's hora |
| Avasthas | Use the ones `graha_details` gives (BPHS 45). `chart_table` view avasthas follows another school for some moods: don't mix them |

## A graha: four factors, read together

| Factor | What to read |
|---|---|
| The sign it is in | dignity (exalted, moolatrikona, own, friend, neutral, enemy, debilitated); degree (sandhi, gandanta); nakshatra and pada, the star's lord and where it is; retrograde, combust, in graha war |
| The houses it rules | the houses whose cusps fall in its signs; its role (yogakaraka, kendra or trikona lord, dusthana lord, maraka); it carries those matters wherever it sits |
| The house it is in | the matters it works on, and part of its strength: a kendra strengthens, a dusthana weakens. Dig bala peaks: Jupiter and Mercury the 1st, Moon and Venus the 4th, Saturn the 7th, Sun and Mars the 10th |
| Its strength | Shadbala as a % of its required rupas; Vimsopaka; its BAV bindus and the sign's SAV; Ishta and Kashta; avasthas |

Then:
- Conjunctions, and how close in degrees.
- Aspects it gives and receives (graha drishti with its strength; rasi drishti where Jaimini is used).
- Its dispositor's condition.
- Special degrees (`chart_table` views pushkaras and mrityu):
  - a Pushkara navamsa or bhaga helps it;
  - within about 1° of its Mrityu bhaga hurts it, whatever its dignity;
  - for health and danger, also the lords of the 64th navamsa and the 22nd drekkana (view malicious).
- Chara karakas (`positions`, or `chart_table` view karakas). Read the karaka of the matter beside its natural karaka:

  | Karaka | Matter |
  |---|---|
  | atmakaraka | the self |
  | amatyakaraka | career |
  | bhratrikaraka | siblings |
  | matrikaraka | mother |
  | putrakaraka | children |
  | gnatikaraka | rivals, illness |
  | darakaraka | spouse |

- Its D-9 dignity and vargottama, and its place in the matter's vargas.
- Yogas it makes or breaks (neecha bhanga included), and its natural karakatva.
- When it acts: its dasas and transits (timing.md).

## A bhava

- Its cusp's sign, kind and element; the cusp's nakshatra, pada and star lord.
- Its lord (read as a graha, above); its occupants; every aspect on it.
- Its natural karaka and its chara karaka.
- Bhava Bala as a % of 7 rupas; its SAV.
- The same house from the Moon (and from the Sun for work, from the karaka); the matter's vargas.

## A rasi

- Its lord and that lord's condition; its kind, element, and day or night strength.
- Its occupants and aspects; the houses it falls in from the lagna and the Moon; its SAV.

## Whether, how many, which kind

For questions about siblings, children, marriages or anything else that can be counted. These are the stages of
SKILL.md ("How to reason through any question") applied to a count. Common Parashari practice; no verse has been checked.

1. **A known fact first.** Ask whether the user knows it. A fact beats any reading, and tests the birth time.
2. **Whether, before what kind (stage 1).** Judge the house's lord, its natural karaka and its chara karaka first. A weak
   lord and karaka (combust, debilitated, Mrita or Vriddha, in a dusthana) deny or reduce, even with grahas in the house.
3. **Then the occupants and aspects (stage 2).** Malefics in a house of people (the 3rd, the 5th) give drive but reduce
   their number; benefics and benefic aspects add.
4. **A graha speaks for its own houses first.** Read an occupant for the houses it rules before the house it sits in.
5. **Sex**: a weighing of every pointer, never one graha alone, in both the D-1 and the matter's varga (D-3 for
   siblings, D-7 for children).

   | Male | Female | Neuter |
   |---|---|---|
   | Sun, Mars, Jupiter, Ketu | Moon, Venus, Rahu | Mercury, Saturn |

   a. **List every pointer first**, a table for each chart, a row for each:
      - the grahas in the matter's house;
      - the grahas aspecting it, with their virupas (`chart_table` aspects);
      - the house lord; in the varga, both the varga's own house lord and where the natal house lord falls, with the
        grahas that join it there.

      A karaka is not a pointer by its own sex: Mars as bhratrikaraka, Jupiter as putrakaraka or a chara karaka says
      whether the matter is promised (stage 1), not that the sibling or child is a boy. It counts for the sex only when
      it is in the house, aspects it or rules it, like any other graha.
   b. **Resolve Mercury and Saturn in each chart on its own**: it takes the sex of the grahas conjoined with it first,
      else of those aspecting it; only when none, its sign (odd male, even female). Its sex can differ between charts.
   c. **Weigh by judgement, not a formula**: a stronger graha (Shadbala % of its required rupas) and a fuller aspect
      (its virupas) count for more. No fixed weights have been tested, so never invent a score; show the table and say
      which side leans and why.
   d. **Verdict only when both tables are complete.** The heavier side gives the sex; a close balance is said so. A
      varga with pointers on both sides is "split", not "against".

6. **Counts are a cross-check.** A bindu count (Mars's in the 3rd, Jupiter's in the 5th) never decides on its own.
7. **Say how sure**: "most likely", with the other possibility.

## The vargas of the matter

Read each with `divisional_chart`:
- the varga's lagna and its lord;
- the matter's house in it and that house's lord;
- where the natal lords of the matter fall in it.

The D-9 is read for every question.

| Matter | Vargas |
|---|---|
| Self, body, overall | D-1, D-9; the Moon chart |
| Wealth | D-2 |
| Siblings, courage | D-3 |
| Home, property, fortune | D-4 |
| Children | D-7 |
| Marriage, partner, dharma | D-9 |
| Career, status | D-10 |
| Parents | D-12 |
| Vehicles, comforts | D-16 |
| Spiritual life | D-20 |
| Education | D-24 |
| Strength, stamina | D-27 |
| Illness, misfortune | D-30 |
| Good and bad effects in general | D-40, D-45 |
| Fine detail, past karma | D-60 |

- The higher vargas change within minutes of birth time (the D-60 in about two): trust them only when the time is sure,
  and say so.

## Strength

- Always a % of the minimum each needs: Shadbala as a % of its required rupas, Bhava Bala as a % of 7 rupas. Never raw
  virupas.
- SAV as the tools give it includes the lagna's row (good from 32, weak under 29). Compare signs with each other; an
  absolute classical threshold is for the SAV without it.

## Signs and stars on a cusp

They narrow what kind; the lord, its strength and the dasa decide whether and when. Read them for the matter's house
and for its lord. The tables are in references/signs-and-stars.md; `knowledge_page` for a rashi or nakshatra gives more,
with verses.

| Step | Read |
|---|---|
| 1. The cusp's sign | its lord; its kind (movable: through change; fixed: by holding steady; dual: both, or two tracks); element; day or night; rising (head first: early in a period; back first: late) |
| 2. The cusp's nakshatra | its nature (fixed, movable, soft, sharp, severe, light, mixed), deity and trades; its lord, and the house that lord sits in and rules: the channel the matter runs through |
| 3. The pada | each is a navamsa: its sign and that sign's lord colour the star (Mula pada 3 is Gemini, Mercury's: analysis, words, trade) |
| 4. Weigh | they say what kind, not whether. Turn old lists into today's fields (druggists: pharmacy), never into a judgement of character |
