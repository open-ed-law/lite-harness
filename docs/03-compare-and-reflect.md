# Compare and reflect — and where to go next

*Parts 7 and 8 of the course. Do this after you have improved your skill file
for problem 1 at least four or five times.*

---

## Part 7 · Reflect

### 1. Get one clean, scored run

Stop editing. Run problem 1 once more with `--fresh` and score the answer against
[the scorecard](02-what-good-looks-like.md). Write down three numbers:

- your score for the **first** run, with the empty skill file;
- your score for this **last** run;
- the **one instruction** that moved the number most.

If you can, also say which instruction you were proudest of that made no
difference at all. There usually is one.

### 2. Compare with the worked example

Now open [`worked-examples/1-dispute-skill.md`](worked-examples/1-dispute-skill.md).
It is a strong skill file for problem 1, with notes on what each instruction is
for.

1. Copy its skill block into `problems/1-dispute/skill.md` (keep your own version
   somewhere first), run it with `--fresh`, and score the result.
2. Then ask the better question: **what is in mine that is not in this one?**

There are also two saved outputs for problem 1, one from the empty skill file
and one from the worked example. Score both before you read the notes on them:

- [`sample-A-empty-skill.md`](worked-examples/sample-A-empty-skill.md)
- [`sample-B-worked-skill.md`](worked-examples/sample-B-worked-skill.md)

### 3. The instruction that does not stick

Most people hit this during the exercise without naming it. They ask for
something, run it, and do not get it — however firmly they phrase it.

The worked example has a case of it. It says *"Say what the counterparty will
argue"* inside a list of analysis steps. In testing, the output reasoned about
the other side throughout, but never produced a labelled passage putting the
other side's case at its strongest. Meanwhile the list of required headings
next to it landed every time.

The difference is not emphasis. It is this:

> **Instructions that specify a visible structure land. Instructions that
> specify a behaviour get approximated.**

A required heading either appears or it does not, and its absence is obvious. A
behaviour can be satisfied approximately, and approximately is what you get.

**Try it:** make that instruction stick. Promote it to a required heading, give
it a word count, or move it — then check whether the section that appears is
doing the work, or whether you have only got the label. Both outcomes are worth
knowing.

When an instruction is being ignored, the first question is not *"how do I say
it more firmly?"* It is *"have I asked for something whose absence would be
visible?"*

### 4. Two questions

Write your answers down. The first is the warm-up. The second is the course.

1. **What did you write down that made the biggest difference?** It will almost
   certainly be procedural: a reading order, named traps, required headings,
   negative rules. Notice that none of that is law.

2. **What did you know that you could not write down?** Take your time. What
   usually surfaces: judging what the client actually wants as against what they
   asked for; how hard to push a weak argument; knowing which sentence in the
   file is the important one; deciding to tell a client something they do not
   want to hear.

Everything on your first list is now a file. It can be copied, it can run at
three in the morning, and it does not get tired. That part of legal work has
changed for good.

The second list is the judgement that lawyers are paid for. Most lawyers have
never had to say out loud what is on it. You just did, by trying to automate
the work and watching exactly where that stopped working.

### 5. Questions for discussion

Good to think through alone, better with someone else.

1. The skill file is wrong, so the advice is wrong. Who is liable: the author,
   the firm or the model provider? Does it change if the file was bought in?
2. A firm's method can now be a text file, and anyone can copy a text file. What
   happens to the value of a firm's know-how?
3. The agent read five documents. What breaks at fifty thousand?
4. Nothing in this system checks whether the answer is *true*. What check would
   you add, and who signs it off?
5. You sent fictional documents to an external model provider. What would you
   need to establish before doing that with a real client file? (Problem 3 is
   about exactly this kind of question.)

---

## Part 8 · Going further

### Problems 2 and 3

Use what you learned on problem 1:

```bash
python3 run.py 2
python3 run.py 3
```

Start each from its near-empty skill file. Run it once, score it, then improve
it. Some of what worked for problem 1 will transfer, and some will not: notice
which. In problem 2 the client's questions are in a document, as in problem 1.
In problem 3 the question is in the brief, but whether it is the right question
is for you to judge.

### Orchestration: beyond one loop

The harness in this course is the simplest pattern there is: one model, three
tools, at most five turns. Real systems combine models in larger patterns.
Open [`agents-in-motion.html`](agents-in-motion.html) and watch sheets 3A to 3E:

| Sheet | Pattern | Who decides the next step |
|---|---|---|
| 3A | A loop led by one model | The lead model, after every step |
| 3B | A graph (acyclic or cyclic) | The code |
| 3C | A swarm | Each agent, when it hands off |
| 3D | Hub and spoke | The hub |
| 3E | All four compared | — |

For each pattern, ask the question this course has been asking: *where would a
lawyer write down what good looks like, and where would they check it?*

### Extensions

- **Turn up the turns.** Run with `--loops=10`. What improves, and what does
  not? (Usually nothing: the model calls `done` on turn three either way. That
  tells you where the gains are not.)
- **Write an adversarial skill file.** Write instructions that make the output
  *look* more authoritative while making it less reliable. Then ask how you
  would detect that from the outside. This one tends to produce the best
  discussion.
- **Blind comparison.** Swap skill files with someone else. Run both, and see if
  you can tell from the outputs alone which instructions produced which.
- **Break the harness, on purpose.** Now that the exercise is over, the rule
  against changing code is lifted. In `harness/tools.py`, change the `remember`
  description from "one short line" to "a paragraph", run it, and open
  `memory.yaml`. Or edit `memory.yaml` to say something false, run again without
  `--fresh`, and watch the agent rely on it.
- **Build your own problem.** Any folder inside `problems/` that has a
  `brief.md` is a problem. Copy `problems/1-dispute` to `problems/4-your-matter`,
  write a brief, put the documents in `documents/`, and start the skill file
  with one line. Run it with `python3 run.py 4`. (`python3 run.py --selftest`
  only knows about the three course problems and will flag the extra folder.
  That is expected.)

> **Use fictional or public documents only.** Sending a real client file to a
> third-party model is a decision with professional and legal rules attached.
> See discussion question 5.
