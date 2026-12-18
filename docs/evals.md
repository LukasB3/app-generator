# Measuring the agent

```sh
node dist/eval.js --variant baseline --reps 2   # on the server, as the service user, with orchestrator.env loaded
```

This builds the 16 requests in `orchestrator/evals/cases.json` with the real pipeline: the same agent, key proxy, checker and browser check as the website. Nothing is published and no table is created, and the builds count against none of the site's limits. For every build it writes down whether an app came out, whether that took the repair round, what the browser check found, how long each step took, what it cost as the key proxy counted it, and which model answered, and it keeps the app with a picture of it at phone and desktop size.

A change to the instructions, the bundled libraries or the model is a second variant (`v1`, `v2`, …) over the same requests, and it is measured before the website gets it: root puts the candidate's image and model on trial in `/etc/app-generator/sandbox-trial.conf`, and `--trial` (with `--libs` for candidate libraries) has the eval run build with those while the website keeps building with its own. The numbers are compared directly; for looks, a person sees the pictures of both variants side by side without being told which is which.

## What it showed

Runs of 13 and 14 November 2026, when the agent's instructions were rewritten and fonts and icons were bundled:

| Variant | Built | At the first try | Median build time | Median cost | Median app size |
| --- | --- | --- | --- | --- | --- |
| Instructions before, Sonnet 5.5, each request twice | 32 of 32 | 32 | 25 s | $0.05 | 6.8 kB |
| Instructions now, Sonnet 5.5, each request twice | 32 of 32 | 29 | 44 s | $0.10 | 12.8 kB |
| Instructions now, Opus 5.5 at low effort, each request once | 16 of 16 | 13 | 58 s | $0.20 | 14.2 kB |

Times are without publishing, which adds about half a minute. The builds that were not built at the first try had findings from the browser check, and the agent cleared them in its one repair round.

The rates say little, since every variant built every request. What decided was the blind comparison, done by the author on the pictures of one build per request. The new instructions were preferred for 12 of the 16 requests, the old ones for 3, with 1 tie. Between the two models Sonnet 5.5 was preferred for 8 requests and Opus 5.5 for 2, with 6 ties. At its default effort Opus built the richest apps, but took two to three and a half minutes for each, past the target of two minutes for a build, so it was compared at low effort.

One judge, 16 requests and one or two builds each: enough to choose between these variants, not enough to say how large the difference is. After these runs one sentence on colour was added to the instructions and the browser check learned to report an error message that an app shows itself; a run of six requests with that version built 12 of 12.
