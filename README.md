# PHYS 211 Research Observation Tool

Sister tool to the PHYS 211 Group-Work Coding Tool (`problemtype`). Same NetID and setup screens, room map,
manual 1-minute table turns, TA position tracking, notes, live log and autosave — but instead of the 0–5
collaboration scale and problem types, each student is coded with what they did during the table's minute.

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

## 1-minute table turns (manual, time sampling)
- The bar above the map shows the **next table** (‹ › to choose another). Tap **Start 1 minute ▶** and code the students
  at the highlighted table while the minute counts down; **■ Stop** ends it early.
- After one minute the tool **stops and waits** — nothing happens until you start the next table.
- Each turn starts with that table's seats blank.
- Each minute gives **one observation per student** at that table: the last code given that minute. Codes given to a table
  outside its minute are kept in the log but not counted (the side panel offers to start that table's minute).
- A turn shorter than 30 s with nothing coded is not kept.

## Using it
- The front of the room is the top; tables are in 2 columns × 3 rows by default, numbered down the left column first.
- Use the **− / +** on each table to change how many students sit there (1–10). Tap the table itself to code everyone at once.
- Tap a student to open the panel: the three codes, a notes box, an optional label and that student's history.
- **TA position:** tap the empty space around a table (or the front strip) whenever the TA moves.
- The **live log** lists every code, note, turn and TA move, newest first; tap **×** to undo an entry.

## Exports (End & Export)
- **CSV:** session details, codes, every 1-minute turn, one row per student per turn, the full coding log (marking which codes
  counted), notes, whole-class / per-table / per-student counts and percentages, the TA position log, TA time by table, and
  student behavior with vs. without the TA at the table.
- **PDF report** (`…_report.pdf`): whole-class shares of each code, a bar per table, a per-student count table, a room map of
  where the TA spent time (dot size = how long, color = when), and per-table TA time with student behavior when the TA was
  there vs. elsewhere. Built in the browser with the bundled jsPDF library (`js/vendor/`, MIT licence). On iPad, tap the report
  button on the done screen.
