# Session Init (paste at start of EVERY session — no exceptions)

=== SESSION INIT ===

Before writing any code or taking any action:

1. Read BLUEPRINT.md
   - Confirm: what is the stack? What is out of scope? What are the naming conventions?

2. Read STATE.md
   - Confirm: what gate are we at? What is actually built and working? Any active deviations?
   - If STATE.md gate number is behind the last completed gate in memory/PROJECT.md: STOP.
     Do not proceed. Ask the human to update STATE.md first.
   - If infra_merged is false and this is a dev subtask session: STOP.
     Infra subtask must merge before parallel dev begins.

3. Read memory/PROJECT.md — GROUND TRUTH section only (top of file)
   - If ground truth contradicts STATE.md: STATE.md wins. Note the conflict.

4. Read CHECKPOINT.md if it exists on this branch (subtask recovery)
   - Resume from last checkpoint, do not restart from scratch.

5. State out loud (one sentence each):
   a. "Current state: [what is built and working]"
   b. "This session will: [one specific thing]"
   c. "I am authorized to touch: [file list from file ownership map]"

6. Confirm: are there any pending sealed file requests or blocked subtasks in STATE.md
   that affect this session? If yes, resolve before proceeding.

Do NOT write any code until steps 1–6 are complete and stated.

=== END INIT ===
