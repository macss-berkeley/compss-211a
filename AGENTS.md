# Notes for coding agents

## Who reads what you write

Everything under `docs/`, `lab/`, `homework/`, `lessons/`, plus `README.md` and
`SETUP.md`, is read by students. They have never seen the conversation, brief,
or instructions that produced the material. Write every sentence for that reader.

## Do not let the brief leak into the material

A requirement you were given is not a fact to tell the student. These sentences
were removed from the repo because they restated the brief instead of serving the
reader:

- "They use the same vocabulary as the Friday quizzes and labs."
- "Ungraded." (as a chip and a footer)
- "The questions are original to this course; their topics follow common analyst-interview patterns."
- "The message layout now matches the slides."
- "Each lesson code cell has one line."
- "These are real model responses, not synthetic labels."
- "This earlier format activity ... is outside the required relational-data lesson."

Specifically, do not write:

- **Requirements restated as facts.** "Uses the same terms as the lecture",
  "kept short", "original", "matches the lab", "follows the course style".
- **Design rationale.** "Small examples so that...", "deliberately", "by design",
  "on purpose", "to keep this short". If a choice needs a justification, put it
  in the commit message or in your reply to the instructor, not in the page.
- **Compliance signalling.** Lists of what the page avoids or does not contain,
  and disclaimers nobody would have asked for.
- **Revision history.** "Now", "earlier version", "first version", "updated",
  "no longer", "as requested", "this version". The student sees only the current
  file.
- **Brief vocabulary.** "Workflow", "patterns", "coverage", "alignment",
  "learning objective", "supplied", "synthetic" when plain words exist
  ("steps", "made-up", "the code is written for you").
- **Lesson-plan voice.** "Students then adapt...", "the student's function".
  Address the reader as "you".

The test: would this sentence mean anything to someone who never saw the
instructions? If not, delete it.

What does belong: whether an account or API key is needed, where data came from
and when it was downloaded, what is saved or sent and where, the license, and
pointers to related course material.

## Before you finish

Reread the places where leaked text accumulates: page headers and footers,
intro paragraphs, "About" boxes, chips and badges, `<noscript>` text, feedback
strings in JavaScript, the first markdown cell of every notebook, and code
comments in notebooks. Also check that cross-references still hold: a sentence
like "Lab 8 has the first version of this function" becomes false when Lab 8
is rewritten.
