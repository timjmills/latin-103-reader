# The Daily Study Plan: how a day goes

The learner's standing rules for the Daily Study Plan (Grammar → Daily Study Plan), agreed October 2026.
Change the plan only in line with these rules, or when the learner asks.

## The goal
- Master every skill **that has a table** by **15 December 2026** (73 skills). Skills with no table
  (result clause, enclitics and the like) are not in the plan.
- **The plan is the most important 2 hours of study** (all devices together), six days a week. Sunday is the rest
  day unless changed. When today's session starts, it holds what fits in the 2 hours, in order of importance:
  corrections, review, this week's class, the other new skills, the rest. What does not fit is **extra**. Nothing stops
  at 2 hours: once the plan is done, the extras are there to keep going on ("Keep going (extra)" / "Stop for today"),
  and what is left moves to tomorrow.
- **The day's count never grows.** The plan's rounds are fixed when the day starts. New mistakes, skills falling due
  and rounds past a block's time limit are shown as **extra** ("Extra · only if you have time", grey). They are not
  counted against the day, and if not done they move to tomorrow's plan. "🎉 Today's plan is done" shows once the
  planned parts are finished.

## The order of every day: three colour-coded phases
1. **Corrections & review** (blue)
   - Corrections first: the forms got wrong, then the questions got wrong (table cells only), for **at most 15 minutes**.
   - Then review of the skills due, most overdue first, for **at most 20 minutes**.
   - When a block's time runs out, the round under way finishes and the rest of that block moves to phase 3.
2. **New lessons** (purple)
   - **This week's class first.** Read the class chapter, then learn the week's skills. They are spread over the days
     before the class (Saturday), so everything is ready for class.
   - Then the plan's other new skills, each followed by its forms on the wheel.
3. **More review & corrections** (orange)
   - Review and corrections left over, anything due or got wrong during the day, mixed practice, the weakest table,
     and a starred item.

Anything that comes up during the day goes to the end (phase 3), never in front of the new lessons.
"Later ↓" (or "Skip, come back later") moves a part to phase 3.
After each step, a "How the day is going" summary page shows the progress before the next step.

## Learning a new skill (no setup questions)
In the plan and on the course paths, a new skill is learnt as a fixed sequence (`learnRounds`, plan.js). The game never
asks which forms or words to play. Each round plays the model word of its tables, at most 4 rounds of about 12 forms,
and "Its forms" then mixes a word of each table. That makes about 20 minutes at most.
- Verbs: 1st conj. → 2nd → 3rd, 3rd -iō, 4th together → the irregular verbs.
- Nouns: 1st decl. → 2nd masculine → 2nd neuter → 3rd m/f → 3rd neuter and i-stems → 4th and 5th.
- Adjectives: 1st/2nd → 3rd → comparison. Pronouns: is → the demonstratives → the relative/interrogative → personal.
The setup ("Which conjugations / which words") remains only for free practice: the Tables pages and the "Set up the
game" buttons.

## Class weeks
- The first class was **Saturday 5 September 2026**. Week *n*'s class is 7(*n*−1) days later.
  Week 9 (Familia Romana cap. XXXI, the future passive participle) is Saturday 31 October.
- Each course week's chapter, reading and skills are in `app/data/course.json` and `skills.json` (`course: "103"`,
  `week`). The first-class date can be changed in the plan's settings ("first class").

## The exam review (to 16 December 2026)
- The goal date is **16 December 2026**, the exam.
- **Exam sweep:** besides the skills due, each day's review takes a share of the learnt skills not practised in the last
  three days, the longest unpractised first, so every learnt skill is reviewed at least once before the exam.
- **Full paradigms:** every major chart in parts (each regular conjugation: indicative active, indicative passive,
  subjunctive; sum, possum, eō, ferō, volō, nōlō, mālō: indicative, subjunctive; a deponent; the eleven noun
  declension types; the 1st/2nd and 3rd declension adjectives; hic, ille, is, quī, ego/tū), 2–4 a day in phase 2,
  the ones done least first, as the drill builder's grids (or its game). Finished, a part counts for the day.

## Which skills are in the plan
- A case skill (nominative, genitive, accusative, ablative … on the noun tables) is played on the **whole chart** and
  counts for the other case skills of the same tables. So only the first case skill that brings a table not yet in the
  plan stays in it, labelled "(the whole chart, all its cases)"; the others (and grammatical gender, the same chart
  again) are left out.
- A skill of one word's table alone (nōlī + infinitive on nōlō, the indirect question on quis) is left out.
- A round of more than one word takes a share of each, mixed up, not every form of every word in turn.

## Tables to fill in, or the wheel (December 2026)
- The plan's way with tables is kept in the plan's settings (`way`): **fill in the tables** (the default) or the game
  wheel, switched on the plan card ("Tables: ✍ Fill in the tables / 🎡 Game wheel").
- Filling in: learning a skill, its forms, the review rounds, the weakest table and a starred one open as plain tables
  to type in (`playSkillGrid`, ui.js), down each table in order, with ▶ Play as game a button away. A review round
  shows at most two words. The corrections too: the forms got wrong, a small table per word and tense (v224).
- The table being filled in is zoomed (the others small and faded), and in it the row being typed in grows, with the
  form in full, its English and the word's dictionary line above the box (the learner's choice, 3 December).
- A **?** on the row being typed in shows how that form is made (stem and ending), as the wheel's help does.
- Above the box being typed in, the form's conjugation or declension is named too.
- A form typed right moves on to the next box by itself; Enter checks a wrong one.
- The table scrolls with you: the box being typed in is kept in the middle of the screen (down, and across when wider).
- Everything goes on by itself (3 December): a finished table or wheel round starts what comes next after a short
  count, and the "How the day is going" page goes on to the next step, until the planned day is done. "Stay here"
  stops the count.
- The wheel game has **✍ Fill in the table**: it goes on with the forms not yet right as the focused table, and turns
  the plan's way to tables. Build a drill and a game card's Tense / All open the same focused table, with ▶ Play as
  game (in order) and back.
- Done: every box typed right; a wrong one shows the form, typed in to go on. That pass counts for the plan.
- **In every round** (lessons, its forms, review, corrections, the Replay), the forms missed come back at once, only
  those, until a pass with none wrong; only then does the plan go on (the learner, 3 December).
- **Replay** (phase 2, at the end of the day's new lessons): the forms missed on the first try in the day's tables,
  kept for the day, as tables of just them. Those still missed come back at once until each is typed right first try
  once; those also go to tomorrow's corrections. A Replay step joins a run under way after the new lessons left.

## The plan from 3 December 2026
- The plan started again on 3 December: what was learnt then is its start, and the skills left are spread over the
  study days to **11 December** (`learnBy`); 12–16 December are for mastering them. "Start the plan again from today"
  (Change the plan) does the same at any time.
- The plan card lists the skills still to master: those to learn, each with its day, then those learnt and not yet
  mastered. The plan to the exam shows each future day's skills to learn.

## Round size
- A game round has **at most 7 cards** (`ROUND`, game.js). A longer table is split into more rounds, and in the
  plan the next round starts by itself. Corrections run 7 forms a round; a review round holds 7 forms.

## Kinds of question
- Skills with a table are asked **their table only**, everywhere: game mode, the plan, lessons and mistakes. There
  are no sentence questions (fill the blank, what-is-it, parse, reorder, transform, translate). The switch is
  `setTablesOnly` (items.js).
- Only a typed round counts. The plan no longer asks Flash or Type before a round (3 December): it plays Type it,
  unless Flash is chosen in the game or its settings; a Flash round then goes on to the same round typed.
- Show the word's principal parts in full, never masked.

## Publishing
- Publish to the live site (`main` + `gh-pages`) only when the learner says "push" or "publish".

## Phones and suus (v231, 3 Dec 2026)

- On a phone the fill-in tables use the whole screen. The box being typed in fills the row in large type (about 2rem).
- Centring the box now scrolls only the dialog, never the page under it.
- v232: the line above the box (form name, English, conjugation, principal parts, ?) is larger on phones too.
- suus is shown as "his/her/their own" in every form: a plural ending counts the things owned, not the owners.
