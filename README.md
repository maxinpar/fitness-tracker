# Fitness Tracker

A 12-week training and fat-loss tracker that pulls daily health data from Garmin automatically and turns gym logs into a progressive-overload plan.

Single user, runs on a laptop, used from a phone on home Wi-Fi.

## What it does

- **Today view.** Steps, sleep, resting heart rate and weight for the day, against the plan's targets.
- **Gym logging.** Log every set; the app prescribes the next load from the current phase of the plan (ramp, build, deload, sharpen) and each exercise's reference weight.
- **12-week plan.** Weekly target weight, load percentage and focus, seeded from a single SQL file.
- **Progress.** Weight trend, training volume and progression per exercise.
- **Weekly check-in and journal.** A Sunday review of the week, plus free-form notes.
- **Garmin sync.** A scheduled job pulls steps, sleep, resting HR and weight from Garmin Connect every morning into a CSV log (the source of truth) and upserts it into the database, keeping manual corrections.

## How it works

```
Garmin Connect ──(daily 08:00 sync)──► garmin_sync.py ──► PostgreSQL ◄── Flask app (tracker/) ◄── phone browser
```

| Layer | Stack |
|---|---|
| Web | Python, Flask, Jinja templates |
| Data | PostgreSQL (6 tables: `daily`, `exercise`, `gym_session`, `set_log`, `weekly`, `plan`) |
| Sync | `garminconnect` library, Windows Task Scheduler |

## How AI was used

Built with **Claude Code** from a plain-English brief: the programme, the goals and how I wanted to use it at the gym. I acted as product owner, and Claude designed the schema, wrote the app and the Garmin sync, and iterated on the screens as I used it each week.

A [`CLAUDE.md`](CLAUDE.md) file gives the AI its working context: project layout, how to run things, and guardrails such as a read-only database role for queries and never printing credentials. Most commits are co-authored with Claude.

## Run it locally

```sh
pip install -r requirements.txt
cp tracker/db_config.example.json tracker/db_config.json   # add your Postgres password
python tracker/setup_db.py                                 # creates tables and the 12-week plan
python tracker/app.py                                      # http://localhost:5055
```

Garmin sync: `python garmin_sync.py --setup` once, then `python garmin_sync.py` (or schedule it daily).
