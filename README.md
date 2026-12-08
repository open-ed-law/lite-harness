# Lite Harness — AI agents for legal work

A free, self-paced practical course, about three hours long. You run a real AI
agent over a real-looking legal matter, then make its work better by writing
down what a lawyer knows.

**You will not write any code.** You edit one file, `skill.md`, in plain English.
The agent runs inside a very small harness — about 300 lines of plain Python —
that you can read, run, break and take apart.

---

## Why this course exists

It starts from three premises:

1. **AI systems are powerful and can do real legal work now**, and they are
   capable of doing unsupervised legal work to the betterment of society.
2. **Humans must remain accountable** for all legal work.
3. So, to take the opportunity in (1) within the limit of (2), **humans must stay
   in control of the design, maintenance and quality assurance** of the AI
   systems that do that work.

Law schools and the apprenticeship model rarely teach those systems skills. This
course gives you a building environment in which to start learning them.

## What you will learn

- **An AI model and an agent harness are two separate things.** The model reads
  text and writes text. The harness decides what it reads, what it remembers and
  what it can do.
- **The harness is the process by which an AI system does work**, and every
  harness has its own strengths and weaknesses.
- **Lawyers can, and should, control and audit the systems that do legal work.**
  You do it in this course by writing the instructions, checking the transcript,
  reading the agent's memory and scoring its output.

---

## The idea in one picture

```
   skill.md ─────────────┐                    the agent asks for:
   (what you write)      │
                         ▼                    read_document(filename)
   brief.md ───────►  ┌──────────────┐  ───►  remember(note)
   documents/ ─────►  │   THE LOOP   │  ───►  done(reason)
   memory.yaml ────►  │  (5 turns)   │  ◄───
                      └──────────────┘        and the harness does them
                            │
                            ▼
                    the work product
```

The harness is deliberately simple. It knows how to run a loop, open a file and
write a note. It knows nothing about law — there is a test that fails if a word
like "clause" appears in its instructions. Every piece of legal judgement in the
system comes from `skill.md`, and you write that.

**Fair warning.** Run it with the skill file empty and the output will be good.
This is a very capable model. The course is not about rescuing a broken machine.
It is about finding the difference between an answer that looks professional
and one that is fit to send — and writing that difference down.

---

## The course

Work through the parts in order. The slides walk you through parts 1 to 8 and
point you to the right file at each step.

| Part | What you do | Time | Material |
|---|---|---|---|
| **1 · Why** | What an AI agent is, and who controls it | 10 min | [Slides](docs/slides.pdf) 3–4 |
| **2 · Set up** | Accounts, an API key, the workspace, a check | 20 min | **[START-HERE.md](START-HERE.md)** · [one-page PDF](docs/setup-instructions.pdf) |
| **3 · The task** | The three problems, and how to score an answer | 15 min | Slides 7–12 · [the scorecard](docs/02-what-good-looks-like.md) |
| **4 · How it works** | The model, the harness, the loop, tools, memory, the skill file | 30 min | Slides 13–21 · [how the harness works](docs/00-how-the-harness-works.md) · [animated explainer](docs/agents-in-motion.html), sheets 1–2 |
| **5 · First run** | Run problem 1 with the empty skill file, and score it | 20 min | Slide 22 |
| **6 · The exercise** | Improve `skill.md` one change at a time, re-run, re-score | 60 min | Slides 23–24 · [writing a skill](docs/01-writing-a-skill.md) |
| **7 · Reflect** | Compare with a worked example. What could you not write down? | 20 min | Slides 25–28 · [compare and reflect](docs/03-compare-and-reflect.md) |
| **8 · Going further** | Problems 2 and 3, orchestration patterns, your own matter | Open | Slide 29 · [animated explainer](docs/agents-in-motion.html), sheets 3A–3E |

**The slides** are in [`docs/slides.pdf`](docs/slides.pdf), which opens on GitHub,
and [`docs/slides.html`](docs/slides.html), which opens in a browser.
**The animated explainer**, [`docs/agents-in-motion.html`](docs/agents-in-motion.html),
needs a browser. In a codespace, right-click the file and choose **Show
Preview**. On your own computer, open it from the folder you cloned.

Print [the scorecard](docs/02-what-good-looks-like.md). You will use it on every run.

---

## Running the agent

Once you are set up:

```bash
python3 run.py --check     # test that everything works
python3 run.py             # see the three problems
python3 run.py 1           # run the agent on problem 1
python3 run.py 1 --fresh   # ... starting from an empty notebook
python3 run.py 1 --think   # ... showing all of the model's reasoning
```

A run takes 90 seconds to two minutes and uses about 45,000 tokens.

---

## The three problems

| # | Folder | Matter |
|---|---|---|
| 1 | `problems/1-dispute` | A supplier delivered a software platform four months late. Advise the client. |
| 2 | `problems/2-transaction` | A due diligence finding appears two weeks before signing. Advise the deal team. |
| 3 | `problems/3-compliance` | HR wants to switch on an AI CV screening tool. Advise the Chief People Officer. |

Everyone starts with problem 1. Each folder contains:

```
brief.md      what the client wants          (read it; do not edit it)
documents/    the matter file                (the agent reads these)
skill.md      >>> THE ONLY FILE YOU EDIT <<<
output/       what the agent produced        (created when you run it)
```

---

## What is in this repository

```
START-HERE.md         setting up (part 2)
run.py                the button you press
harness/              the harness itself, about 300 lines of plain Python
  loop.py               the loop
  memory.py             the notebook (memory.yaml)
  tools.py              the three things the agent can do
  model.py              talking to the AI model
  ui.py                 printing to the screen
problems/             the three matters
docs/                 the course material
  slides.pdf/.html      the slides that walk you through the course
  setup-instructions.pdf  the setup steps on one printable page
  agents-in-motion.html animated explainer: chat, agent, orchestration
  00-03 *.md            the readings
  worked-examples/      a strong skill file, and two outputs to compare
  facilitator-guide.md  for anyone running this as a live workshop
.env                  your API key (never leaves your machine, never committed)
```

There is nothing to install. The harness uses only what comes with Python.

**Teaching with it?** [`docs/facilitator-guide.md`](docs/facilitator-guide.md)
has a three-hour run sheet, what to expect from the model, and what to do when
things go wrong.

---

*All matters, parties, documents and events in this repository are fictional and
were written for teaching. Nothing here is legal advice.*
