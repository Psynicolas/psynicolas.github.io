# Taxonomy Tagging Workbench (demo)

A small, self-contained demo of an approach to **evaluating AI-assisted tagging of learning content** against a content taxonomy.

The focus is not the tagging itself but the question behind it: *how do you know whether automated tags are good enough?*

All data in this demo is fictional: the products ("Aurora"), courses, taxonomy and expert tags are invented. Model responses are pre-recorded, so the demo runs offline with no API key.

## What it shows

1. **Setup.** A taxonomy with five scored dimensions (content type, product, level, role, subject domain), editable tagging rules, and run settings: maximum roles, maximum domains, and whether level is set by a fixed rule or by the model. Each configuration gets a fingerprint.
2. **Courses.** Eight fictional courses, each tagged independently by three fictional experts, with the consensus (tags chosen by at least two of three).
3. **Run.** Courses are tagged one at a time. The rules are applied live to the recorded model responses, and every course is validated and flagged. Runs can be exported as JSON or CSV.
4. **Evaluate.** Agreement is computed live in the browser:
   - tool vs expert consensus
   - tool vs each expert
   - expert vs expert, as the realistic ceiling

## Method in brief

- **A reference with several experts**, not one, and a consensus that is stricter than any single expert.
- **Measure expert agreement first.** A tool that agrees with each expert at least as much as experts agree with each other behaves like one more expert.
- **Take rule-based decisions out of the model.** If something follows a fixed rule (here, level from the learning path name), apply it in code.
- **Make every run reproducible**, with a stored configuration and fingerprint.
- **Change one thing at a time**, and fix success criteria before running.
- **Read low scores as a signal about definitions.** Dimensions with decision rules reach high agreement; dimensions with descriptions only do not, for people or for tools.

## Metric

Agreement = shared tags ÷ all distinct tags used by either side, pooled over courses. Missing and extra tags both lower the score.

## Run it

Open `index.html` in a browser. There is no build step, and no dependencies besides two web fonts.

## Possible extensions

- A live mode that calls a model API with the user's own key.
- Bootstrap confidence intervals over courses.
- Stability between repeated runs of the same configuration.
