# Agendas

Bishopric (Sunday and midweek) and ward council agendas. Handbook references: 29.2.4 Bishopric Meeting, 29.2.5 Ward Council Meeting, 29.2.6 Ward Youth Council (https://www.churchofjesuschrist.org/study/manual/general-handbook/29-meetings-in-the-church?lang=eng).

## Keep it to one page (most important rule)

A one-hour meeting gets a **half-page to one-page agenda**: roughly 15–20 short lines. Long agendas don't get used. The sources are for *deciding what goes on the agenda*, not for copying onto it.

- **The callings tracker is reviewed live in the meeting, not copied.** Callings is one heading with a link to the board or sheet, plus at most one line. Don't list cards, names, stages or handbook notes.
- Each section is a heading plus 1–3 bullets of a few words each. No sub-bullets, no explanations, no tables.
- Only include what needs a decision or an assignment in this meeting. Leave out FYIs, background, and anything the calendar or tracker already shows.
- Training is a single line with a handbook link, and only when there's a reason for it.
- Prayers and spiritual thought go on one line.
- Before saving, count the lines. Over ~20? Cut until it isn't.
- Anything useful you cut goes in your chat reply under **Gaps**.

## Gather sources first (run independent lookups in parallel)

Use whichever of these the config lists. Skip any the ward doesn't use.

### 1. Ward calendar
List events from the meeting date through ~6 weeks out.
- Confirm the meeting times for that day. If the calendar disagrees with the config's schedule, follow the config and list the mismatch under Gaps (calendar feeds can lag).
- **Upcoming events:** ward events and stake events that affect the ward (stake conference, temple trips, devotionals, youth activities, storehouse days). Show date, time, event and organization. Strip feed suffixes like "- <Ward> - <category>".
- Skip private building reservations and routine items (weekly sacrament meeting, standing leadership calls) unless they affect plans.
- Note special Sundays: fast Sunday, Primary program, stake or general conference, holidays.

### 2. Callings tracker (Trello board, spreadsheet, etc.)
See `callings.md` for the standard pipeline. From it, pull:
- items **for discussion** in bishopric meeting
- callings **approved, to extend**, and who's extending them
- sustainings and releases to **present Sunday** (only those presented in sacrament meeting; youth quorum and class presidencies are sustained in the quorum or class, GH 10.4.1 / 11.3)
- setting-apart and record follow-ups
- each bishopric member's personal action items, if the tracker has them
- activity planning items; flag ones with no calendar entry ("not on ward calendar yet")

Use due dates and assignees for owners. Mark overdue items "(overdue)".

### 3. Speaker schedule
Next 4–6 Sundays: open talk slots, missing prayers, unconfirmed speakers, special meeting types. On the agenda, list **only the gaps**. Don't assign speakers from an agenda request; offer to help fill them separately.

### 4. General Handbook
Pick one short **Training** item tied to something actually on the agenda (callings → ch. 30; welfare → ch. 22; youth → ch. 10/11; councils → ch. 4; meetings → ch. 29). Fetch it live.

### 5. The previous agenda of the same type
Look only in the folder the config names. From the most recent one:
- carry forward unresolved items, marked "(carried over)", after checking them with the user (see "Ask before guessing" in SKILL.md)
- continue the prayer and spiritual-thought rotation
- flag anything carried over 3+ times with no movement ("close or reassign?")

## Templates

Omit an empty section rather than printing "none", except the core skeleton (prayers, callings).

### Sunday bishopric meeting
File name: `Bishopric Agenda - YYYY-MM-DD`
```
# Bishopric Meeting
<date> · <time> · <short note, e.g., "Fast Sunday">
Presiding: <bishop> · Opening prayer: <name> · Spiritual thought: <name>
## Sacrament meeting
- Today: <only what's missing or needs a check: "sustain 2", "closing prayer TBD">
- Next 2–3 Sundays: <open slots in a few words>
## Callings: review the board (link)
## Individuals & families
- <neutral labels only>
## Youth            (only if something needs a decision)
## Calendar         (1–2 items needing action, not a list of events)
## For ward council (only when ward council is today or next week)
Closing prayer: <name>
```
The bishop presides and conducts bishopric meeting; don't list a conductor or flag one as missing.

### Midweek bishopric meeting
File name: `Midweek Bishopric Agenda - YYYY-MM-DD`
Same shape, even shorter: prayers line, Callings (link), Individuals & families, Sunday prep (1–2 bullets), anything special, closing prayer.

### Ward council
File name: `Ward Council Agenda - YYYY-MM-DD`
The audience is broader (organization presidents, sometimes missionaries and others), so this agenda is coordinative and less sensitive.
```
# Ward Council
<date> · <time> · Presiding: <bishop> · Conducting: <name>
Opening prayer: <name> · Spiritual thought: <name>
## Individuals & families           (first, and the most time)
- How can we help ___?
## Missionary report                (if full-time or ward missionaries attend)
- ___
## Last time's assignments           (a few words each)
## Upcoming events                   (2–4 that need coordination)
## Discussion                        (1–2 items, each tagged with a 29.2.5 focus:
                                      living the gospel · caring for those in need ·
                                      inviting all · uniting families)
## New assignments
- ___ · ___
Closing prayer: <name>
```
If time is short, cut events and discussion first, never individuals.

## Making the document

- If the config names a Google Drive folder and you have a Drive connector, create a native Google Doc there (uploading simple HTML with an `h1` title, `h2` sections and short `ul` lists converts cleanly). If a doc with the same name already exists, update it instead of making a second one, and ask first if someone else has edited it.
- Otherwise, make the agenda as a document in the conversation (or a doc artifact) that the user can copy or export.
- Styling: follow `config → Agenda style`. Default: a clean sans-serif, a bold title, a gray subtitle line (date · time · note), small bold labels for roles, short section headings, one-line bullets, the callings link as a real hyperlink.
- If you can, render or export the finished doc and look at it before replying. It must fit one page.
- Don't share the document unless the user asks.
