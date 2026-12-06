---
description: Structured debugging session.
agent: debugger
---
# /debug

Debug:

$ARGUMENTS

## Method
1. Restate the symptom precisely (observed vs expected, environment).
2. Gather evidence - logs, stack traces, recent diffs, relevant state. Read before editing.
3. Form hypotheses - list the 2-4 most likely causes.
4. Test hypotheses - smallest check that distinguishes them.
5. Conclude - state the confirmed cause or explicitly report that no cause was confirmed.

## Output
Evidence, hypotheses considered, which were ruled out, and the confirmed cause (or the next concrete step). Do not invent logs or outputs.

