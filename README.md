# SecurityTeamLabs

A Python command-line lab that reviews sign-in activity using synthetic data.
It flags events with five or more failed attempts, groups alerts by system and
sign-in type, and reports what the evidence establishes and what remains unknown.

## Run the demo

From the project folder, run:

```bash
python3 watcher_lab.py expected_sign_in.json practice_events.json
```

The demo processes five events and flags four for review. Two web sign-in alerts
for `practice-server` are grouped together. The sample records an expected
successful web sign-in for that server. The outcomes for its SSH alerts and
the laptop's web alerts remain unknown.

The script writes a dated report to `reports/`.

## Walk through a sign-in investigation

Start with the bundled synthetic capture. It uses a fictional host and contains
no real sign-ins or credentials.

```bash
python3 watcher_lab.py "Review these sign-ins" examples/synthetic-sign-ins.xml
```

The review should report six failed sign-ins and one later successful sign-in.
The capture leaves open whether the attempts and the success came from the same
person. For this walkthrough, enter `1` to choose **Investigate further**. For the
reason, enter `Verify whether the later sign-in was expected.`

List open reviews, then reopen the one you just saved:

```bash
python3 watcher_lab.py "Show open reviews"
python3 watcher_lab.py "Resume an open review"
```

If prompted, select the report whose name begins with `synthetic-sign-ins_`.
Its history should show the original decision and reason. Press Return at the
decision prompt to keep the current status. Reports are generated locally in
`reports/`.
