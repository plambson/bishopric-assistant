# Sacrament meeting conducting notes

Goal: the bishopric member conducting can run sacrament meeting from one short note. If the ward's speaker schedule already shows speakers and prayers to the conductor, the notes hold **only what gets announced**: announcements, hymns and ward business. Otherwise, add a short program order (presiding, prayers, speakers) at the top.

Offer conducting notes whenever you build a Sunday agenda.

## Sources

- **Hymns and music staff:** the ward program page or website named in the config, or the user. This is usually the only reliable source for hymn numbers. If it hasn't been updated for that Sunday (wrong date, last week's hymns), write `Hymns: TBD` and flag it. **Never guess hymns.**
- **Meeting type and program:** the speaker schedule. Fast Sunday and conference Sundays change the program.
- **Ward business:** the callings tracker's "present Sunday" items. Only releases and sustainings presented in sacrament meeting; youth quorum and class presidencies are presented in the quorum or class (GH 10.4.1, 11.3). Releases before sustainings. If none: `None today`.
- **Announcements:** dated events in the next ~2 weeks that the whole congregation should hear, from the website and the calendar: ward activities, baptisms, fast Sunday, devotionals, ward parties, stake events open to everyone. If the user passes along announcements from the bishop, put them first in the bishop's own wording.

### Leave out of announcements
- Leadership meetings, stake leadership items, building reservations and cleaning assignments.
- Private uses of the building, even when a calendar files them as ward activities. If you can't tell whether an event is ward-sponsored, ask; if no one can answer, leave it out and list it under Gaps as "not announced: confirm if ward event".
- Standing, undated items that repeat every week on the program or website, unless the user asks or it's new this week.
- Recurring meetings (e.g., teacher council) except on the Sunday they actually meet.
- Anything the config's announcement rules exclude (some wards don't announce youth activities to the whole ward).
- Use the current bishopric's names even if a website still shows old ones, and flag the stale website.

## Format (plain text, no markdown)

```
ANNOUNCEMENTS
• <bishop's announcements first, if any>
• <4–6 short bullets, dated ward-wide events only; end with the next special Sunday>

HYMNS
Opening: #<n> "<title>"
Sacrament: #<n> "<title>"
Rest: #<n> "<title>"   (only if listed)
Closing: #<n> "<title>"

WARD BUSINESS
Releases: <name>, <calling>
Sustainings: <name>, <calling>
(or: None today)
```

## Where to put them

- If the ward's speaker app or connector has a notes field for the meeting, read it first, keep anything someone else added by hand, then write the full notes.
- Otherwise give the notes in chat (ready to paste into a text to the conductor) or add them to the bishopric agenda doc.
- Then reply with a short **Gaps** list: missing prayers, hymns not posted, mismatches between the website, calendar and speaker schedule, events you weren't sure were ward-sponsored.
