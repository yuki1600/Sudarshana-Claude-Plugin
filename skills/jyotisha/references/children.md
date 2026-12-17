# Children: when, how many, which sex

A question about a child rests on others: is the person married, when did (or will) that happen, and what does the
partner's chart say. Work through them in this order **without waiting to be asked**. The user usually doesn't know
the reading needs them. Ask only what the steps need, and only once.

## 1. Whose chart, and where they are in life

Work out the age from the birth date, and read the life facts `open_chart` gives (married? children already?). If they
already have children, their birth years are the best check you have: see whether the method below would have found
them, then lean on the factors that did.

## 2. The marriage first

- **Known** (the user or the life facts give it): use the date.
- **Not known**: read it as the Marriage playbook does (the 7th and its lord, Venus, and Jupiter for a woman, the
  darakaraka, the D-9; the dasa periods connected to them; the double transit on the 7th or its lord). Give a range
  ("most likely 2016 to 2018") and ask whether it fits: "Did the marriage happen around then?" Then carry on with what
  they say. A confirmed marriage date also tests the birth time.
- **Not married yet**: the child's window starts after the marriage window. Say so.

## 3. Ask for the partner's chart

Ask once whether they have the husband's (or wife's) chart. If they do, find it (`list_charts`) or cast it, and read its
5th house, its D-7, its Jupiter and its dasas beside the first chart. A child comes most surely in a period both charts
support: name the years where the two agree, and where they don't.

## 4. The promise

Does the chart promise children, and easily or with delay:

- The 5th house from the lagna (and from the Moon), its lord, the grahas in and aspecting it; the 9th (the 5th from the
  5th).
- Jupiter, the natural karaka of children, and the putrakaraka (`positions`).
- The D-7, by the account's variant (name it): its lagna and lord, its 5th and lord, where Jupiter and the natal 5th
  lord fall in it.
- The SAV of the 5th sign; the children's saham (`chart_table` view sahams) and its lord.
- What the texts say for a combination you are unsure of: `knowledge_search` ("children", "progeny", the yoga's name),
  then `knowledge_page`. Cite only what it gives.

## 5. The window

From the marriage (or from today, if it was years ago), the years in which a first child usually follows: most often
within one to five years of the marriage; a later child, a similar gap after the last one. In that window, find the
dasa periods connected to the matter (`dasa_periods`): lords of the 5th, grahas in it, Jupiter, the putrakaraka, the
D-7's lagna lord and 5th lord.

## 6. The Tajaka years, one by one

For **each** year in the window, cast its Tajaka chart (`tajaka_year` with year) and read:

- the Muntha: in the year's 5th, or joined to the 5th lord or Jupiter;
- the year lord, and whether it is linked to the 5th;
- the year chart's 5th house and its lord, and the Tajika yogas they make;
- the children's saham in that year (`chart_table` view sahams, on the year's reference) and its lord;
- the year's D-7 (`divisional_chart` 7, on the year's reference);
- the Mudda dasa running through the year.

Put the years side by side in one short table, a row a year, so the strongest stand out.

## 7. Transits

`transits_ahead` over the window: Jupiter over the 5th house, its lord, natal Jupiter or the Moon; the double transit
(Jupiter and Saturn both on the 5th or its lord); Saturn on the 5th (delay). In the D-7 too (its own area).

## 8. Conclude

The year or two where the dasa, the Tajaka year and the transits agree, as a range ("most likely between mid-2027 and
mid-2028"), the strongest first, then the next. How sure, and what would change it.

## How many, which sex

Answer when asked, as "most likely", with the other possibility:

- **How many**: the 5th's lord and occupants, their strength and the signs they hold, Jupiter's and the putrakaraka's
  strength, the D-7, and the rules the texts give for the number of children (`knowledge_search`).
- **Which sex**: male grahas (Sun, Mars, Jupiter) and female ones (Moon, Venus) ruling, in or aspecting the 5th and the
  D-7's 5th; odd signs lean to sons, even to daughters; the navamsa of the 5th lord. Mercury and Saturn are neuter:
  read the sign they are in. For a pregnancy now, a prasna (`cast_chart` with no date) can be read beside it.
- If they already have a child, say whether the chart agrees, and read the next one from there.

End with the note (SKILL.md, "Care"). For fertility or a pregnancy's health, a doctor is the one to ask.
