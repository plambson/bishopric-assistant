# Bishopric Assistant

A [Claude](https://claude.ai) skill that works as a bishopric executive secretary. It builds one-page bishopric and ward council agendas, writes sacrament meeting conducting notes, and tracks callings, using your ward calendar, the General Handbook and the tools your ward already uses.

For bishoprics of The Church of Jesus Christ of Latter-day Saints.

> **Unofficial.** This project is not produced, sponsored or endorsed by The Church of Jesus Christ of Latter-day Saints. Always follow the current [General Handbook](https://www.churchofjesuschrist.org/study/manual/general-handbook) and your bishop.

## What it does

| Ask Claude | You get |
|---|---|
| "Make the agendas for Sunday" | A one-page bishopric agenda (and a ward council agenda on council weeks), built from your calendar, callings board, speaker schedule and last week's agenda |
| "Conducting notes for Sunday" | Announcements, hymns and ward business, ready for the conductor |
| "New calling: Primary teacher, Sarah Jones, Bro. Smith extends" | A calling card with the General Handbook 30.8 Chart of Callings details, what to cover when extending, links to the calling's guide, and a "don't forget" checklist |
| "Jones accepted" | The card moves to *Present Sunday*, with a flag if it's sustained in a quorum or class instead of sacrament meeting |

It was built around a few rules that bishoprics care about:

- **One page.** The agenda is for running a short meeting, not a report. Callings are reviewed live on the board, not copied onto the agenda.
- **Privacy first.** Neutral labels only ("follow up", "visit"). Never worthiness, health, finances or interview content. Callings stay confidential.
- **No guessing.** It never invents hymns, events, speakers or handbook citations. It looks the handbook up live and lists what's missing as *Gaps*.
- **It asks before carrying things over.** Items that look open in your sources may already be settled.

## Works with

Everything is optional except Claude itself. The more of these you connect, the more it can do on its own:

- **Ward calendar.** The Church calendar subscribed in Google Calendar, plus the Google Calendar connector.
- **Callings tracker.** A Trello board (Trello connector) or a spreadsheet. If you don't have one, it suggests a simple six-stage pipeline.
- **Speaker schedule.** Any speaker app or connector, or a spreadsheet.
- **Ward website or program page.** Used for hymn numbers and announcements.
- **Google Drive.** Agendas are saved as Google Docs in your folders. Without it, agendas are made right in the chat.

## Install

### Claude apps (claude.ai, desktop, mobile)
1. Download `bishopric-assistant.zip` from the [latest release](../../releases/latest).
2. In Claude, go to **Settings → Capabilities → Skills** and upload the zip. (Skills must be enabled for your account. Menu names can change; see Anthropic's help center if you can't find it.)
3. Start a chat and say **"Set up the bishopric assistant."** Claude will ask about your bishopric, meeting schedule and tools, then give you a personalized copy of the skill to upload in place of the original.

### Claude Code
```bash
git clone https://github.com/plambson/bishopric-assistant
cp -r bishopric-assistant/skills/bishopric-assistant ~/.claude/skills/
```
Then ask Claude to set it up, or copy `references/ward-config.template.md` to `references/ward-config.md` and fill it in yourself.

## Your ward's settings

Everything specific to your ward lives in one file, `references/ward-config.md`: the bishopric's names and stewardships, meeting times, where your calendar, board and agenda folders are, and your announcement rules. The skill reads it first every time.

That file is in `.gitignore`. If you fork this repo, **don't commit your filled-in config to a public fork**: calendar IDs, board links and folder IDs can expose ward information.

## Privacy

Member names pass through Claude and through whatever apps you connect. Keep sensitive matters out of your sources entirely (calendar descriptions, card descriptions, shared docs); the skill strips sensitive detail from what it writes, but it can't control what's already in your tools. Follow the Church's and your stake's guidance on handling member information.

## Repository layout

```
skills/bishopric-assistant/
  SKILL.md                          routing, setup, shared rules
  references/agendas.md             bishopric and ward council agendas
  references/conducting-notes.md    sacrament meeting conducting notes
  references/callings.md            calling and release cards
  references/ward-config.template.md
  examples/                         sample agenda and notes (fictional names)
```

## Contributing

Issues and pull requests are welcome, especially:
- support for other trackers or calendars
- adjustments for branches, YSA wards and stakes (high council, stake presidency agendas)
- corrections where a handbook section has changed

Please use fictional names in examples and never include real member information.

## License

[MIT](LICENSE)
