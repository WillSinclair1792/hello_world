# Rehearsal Room

A practice room for speaking clearly, contributing in meetings, and connecting with
people. One self-contained HTML file — no build step, no server, no accounts.
Open `index.html` in a browser and it runs.

## What it does

The core of the app is a **markup engine**. You answer a prompt the way you would
say it out loud, and the app marks your draft up like a proofreader: filler struck
through, hedges struck through, corporate jargon wavy-underlined with the plain word
offered, passive constructions dotted. It scores the draft out of 100, tells you
specifically what to change, and shows the same answer mechanically tightened so you
can see how much of it was carrying nothing.

Everything else is built around that.

| Mode | What you practise |
| --- | --- |
| **Sharpen** | 24 prompts across status updates, disagreement, explaining, career, hard conversations and social situations. Each has a framework (PREP, BLUF, SCQA, STAR), a coaching note, a countdown timer, and a strong model answer to compare shape against. |
| **Speak Up** | A pre-meeting prep card (one point, one question, when you will say it), twelve borrowed entry lines, and a contribution log with a 12-week heatmap. |
| **Small Talk** | Eight scenarios with opener analysis — open vs closed questions, length, whether it is about them. A six-rung question ladder from weather to meaning, and a story bank. |
| **Persuade** | An ask builder that assembles and audits a pitch against six checks, eight influence tactics with drills, and seven objections to practise responding to. |
| **Present** | A talk-spine builder that turns a thesis and three points into a structured outline, a rehearsal clock with a 110bpm pace pulse, and seven delivery drills. |
| **Connect** | A people log that tracks what matters to each person and flags who is overdue, plus ten questions that go somewhere. |
| **Progress** | Streak, reps, average clarity, a trend line across your last 40 markups, and — most usefully — a ranked list of the words *you personally* lean on. |

## How the analysis works

No model calls, no network. It is a lexicon and a set of heuristics, all local:

- **Cut categories** (filler, hedge, self-diminishing, intensifier) are struck through
  and removed in the tightened version.
- **Jargon** is flagged with a plain-word replacement from a swap table.
- **Passive voice** is detected approximately and marked, not cut.
- **Buried lead** fires when the first sentence opens weakly, hedges, or runs past
  32 words before arriving anywhere.
- **Score** penalises both the volume of cuttable words and their *density*, so a
  short sloppy answer is not rewarded for being short. Long sentences, passive
  constructions and overshooting the target length all cost.

Every one of the 24 built-in model answers scores 80+ against this engine, which is
the regression test for false positives.

## Privacy

Everything is kept in `localStorage` in your own browser. Nothing is uploaded. The
Progress screen has a button to copy all of your data out as JSON, and one to wipe it.

## Notes

- Where the browser supports it (Chrome, Edge), a **Dictate** button transcribes your
  spoken answer straight into the box — fillers intact, which is the point. It hides
  itself where unsupported.
- Light and dark themes both ship, following your system setting, with a manual
  override in the top bar.
