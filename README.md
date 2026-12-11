# PHYS 211 Research Observation Tool

Sister tool to the PHYS 211 Group-Work Coding Tool (`problemtype`). Same NetID and setup screens, room map,
TA position tracking, notes, live log and autosave — but there are no problem types or 1-minute table turns: a
timer runs for the whole session and each student is coded with what they did, whenever the observer sees it.

**Live site:** https://htm5848.github.io/cps_observation/

## Run it
- Use the live site (works on iPad, phone and laptop), or open `index.html` in a browser.
- No backend: work autosaves to the device so an accidental reload can be resumed. Pushing to `main` updates the
  live site through GitHub Pages in about a minute.

## Codes
| Mark | Meaning |
|------|---------|
| C | Called out TA |
| F | Asked follow-up question |
| Q | Was quiet |

Edit `CODES` in `js/main.js` to change the wording. Edit `TA_ROSTER` for a new semester.

## Timer and counting
- The timer starts when the observation starts and runs until **End & Export**. There are no table turns.
- **Every code tapped counts once.** Coding a whole table counts once for each student at it. Each seat shows the
  student's latest code; it gets a dashed outline if it hasn't been coded for 5 minutes.

## Using it
- The front of the room is the top; tables are in 2 columns × 3 rows by default, numbered down the left column first.
- Use the **− / +** on each table to change how many students sit there (1–10). Tap the table itself to code everyone at once.
- Tap a student to open the panel: the three codes, a notes box, an optional label and that student's history.
- **TA position:** tap the empty space around a table (or the front strip) whenever the TA moves.
- The **live log** lists every code, note and TA move, newest first; tap **×** to undo an entry.

## Exports (End & Export)
All three can be downloaded again from the done screen. On a laptop they download automatically; on iPad the CSV
downloads first, then tap the PDF and PNG buttons (iPad allows one download per tap).
- **CSV:** session details, codes, the full timestamped coding log (with the TA's position at each code), notes,
  whole-class / per-table / per-student counts and percentages, the TA position log, TA time by table, and student
  behavior with vs. without the TA at the table.
- **PDF report** (`…_report.pdf`): whole-class shares of each code, a bar per table, a per-student count table, a room map of
  where the TA spent time, and per-table TA time with student behavior when the TA was there vs. elsewhere. Built in the
  browser with the bundled jsPDF library (`js/vendor/`, MIT licence).
- **PNG** (`…_TA_positions.png`): a large room map of the TA's positions — one numbered dot per position (number = order,
  size = how long the TA stayed, color = when) and the TA's total time under each table.
