# An outside reader: when and how to use Gemini

*Begun 15 December 2026, after a morning's trials. Moshe asked "whether this should fit in some regular way to our workflow," and said "ok" to adding the three points below. The opinions about what Gemini does well and badly are Claude's, from five answers given that morning. He has a $20 account with Google, and the work stays within it.*

Gemini is used as an outside reader at three fixed points. It has no part in the chevruta, is not used on each short table, and writes nothing for us.

## The three points

1. **When the long commentary on a unit is drafted,** and before it goes to Eliezer and the class: a cold reading.
2. **When the short tables of a book are finished:** a blind sorting of all of them together.
3. **Before a whole book is published:** a search for contradictions.

## How it is done

- Claude prepares the file and the prompt, and tells Moshe the point has come. Moshe runs it in AI Studio (aistudio.google.com) and pastes the answer back.
- One pass, in a new chat each time. An answer asked for again in the same chat repeats itself and is not a second opinion.
- The file is a plain PDF. For a commentary: the text as it stands, with its paragraphs numbered. For tables: letters in mixed order in place of unit names, no verse numbers, and no note that ties one unit to another; the key is kept back.
- Claude checks every point against the commentary and the Hebrew before anything is made of it, and sorts the answer: slips; places where the text has it and our wording left it out; real questions; complaints to leave. Moshe decides. Nothing is changed on Gemini's word.
- Unpublished work that Moshe wants kept private (the trade book), and family papers, do not go into it. Google's terms, as read that day, let it use what is submitted unless the account has Cloud billing.

## What to expect of it

- Good at: contradictions between distant pages; quoting exactly; noticing what a newcomer has not been told.
- Poor at: proportion (fewer than half of its 79 complaints about the tables were useful); counting; noticing a sentence that sounds finished but is not clear. It passed over one of the two places where Eliezer had stopped, and stopped at the other for a different reason. It does not take the place of a human reader.
- When it proposes a way to settle a disagreement, the reading is its own. It is not to be taken in.

## The prompts

**1. The cold reading**

> You are an intelligent general reader who has never seen this commentary or its method. Read it slowly from beginning to end. Give the paragraph number and quote every sentence you cannot follow, and say what you would need to be told in order to understand it. Note any term used before it is explained. Then name the five places where you were most lost. Do not praise, summarize or rewrite, and do not offer your own interpretation.

To try next, for what it missed: "Say in your own words what the last sentence of each section means. If it could mean two things, give both."

**2. The blind sorting.** The prompt is in `plan\commentary\twenty-tables-KEY-and-prompt-2026-12-15.md`.

**3. The search for contradictions** (not yet tried in these words)

> Read this whole commentary. List every place where it contradicts itself: the same thing explained in two ways, a number or a verse given differently, a claim of "only," "never" or "first" that another page does not bear out. Quote both places exactly and say where each stands. Do not propose how to settle them, and do not offer your own interpretation.

## Still to be found out

- Whether a new Claude chat, told nothing of the project, does the same work with less trouble. To be tried once, with the same file and the same prompt.
- Whether the rewritten commentary on Exodus Unit 1 reads better. In the published version Gemini stopped at 28 of the 72 paragraphs.

## The first trials, 15 December 2026

- `plan\exodus-commentary\exodus-unit-1-GEMINI-COLD-READING-checked-2026-12-15.md`
- `plan\genesis-commentary\genesis-GEMINI-AUDIT-2026-12-15.md`
- `plan\genesis-commentary\genesis-GEMINI-CONCEPTUAL-CONTENTS-checked-2026-12-15.md`
- `plan\commentary\twenty-tables-GEMINI-SORTING-checked-2026-12-15.md`
