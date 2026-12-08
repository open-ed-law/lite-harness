# Start here — setting up

**Time needed: about 20 minutes.** No coding. Nothing to install. Do this first:
it is the only part of the course that can go wrong, and the rest of the course
assumes it works.

*Prefer one printable page? The same steps are in
[`docs/setup-instructions.pdf`](docs/setup-instructions.pdf). This file has
more detail, and covers working on your own computer.*

You need two accounts:

1. A **GitHub account** — [github.com/signup](https://github.com/signup). This is
   where the course files live and where you will work.
2. An account with a **model provider**, for the key that lets the harness talk
   to an AI model. The course was built and tested on
   [IFM](https://platform.ifm.ai/), and the settings point there by default.
   You can use another provider instead; see
   [Using a different model provider](#using-a-different-model-provider) below.

---

## Five words you will meet

| Word | What it means |
|---|---|
| **GitHub** | A website where projects are stored and shared. The course files live there. |
| **Codespace** | A computer that runs inside a browser tab. You will work in one. |
| **Terminal** | The panel where you type a command and press Enter. |
| **API key** | A long password that lets a program use the AI model for you. |
| **`.env`** | The one file where your key goes, and nowhere else. |

---

## Step 1 — Create a GitHub account

1. Go to [github.com/signup](https://github.com/signup).
2. Choose a username and password. Pick the free plan if asked.
3. GitHub emails you a code. Enter it to confirm your account.

A free account includes a monthly allowance of Codespaces time, which is far
more than this course needs.

> **Optional, for students.** [GitHub Education](https://education.github.com/pack)
> is free for students and adds more Codespaces time each month. Apply with your
> university email address. Approval can take a few days, so carry on with the
> steps below while you wait. You do not need it for this course.

---

## Step 2 — Get your API key

An **API key** is a password that lets a program use a service on your behalf.
Every AI model you call from code needs one. You are about to make your own.

1. Go to **[platform.ifm.ai](https://platform.ifm.ai/)** and create an account.
2. Once you are signed in, find the **API keys** section — it is usually under a
   settings, developer or account menu.
3. Create a new key. Give it a name you will recognise, such as `lite-harness`.
4. **Copy it immediately and paste it somewhere you can find again.** Most
   services show a key once and never again. If you lose it, delete that key and
   make another — that is normal and costs nothing.

Your key will look something like `IFM-v1_2lf6asPs...`. It is long.

IFM accounts have included a free allowance that covers this course. Check the
current terms when you sign up. A run of the agent uses about 45,000 tokens, and
working through the course usually takes ten to fifteen runs.

> **Treat it like a password.** Anyone with your key can spend against your
> account. Do not paste it into a chat, an email, a slide, or any file except
> the one file named in step 4.

---

## Step 3 — Get the course files

Two routes. **Route A is strongly recommended** unless you already work in a
terminal.

### Route A — in your browser (recommended)

This gives you a full professional code editor running in a browser tab. Nothing
is installed on your computer.

Signed in to GitHub, open this link:

> **https://codespaces.new/open-ed-law/lite-harness**

Press the green **Create codespace** button. Wait about a minute while it builds.

You will end up looking at Visual Studio Code — the editor that most software is
written in. On the left is the list of files. At the bottom is the *terminal*,
where you type commands.

> *If you do not see a terminal at the bottom, use the menu:
> **Terminal → New Terminal**.*

### Route B — on your own computer

Choose this only if you would rather work locally.

**Check you have Python.** Open a terminal:

- **Mac** — press `Cmd + Space`, type `Terminal`, press Enter.
- **Windows** — press the Windows key, type `PowerShell`, press Enter.

Type:

```bash
python3 --version
```

You want `Python 3.9` or higher. If it says the command is not found, install
Python from [python.org/downloads](https://www.python.org/downloads/) —
**on Windows, tick "Add Python to PATH" on the first screen of the installer**.

**Get Git and the files.** Type:

```bash
git --version
```

If it is not installed, get it from [git-scm.com/downloads](https://git-scm.com/downloads)
(on Mac, running `git --version` will offer to install it for you).

Then download the course files:

```bash
git clone https://github.com/open-ed-law/lite-harness.git
cd lite-harness
```

> `git clone` copies the whole project onto your computer.
> `cd` means "change directory" — it moves you into the folder you just made.
> **Every command from now on must be typed inside that folder.**

---

## Step 4 — Put your key in

In the file list on the left, click the file called **`.env`**.

It looks like this:

```
API_KEY=paste-your-key-here
BASE_URL=https://api.ifm.ai/v1
MODEL=IFM/K2-Horizon-375B-A23B
```

Replace `paste-your-key-here` with the key you made in step 2. Keep everything
else exactly as it is. No spaces, no quote marks:

```
API_KEY=IFM-v1_2lf6asPsgJnJEHXuNcTEZEA...
```

In a codespace it saves automatically. On your own computer, save the file.

> *Can't see `.env` in the file list? Click in the terminal and type
> `python3 run.py --check`. It creates the file for you, and then it appears on
> the left. On your own computer, open `.env` in any text editor.*

---

## Step 5 — Check it works

Click in the terminal, type this, then press Enter:

```bash
python3 run.py --check
```

You want to see:

```
  [ok] found your .env file
  [ok] API_KEY is set (ends ...789a)
  [ok] BASE_URL = https://api.ifm.ai/v1
  [ok] MODEL = IFM/K2-Horizon-375B-A23B
  [ok] the model answered: "ready"

  [ok] You are ready. Try:  python3 run.py 1
```

**That is the whole setup.** Go back to the [README](README.md) and carry on
with the course.

If you are in a codespace, you can close the tab at any time and your work is
saved. Reopen it from [github.com/codespaces](https://github.com/codespaces).

---

## If something goes wrong

| What you see | What it means | What to do |
|---|---|---|
| `command not found: python3` | Python is not installed, or not on your PATH | Install from python.org; on Windows tick "Add Python to PATH" |
| `can't open file 'run.py'` | You are in the wrong folder | Type `cd lite-harness` and try again |
| `you have not pasted your key into .env yet` | The placeholder text is still there | Open `.env`, replace `paste-your-key-here` |
| `the model server rejected your API key` | The key is wrong, or has a stray space | Copy it again from your provider; nothing before or after it |
| `Insufficient credit` or similar | Your provider account has no allowance left | Check the billing page of your provider account |
| `could not reach the model server` | No internet, or `BASE_URL` was changed | Check your connection; restore `BASE_URL` from `.env.example` |
| `the model server said 'not found' (404)` | `BASE_URL` or `MODEL` is wrong | Copy both lines again from `.env.example` |
| `Too many requests` (429) | The provider limits how often your key can call it | Wait ten seconds, run it again |
| No new lines for two minutes during a run | The model is working | Wait. A full run takes 90 to 140 seconds |

**Still stuck?** Give this file to an AI assistant, with a screenshot of what you
typed and what came back, and ask it to walk you through the fix. Check first
that your key is not visible in the screenshot.

---

## Using a different model provider

The course was built and tested on IFM's K2-Horizon model, and the sample
outputs in `docs/worked-examples/` came from it. The harness itself is not tied to
IFM. It uses the common *OpenAI-compatible chat completions* format, so any
provider that offers that format **and supports tool calling** (also called
function calling) should work. Only the default has been tested.

To switch, change all three lines in `.env`:

| Line | What to put there |
|---|---|
| `API_KEY` | A key from your provider |
| `BASE_URL` | The provider's OpenAI-compatible address. It usually ends in `/v1` |
| `MODEL` | The exact model name, as the provider lists it |

Then run `python3 run.py --check`, followed by one full run of problem 1. The
check only says hello. A full run also tests tool calling.

Worth knowing:

- **Cost.** A run sends about 45,000 tokens. Check the price before you start.
- **Settings.** Some reasoning models reject the `temperature` or `max_tokens`
  settings the harness sends. If a run fails with error 400 naming one of them,
  choose a different model.
- **Results.** Your outputs will differ from the samples. That does not matter:
  the exercise is the same.

---

## One rule

**Never share your API key and never put it in a file other than `.env`.**

`.env` is listed in `.gitignore`, which means Git ignores it and it can never be
uploaded by accident. That is why the key goes there and nowhere else. Treat it
like a password, because it is one.
