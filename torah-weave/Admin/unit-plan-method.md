# The plan of a unit: how a session works

*Kept in `torah-weave\Admin\` of the chaver-site repo, with the method pages of the 2025 commentary project. Written 29 November 2026 at Moshe's word ("Yes" to one page, drawn from the 2025 phases and from this morning, for a session on a unit's plan to read at its start). It is how we work at present, not a set of rules; it is changed when the work shows it should be.*

## What a plan is

Moshe, 29 Nov 2026: the charts are "not a summation of what is actually read in the unit, but rather the creation of the underlying plan for the unit, the concepts that the author was using in order to fill out the construction of the unit as a literary construct. These are the skeleton concepts that the author was using in order to put together the full picture before adding the flesh of the content of the unit."

There are two levels of commentary. The plan is the first: "a shorter 1 or 2 page description of the unit as a unit and what its parts are and how they hold together." The long commentary is the second, and is written later, from the plan.

## What the session reads at its start

Five pages, in this order (changed 29 November 2026, at the close of the chevruta on Exodus Unit 4, when Moshe asked "Will you refer to this unit the next time we do a unit to see an example"):

1. `reading-the-author.md`, which stands beside this page: how the Torah's author works, where the Torah is going, and the habit of reading that Claude has to put down.
2. This page.
3. `unit-plans-collection.md`, which also stands beside this page: the plan of every unit finished so far, a few lines each.
4. The most recent finished short commentary, in full, as the model of the form. The collection page names it. At present it is `torah-weave\Exodus\exodus-unit-3\exodus-unit-3-short-commentary.md`, five rows around a centre, whose first and last rows have two cells and a pair of their own (changed 21 December 2026, when Unit 3 was closed); for the lines above the table the collection names Unit 5 (`torah-weave\Exodus\exodus-unit-5\exodus-unit-5-short-commentary.md`), three rows and three columns with two sub-rows in Rows 2 and 3, the first whose lines above the table were written in his voice (changed 21 December 2026, when Unit 5 was closed); for three rows whose first and last are single cells across the page the collection names Unit 19, a unit of three rows whose first and last are single cells across the page, with one row of three cells between them, the second a middle between the other two (changed 17 December 2026, when Unit 19 was closed); for two rows and two columns with three sub-rows in its second row the collection names Unit 18; for three rows and two columns with four sub-rows in its first row, whose columns are what hides and what reveals, and whose rows run from within outward, the collection names Unit 17; for three rows with no sub-rows, whose columns are one movement, down to the people and back up from them, and whose rows are heaven, the means, and the world below, the collection names Unit 16; for five rows whose columns see the same events from above and from below the collection names Unit 15; for a fourth row that gathers the three before it the collection names Unit 14; for four rows as a frame and a centre the collection names Unit 13; for four rows whose first and last rows are single cells across the page the collection names Unit 12; for five rows with single frame rows the collection names Unit 11; for three rows and three columns the collection names Unit 10, for a unit of law Unit 9, and for a unit of four rows Unit 7.
5. The page prepared for the unit.

*Added 21 December 2026.* Before any of these is written from, the description of his voice: `plan\commentary\moshe-voice-from-his-own-writing-DRAFT-v1-2026-12-14.md`, in the plan folder. Moshe, 21 Dec 2026, after a line in the short form of Exodus Unit 5 came out clipped and then too long: "The plan commentary voice has to be read as part of the preparation for any session having to do with commentary or any form of writing." The lines above a short form's table are his writing too: complete sentences of middle length, one thing to a sentence, joined by plain words.

Nothing else, unless Moshe points to it.

Moshe calls the plan of a unit "the short commentary" or "the short version commentary". A chat that he opens with those words is a unit-plan chat and reads these five pages.

A copy of `reading-the-author.md` is kept in the project's documents as `claude/reading-the-author.md` (Moshe, 29 Nov 2026: "So shouldn't the document that you put in the repo be there?"), so that it can be read even when no folder is connected. The file in the repo is the master. Whoever changes it refreshes the copy in the same step, so that the two do not drift apart. (Moshe, 29 Nov: "I don't think we needed to do a lot of reading outside of the unit itself, other than things that I suggested.")

## The folders the session needs

Two folders on Moshe's computer: `C:\GitHub\chaver-site` (this page, the unit's table, the unit's folder) and the plan folder, `C:\Users\Moshe\OneDrive\Documents\Claude\Projects\plan` (the prepared page, the drafts, his dated words). `C:\Users\Moshe\OneDrive\Documents\Research` only when he points to something in it; it is read only. If a folder is not connected, Claude asks for it at once, one folder to a request, and does not wait to be told.

## The page prepared for the unit, before the session

It is kept in the plan folder as `plan\<book>-commentary\<book>-unit-<n>-PREPARED-PAGE-<date>.md`. The first one, and the model for the rest, is `plan\exodus-commentary\exodus-unit-4-PREPARED-PAGE-2026-11-29.md`. The plain facts and the table are printed by `plan\commentary\tools\unit_facts.py` (`BOOK=exodus python3 unit_facts.py 4`). It also carries his earlier words on the unit, copied with their dates from the status file, so that the chat does not have to open that file.

- The unit's description on its book's map, copied word for word, with the name of the column the map puts the unit in (`torah-weave\<Book>\<book>-map\<book>-map.html`). The map says what is in the unit; it is not the plan.
- The unit's table, cell by cell, with the verses of each cell, taken from the site's own data (`chaver.com/torah-weave/api/<book>/<n>.json`; on the computer, `unit_text.py` in `plan\commentary\tools\`).
- His older plan of the unit, where there is one, copied and not summarised. Places to look: `Research\TORAH\Individual Books\<book>\`; the converted copies in `plan\commentary\sources\`.
- *Added 8 December 2026, after Exodus Unit 10.* Everything he has written or said on the unit, gathered before the table is proposed, on a page of its own (`plan\<book>-commentary\<book>-unit-<n>-COLLECTED-SOURCES-<date>.md`): his books and drafts; the book's introduction on the site; his outlines and charts; transcripts of his classes in the Research folder; the past chats, searched by the unit's subject; the study files. Moshe, 8 Dec 2026: "Read everything you can find on the unit that I published, or from discussions, from chats that we've had, or any place you have information". On Unit 10 his own headings for the columns were in two earlier chats, and the first table, made without them, had to be withdrawn.
- *Added 17 December 2026, after Exodus Unit 18.* His links, from three places: the data, the unit's English page on the site, and `English Torah Text.docx` in `Research\TORAH\Book\sources\`. They do not always agree. For Unit 18 the data has none and the English page has nine. `unit_facts.py` reads only the data.
- Plain facts read off the table: who appears in each cell, YHWH or Elohim; the words on which each row opens and closes; the words he has marked.
- No readings of Claude's.
- The Hebrew of every cell, as the tool prints it. Every cell is read in that Hebrew before it is worded, whatever plan or article of his is also in hand (Moshe, 7 December 2026: "You must look at the original Hebrew every time ... You cannot work with a text without seeing it in its source").

## The chevruta

*Changed 29 November 2026, after the first unit-plan chat (Exodus Unit 4). As first written, Moshe spoke first and Claude tried what he said against the table "with a check that could fail". In practice that turned his concepts into claims on trial and sent Claude through the unit word by word. His words: "You're hanging on to words, looking for where the text says something, not thinking."*

One unit in a session. Claude comes having read the five pages and **proposes the whole plan first**, as a student does. Moshe corrects it.

What the chevruta is for, in his words at the close of Exodus Unit 4 (29 Nov 2026): "we worked hard on it and got to a deeper level of understanding than we had in the beginning. And that is the purpose of the Chavruta on each unit." The first proposal is where the work starts, not what it is expected to end as.

A concept is not tested by whether the unit's words state it. By his own account the concepts of a unit's rows and columns are not in its words at all. A concept is weighed by how much of the unit it holds together without forcing. Claude disagrees by offering a concept that holds more, never by pointing to a word that is missing. Shared words are looked at last, to place the lines exactly.

Reading outside the unit only where he points. Thinking is not kept inside the unit: the Torah is one composition, and a unit's concept is usually plain once one asks where it stands in the Torah's plan. One question in a turn. What he says is his thinking at that moment. Claude's own readings are marked as its own.

What is worked out, in the order of section 5 of `reading-the-author.md`:

1. The unit's place in the Torah.
2. Its shape, seen whole: rows, columns, a frame if there is one, the middle.
3. What the unit does, as one concept.
4. The columns: the pair of concepts they represent.
5. The rows: what kind of ladder they make.
6. The sub-rows: a heading that runs across both columns, and how one sub-row leads to the next.
7. Each cell, named from its row and its column.
8. The words, to place the lines.
9. The unit's place among the others.

### From and to: tried on every unit

*Added 16 December 2026, after the chevruta on Deuteronomy Unit 7.* Moshe: "I think that this is significant enough that we should have it in the instructions within the project of plan, where we are creating the right now the short summaries and then the full commentaries on each of the units, that each unit really should be tested in terms of from and to as one of the primary categories that we're looking to see expressions of."

What it is. Column A runs *from* and column B runs *to*. It lies beneath many of the pairs that head columns: love and fear, inward and outward, self and other, the one who acts and the object of the act, setting out and arriving. It is a direction, and it says nothing yet of who is in the column. Each unit has its own fixed point, and that is the first thing to find: from whom or what, and to whom or what. In Deuteronomy Unit 7 it is the individual (what goes out from him / what comes to him or stands over against him). In Genesis Unit 16 it is a place (they journey / Jacob comes). In Exodus Unit 7 it is the deity (from the deity / to the people). In Exodus Unit 16, the first unit closed after this was written, it is the people, and the sides are exchanged: what comes to them from YHWH / what they lift up to be his. In Exodus Unit 17 no fixed point was found, because nothing in the unit moves; "not at all" was written down for its columns, and the direction is down its rows, from within outward. In Exodus Unit 18 none was found either: its pair is one of belonging. In Exodus Unit 19 it is Moses: the pieces come to him from the people and the word from YHWH, and the house goes up from his hands. In Exodus Unit 5 it is the sea: Column A is what lies behind it, Egypt, seen only when Israel looks back from the shore; Column C what lies ahead, the way through the sea to the mountain; Column B holds both. A cell that seemed to resist (Miriam's song, 15:20–21) looks back only at the song sung before it (Moshe, 21 December 2026). In Exodus Unit 3 it is YHWH, who speaks to Moses: in Column A Moses is sent out from him to Pharaoh, in Column B he is told to come, and in Column C he is sent to no one; it holds in the nine signs and not in the frame. In Exodus Unit 1 the fixed point changes with the row: in Rows 1 and 3 it is Egypt, and the two columns move in opposite directions (Israel comes and Moses flees; Israel is to go up and Moses goes back); in Row 2 it is the deity, to whom the cry goes up and from whom the call comes.

How it is tried. After the columns have been looked for in the usual way (step 4), and not in place of that:

1. Name the fixed point.
2. Read every row across: does A go out from it, and does B come to it? The sides may be exchanged, as other pairs sometimes are.
3. Write down the cells that resist, and ask of each where the movement is going and not only who begins it. ("When you go out to war", Deut 20:1, stands in column B: "what he's going out to is war on his enemies.")
4. Say how far it reaches: the whole unit, some rows, one row, or not at all. Not at all is an answer, and is written down too.

A pair this wide can be made to fit almost anything, so it is worth only as much as the cells that could have gone against it and did not. It is an element the author works with and need not be the heading of the columns. It does not push out the other pairs found in the unit, and they do not push it out.

From and to can also run down and up. Something Moshe received on the right and left columns bears on this, and he asked that it be kept and referred to from time to time (16 December 2026). It is in the plan folder, `plan\commentary\received-from-manitou-right-and-left.md`. Read it beside this section. It is not a rule for every unit and is not quoted in a commentary without his word.

Where it is written. Not in the short form. (Changed 24 December 2026. Moshe, 23 December, of the lines on it in the short forms of Exodus: "drop it"; and on 24 December "Okay" to testing for it only in our own work.) The fixed point, how far it reaches and the resisting cells go in the long-form material. The unit's line in `authors-categories.md` says it as well, so that the units can be compared.

## What the session leaves

*Changed 30 November 2026, after the chevruta on Exodus Unit 5, when the first draft of its short commentary came out as a full commentary in short. Moshe: "the idea with the short form is to have primarily the table with just the specific categories, so that at some point after we have finished the short forms, you will be able to encompass all of the tables to then determine how the categories are spread over the book and how they are utilized within tables, and then use that information for when we construct a larger commentary and more commentary about how units are connected within the book." And: "what we are doing is also a preparation for the long-form commentary. So we do want what you've written up ... you can divide this into pieces."*

So the session leaves two pieces, kept apart:

- **The short form**, for the collection of tables: the unit's table, with the categories in it (each column headed by its category, its means and how it runs; each row and sub-row by its heading; each cell named from its row and column, with its verses), and above the table a few lines only: the unit's place in the Torah (headed so; not "the step on the road", a label of Claude's that Moshe had taken out on 6 December 2026: "make sure not to use that again"), what the unit is about, and the columns and the rows, with the families of categories the unit uses (from `authors-categories.md`). The three headings are "The unit's place in the Torah", "What the unit is about" and "The columns and the rows" (Moshe, 23 December 2026; of the heading that stood there before, "the one concept": "What does that even mean?"). No essay. The model is `plan\exodus-commentary\exodus-unit-5-short-form-DRAFT-v3-2026-11-30.md`.
- **The material for the long form**, beside it: whatever prose the chevruta produced, and the threads that belong to the long commentary, each pointing to its time in the record. The model is `plan\exodus-commentary\exodus-unit-5-long-form-material-2026-11-30.md`.

*Changed 7 December 2026, after the chevruta on Exodus Unit 7, where the table grew with every turn until he said: "I think that this is too complicated, what we have in front of us ... The material will be used in the long commentary. However, we do want to limit ourselves at this point to creating the short summary that will appear in the beginning of the commentary."* Two things follow, in his words. The length: one line and its verses in each cell is "about the right length that we want for the short form of the table to show how the rows and columns work." What the table is for: to "clearly show how the segments of text combine the themes of the columns and the rows. That's what the short table is supposed to do." So each cell is worded from the heading of its row and the heading of its column, and a cell that only names what happens in it has not done its work. Whatever more the chevruta brings up is written into the long-form material in the same turn and is kept out of the table.

What follows was written before this change, and is read with it.


One page: the plan, in the form of his charts (the models are his Deuteronomy Units II and IV, in `plan\commentary\sources\deuteronomy-cdarcah-2026-11-29\`), in the present conventions: columns A and B; YHWH, Elohim or "the deity", never "God". What is not yet worked out is left blank. The plan's description of the unit is its own and does not have to match the description on the map (Moshe, 29 Nov 2026: "It does not have to be the same as what's on the map. The map might be shorter or longer, depending on what the needs are. Each one will have its own description.").

Where it is kept follows the structure that already exists (Moshe, 29 Nov 2026: "We already have a structure, a folder structure, where things are supposed to be saved", `C:\GitHub\chaver-site\torah-weave`):

- The short commentary is drafted in `plan\<book>-commentary\`. When the chevruta is done and Moshe says so, it goes into the unit's own folder in the repo as `torah-weave\<Book>\<book>-unit-<n>\<book>-unit-<n>-short-commentary.md`, beside the unit's text page and its commentary page, in markdown and not linked from anywhere. The first is Exodus Unit 4 (Moshe, 29 Nov 2026: "Unit 4 we can now put into the repo in its proper position"). Its form as a page of the site is still his to say. Nothing is put into a unit's folder without his word. He reviews and pushes; Claude does not run git.
- *Changed 3 December 2026.* Moshe, of the short form of Unit 6, which Claude had left in the plan folder to wait for his word: "Put the files in their folders. There's no reason to hold them out." So when he closes the chevruta on a unit, both pieces go into the unit's folder in the same step, the short form as `<book>-unit-<n>-short-commentary.md` and the material for the long form as `<book>-unit-<n>-long-form-material.md`, in markdown and not linked from anywhere. The record of his words stays in the plan folder. Claude still does not run git.
- In the same step the unit gets its entry in `unit-plans-collection.md`, and that page's line naming the model is changed to the new unit.
- What Claude proposed and how Moshe corrected it is a worked case. It goes into the unit's record file, and the cases that teach most are added to `reading-the-author.md`.
- His words from the session, dated, are working record and not for the site. They go into a file for the unit in `plan\<book>-commentary\`, as the study records do. The status file gets two lines that point to it, and no more.

## Afterwards

The long commentary is written from the plan. The wider reading (the introduction, the units it stands with, his other writings) belongs to that stage.

*Added 15 December 2026.* When the short tables of a whole book are finished, they go once to an outside reader (Gemini) for a blind sorting. How, and what is done with the answer: `outside-reader.md`, beside this page. A session on one unit does not read that page or use it.

## Where this comes from

The method pages of the 2025 commentary project (`plan\commentary\sources\commentary-project-2025\`): a student and teacher dialogue on the unit first; the unit's table as a rule for each row, a description for each column, and each cell their "intersection"; a record kept for each unit. And the chevruta on Exodus Unit 1 of 29 November 2026, recorded in the status file under that date.

The chevruta section was changed on 29 November 2026, and `reading-the-author.md` written, after the first unit-plan chat. The record of that morning is `plan\commentary\method-session-RECORD-2026-11-29.md`.
