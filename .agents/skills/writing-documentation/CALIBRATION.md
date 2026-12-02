# Testing an instruction change

Use when an edit to a skill or prompt needs evidence that it changed behaviour.

- Start from a real failure or a durable correction. Change one line; name what must stay unchanged.
- Test three tasks: the natural request, the nearest collision (a task the old wording could wrongly trigger), and a case where the skill must stay unused.
- Run the old and new text on the same task, model and context. Only the candidate differs.
- Score the first answer before any follow-up. Coaching invalidates the evidence.
- Judge decisions, not wording. Separate the effect from task ambiguity and missing context.
- One run is weak evidence; repeat when the call is close.
- Report the baseline and the delta. Keep a line only if its removal restores a named failure.
