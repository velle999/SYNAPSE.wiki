# Vibe

**The desktop assistant — a chat window and a terminal REPL over the model
already resident in `synapd`, with the run of the desktop.**

Vibe opens folders, panels and applications, changes settings and applies them
live, reads and edits files, answers questions about this machine, and runs
shell commands you confirm. Its default backend is **`synapd`**, so it reuses
the model already loaded on the GPU: no second model, no extra VRAM, no account.
Give it a key and it will talk to **Claude**, **OpenAI**, **OpenRouter**,
**Groq**, **DeepSeek**, **Mistral**, **Grok**, **Kimi** or **Gemini** instead —
or to **Claude Code** on your own Claude Code sign-in, with no key at all. The
paid ones have a spending limit per job and per day.

Upstream: [velle999/vibe](https://github.com/velle999/vibe). Packaged for
SynapseOS as `vibe`.

## Running it

```bash
vibe                    # the terminal REPL, in whatever directory you point it at
vibe gui                # the chat window — the same assistant
```

Or press the **speech bubble in the bar**, which toggles the window. It is one
assistant either way: one conversation loop, one tool set, one set of
confirmations.

| Command | What it does |
|---|---|
| `vibe` | the REPL |
| `vibe gui` | the chat window |
| `vibe provider [name]` | show or set the backend — `synapd`, `ollama`, `llama_cpp`, `anthropic`, `claude_code`, `openai`, `openrouter`, `groq`, `deepseek`, `mistral`, `grok`, `kimi`, `gemini` |
| `vibe model [provider] [id]` | which model a provider is asked for; `--default` puts the shipped one back |
| `vibe models [provider]` | the provider's own list of models, asked live |
| `vibe spend` | what the paid backends cost today, by provider and model — and `log`, `limit job\|day <usd\|off>`, `price <provider> <model> <in> <out>` |
| `vibe usage` | a calendar of what was used, day by day — jobs, or `spend` or `tokens`; `--weeks N`, a day, `--json` |
| `vibe run "<task>"` | one task in Agent mode, answered and printed; `--agent <member>`, `--provider`, `--model`, `--budget <usd>`, `--allow <rule>`, `--unattended` |
| `vibe routine` | tasks carried out on a schedule — `add NAME SCHEDULE "<task>"`, `show`, `run`, `on`, `off`, `allow NAME RULE…`, `disallow`, `linger on\|off`, `rm`, `sync` |
| `vibe hook` | tasks started by a web request — `add NAME [--task "…"]`, `show`, `token`, `test`, `on`, `off`, `allow`, `listen IP:PORT`, `rm` |
| `vibe jobs` | the last runs; `vibe jobs show <id>` gives one run's tools, crew, cost and answer |
| `vibe crew` | the members the assistant can hand work to — `add NAME --preset P` or `--role "…"`, `set`, `show`, `rm`, `presets`, `tools` |
| `vibe mcp` | MCP servers whose tools it may use — `add NAME -- COMMAND…` or `--url URL` (`--sse`, `--oauth`), `import FILE`, `login`, `logout`, `tools`, `allow`, `ask`, `on`, `off`, `timeout`, `log`, `rm` |
| `vibe skill` | skills it loads for a kind of task — `new NAME "<description>"`, `add PATH`, `show`, `on`, `off`, `rm` |
| `vibe channel` | the chat app — `add telegram\|discord\|slack`, `manifest slack`, `pair`, `set --reports all\|failures\|none --wait <min>`, `test`, `unpair`, `rm` |
| `vibe host [name\|local]` | which synapd answers — this machine's socket, or another box's bridge |
| `vibe key [provider]` | where each API key lives; `vibe key anthropic` prompts, `- ` reads stdin, `--forget` removes it |
| `vibe voice` | read answers aloud, take dictation, and check the microphone (`vibe voice level`) — also what the [screen reader](syn-speak) speaks through, so the desktop has one voice |
| `vibe wake on\|off` | listen for its name |
| `vibe intents [line]` | what it answers directly, without a model — and which rule claims a line |

## Backends and what they cost

| backend | what it is | key |
|---|---|---|
| `synapd` | the model already resident on the GPU — the default | none |
| `ollama`, `llama_cpp` | a local model of your own | none |
| `anthropic` | Claude, through the official SDK (`python-anthropic`) | `ANTHROPIC_API_KEY` |
| `claude_code` | Claude Code's `claude -p`, on your own Claude Code sign-in | none — sign in with `claude` |
| `openai` | OpenAI | `OPENAI_API_KEY` |
| `openrouter` | most of the models below and more, through one key | `OPENROUTER_API_KEY` |
| `groq` · `deepseek` · `mistral` · `grok` · `kimi` · `gemini` | Groq, DeepSeek, Mistral, xAI's Grok, Moonshot's Kimi, Google's Gemini | `GROQ_API_KEY` · `DEEPSEEK_API_KEY` · `MISTRAL_API_KEY` · `XAI_API_KEY` · `MOONSHOT_API_KEY` · `GEMINI_API_KEY` |

`vibe key <provider>` stores a key in the keyring, or at 0600 in
`~/.config/synui/ai/` where there is no keyring; the variable beats both for one
run. `claude_code` runs with Claude Code's own tools switched off and without
your Claude Code settings, hooks, plugins, MCP servers or `CLAUDE.md`, so vibe's
tools and confirmations apply as with every other backend.

**Spending limits.** Every paid request is recorded in
`~/.local/share/vibe/spend.db`. The limits default to **$2.00 a job** (one turn,
every tool round in it) and **$25.00 a day**; `vibe spend limit job|day
<usd|off>` changes them. A limit stops the next request once it is reached.

A cost comes from the provider where it reports one (OpenRouter, Claude Code),
from Anthropic's published prices, or from a price you set with `vibe spend
price <provider> <model> <in> <out>` (USD per million tokens). Any other request
is counted in tokens and shown as **unpriced**, and does not count toward the
limits, until you set its price. On a Claude plan, `claude_code` uses the
plan's allowance and is not billed; the spending limits still count it at the
list price Claude Code reports. `vibe provider` and `vibe spend limit` say so
beside it.

In the chat window, **☰ ▸ Backend** lists the backends, sets the model and
shows today's spend, and the header shows today's figure beside the model on a
paid backend. `/spend`, `/model` and `/models` do what the commands do.

### Usage calendar

```bash
vibe usage                         # jobs per day, the last 20 weeks
vibe usage spend                   # what the paid backends cost per day
vibe usage tokens --weeks 8        # their tokens, the last 8 weeks
vibe usage 2026-12-16              # one day (also: today, yesterday)
vibe usage --json
```

A calendar: a column a week, a row a weekday, darker for more, with the total
and the busiest day under it. A job is a task carried out with `vibe run`, by a
routine, a webhook or the chat app; a crew member's or a workflow step's part
of a job is not counted again. Spend and tokens are the paid backends': the
local model is not metered, and a conversation on it does not show. The week
starts on the day your locale starts it on.

In the chat window, **☰ ▸ Backend ▸ Usage calendar…** draws it: **Jobs**,
**Spend** or **Tokens** above it, and pointing at a day says what it was.
Today is ringed; on **Spend**, a day over the daily limit is ringed in amber.
The spending limits are a card under it, with **Change limits…**. `/usage` in
the terminal and in the chat app prints the text calendar.

## Routines

```bash
vibe routine add morning "Mon..Fri 07:30" "what is on my list today, and what is overdue?"
vibe routine add tidy "Sun 21:00" "list what is in ~/Downloads, oldest first" \
    --provider openrouter --budget 0.25
vibe routine            # each routine, its next run and its last
vibe routine run tidy   # now
vibe jobs show 3f2a     # one run: the task, every tool, the cost, the answer
```

A routine is a task with a schedule, and optionally its own provider, model,
mode and budget. The schedule is a systemd calendar: `daily`, `hourly`, `07:30`,
`Mon..Fri 08:00`, `*:0/30` (every half hour), `Sun 21:00`. Each routine is kept
in `~/.config/synui/ai/routines/<name>.json` and started by a user timer,
`vibe-routine-<name>.timer`; when it finishes, a notification shows the answer.
`vibe run "<task>"` does the same once, now, and prints the answer.

**A routine runs with nobody at the desk.** Everything the confirmation gate
would ask about, and opening an app, a folder or music, is asked over the
[chat app](#chat-app) when one is paired. With no chat app, or no answer in
time, it is declined and written to the run's log, and the answer says what it
would have done. `vibe run` at a terminal asks you instead, unless you give it
`--unattended`. A run that
finished with actions declined says which ones, in words ("Run a command: rm
-rf ~/old", "Create ~/notes/today.md"): at the end of its output, in the
desktop notification and the chat app's report ("done, but 2 actions not
allowed"), as `[2 actions not allowed]` in `vibe jobs`, and under **not
allowed** in `vibe jobs show`.

**An allow list says what a routine may do without asking.** Each rule names a
tool, and can narrow it to one command or one folder:

| rule | lets the routine |
|---|---|
| `write_file` | use the whole tool, with any arguments |
| `write_file:~/notes` | write inside `~/notes` (also `edit_file:`, and `move_file:` with both ends inside) |
| `bash:git -C ~/notes pull` | run exactly this command |
| `bash:ls *` | run this command with any arguments after it |
| `desktop_action:screenshot`, `desktop_setting:KEY` | do one action, or change one setting |
| `desktop_open`, `play_music` | open apps, folders and music |
| `mcp:SERVER`, `mcp__SERVER__TOOL` | use every tool of an MCP server, or one |

```bash
vibe routine add notes daily "write today's summary to ~/notes/today.md" \
    --allow write_file:~/notes
vibe routine allow notes "bash:git -C ~/notes pull"
vibe routine disallow notes --all
```

An allowed action runs without a question, in the chat app or anywhere else,
and is logged as `allowed` with the rule that let it. A command rule never
matches a command line containing `;` `&` `|` `` ` `` `$` `(` `)` `<` `>` or a
line break, and a folder rule compares real paths, so a symlink out of the
folder is outside it. `bash:CMD *` allows any arguments, including ones that
change what the command does; prefer the exact form. `vibe run --allow RULE`
gives one run an allow list.

Each run is one job for the spending limits: `--budget` replaces the per-job
limit for that routine, and the day limit applies as always. While a game is
running, a routine on the local model is skipped, and one on a cloud backend
runs without a notification. Routines run while you are logged in; a run missed
while the computer was off happens once at the next login. `vibe routine linger
on` keeps them running while you are logged out, and after a restart before
anyone logs in; `vibe routine linger off` turns that off again.

In the chat window, **☰ ▸ Routines** lists the routines and their recent runs,
starts an allow rule (**Allow a routine…**), and turns **Run while logged out**
on and off. `/routine` and `/jobs` do what the commands do, and `/routine run
<name>` starts a routine in the background.

## Webhooks

```bash
vibe hook add issues --task "Summarise this GitHub event in two lines: {body}" \
    --provider openrouter --budget 0.10
vibe hook                     # the webhooks, where they listen, their last call
vibe hook show issues         # its address, a curl line, its last calls
vibe hook test issues         # call it, as a sender would
```

A webhook starts a task when something sends it a web request: a script,
another machine, a form, or a GitHub or GitLab webhook. Each has a name, a
token, and what to do with what arrives: a task for the assistant, `--agent` for
a member of the [crew](#crew), or `--flow` for a [workflow](#workflows), with
`--provider`, `--model`, `--mode`, `--budget` and an [allow list](#routines) of
its own, as a routine has. `vibe hook add` prints the token once; `vibe hook
token NAME` shows it again, and `--new` replaces it.

A call is a POST to `http://127.0.0.1:8737/hook/NAME` with up to 64 KB of
anything in the body, and the token in one of these:

| sender | where the token goes |
|---|---|
| most | `Authorization: Bearer TOKEN`, or `X-Vibe-Token: TOKEN` |
| GitHub, Gitea, Forgejo | the webhook's secret — vibe checks the signature it sends |
| GitLab | the webhook's secret token (`X-Gitlab-Token`) |
| one that can only set a URL | `?token=TOKEN` |

```bash
curl -H "Authorization: Bearer $(vibe hook token issues)" \
    --data-binary @event.json http://127.0.0.1:8737/hook/issues
```

The answer is `202` and the job's id. The result goes where a routine's does —
`vibe jobs`, a notification, and the [chat app](#chat-app) — and never back to
the caller. What arrives is given to the model inside a fence, as data from
outside the machine; `{body}` in `--task` places it, and `{event}` is the
sender's event name (`X-GitHub-Event`). Everything the confirmation gate covers
is asked over the chat app or declined, as for a routine, unless the hook's
allow list names it (`vibe hook allow NAME RULE`).

A hook takes at most 12 calls an hour (`--per-hour N`, up to 120), and three
webhook jobs run at once; past either, the caller gets `429` or `503` with
`Retry-After`. A wrong token is `401`, a hook turned off (`vibe hook off NAME`)
`403`. The listener is `vibe-hooks.socket`, on the loopback only: `vibe hook
add` turns it on and removing the last hook turns it off, and it runs only
while it is being called. `vibe hook listen IP:PORT` moves it, for example to
a LAN address so another machine can call it; anything that can reach that
address can then try a token. `vibe hook listen default` puts it back.

In the chat window, **☰ ▸ Webhooks** lists them and starts a new one;
`/hook` does what the command does.

## E-STOP

```bash
vibe estop           # stop every run now, and start none until resumed
vibe estop status    # whether it holds
vibe resume          # start work again
```

E-STOP stops every run going: routines, webhooks' runs, tasks from the
[chat app](#chat-app), `vibe run`, the [crew](#crew) and
[workflows](#workflows). A turn in the chat window stops at its next step.
Until you resume, no run starts, and a routine turned on again is held too.

"stop everything" typed in the chat window, at the `vibe ❯` prompt or to the
chat app's bot does the same, and so do `/estop` and **☰ ▸ E-STOP — stop
everything**. **Resume** in the window, `/resume` or "resume" ends it.

While it holds:

- the chat window shows a red band under its title, with **Resume**;
- the chat app answers a task with how to resume, and `/status` says so;
- a webhook is answered `503`;
- `vibe jobs` says so first, and a routine's run is listed as not run.

Everyday requests that never reach a model, such as "open downloads", still
work. The hold is kept in `~/.local/share/vibe/estop.json`, so it lasts
through a restart.

## Crew

```bash
vibe crew presets                    # researcher, coder, reviewer, writer
vibe crew add researcher --preset researcher --provider openrouter
vibe crew add coder --preset coder --provider claude_code --budget 0.50
vibe crew add ledger --role "keeps my budget spreadsheet in ~/money" --mode plan
vibe crew set coder --model haiku
vibe run --agent researcher "what is taking the space in ~/Videos?"
vibe routine add weekly "Sun 20:00" "what changed in ~/projects this week?" --agent researcher
```

A crew member has a name, a role, and optionally its own instructions,
provider, model, mode, tools and budget, kept in
`~/.config/synui/ai/crew/<name>.json`. Once there is a crew, the assistant can
hand a task to a member with its `dispatch` tool, in Agent and Plan mode. The
member works on its own backend with only the task it was given; its tool calls
show in the window under its name, and its answer comes back to the assistant.
`vibe run --agent` and a routine's `--agent` give a task to a member directly.

In the chat window and at the `vibe` prompt, a line that names a member gives
the task to that member:

```
ask the researcher to read Documents/Budget 2026.csv and say which month cost most
hand this to the writer: three lines asking the landlord to fix the boiler
@coder add a --dry-run flag to tidy.sh
reviewer: is this paragraph clear?
```

The member's answer is the reply, and rating it credits that member.

**A member does no more than the conversation could.** It works in its own mode
or the conversation's, whichever does less, so a coder sent from a Plan turn
reads and plans. Anything that asks first in the window asks you, naming the
member; in a routine it is asked over the chat app like the routine's own. A
member cannot hand work on.

What a member spends counts toward the job that sent it, so the per-job limit
covers the whole crew; a member's `--budget` is a smaller limit on its share of
each task. `vibe jobs` lists each dispatch as its own job (`3f2a91c0.1`). While
a game is running, a member on the local model is not started.

In the chat window, **☰ ▸ Crew** lists the crew and the presets, and `/crew`
does what the command does.

## Workflows

```bash
vibe flow presets                    # five ready-made workflows
vibe flow add review --preset draft-and-review
vibe flow add sorter "route(code: coder, research: researcher, else: writer)"
vibe flow add digest "researcher > writer > @publish" --budget 1.50
vibe flow show review                # its steps, drawn, and its last runs
vibe flow preview sorter "fix the bug in my script"   # the route; runs nothing
vibe flow run review "a note to the landlord about the boiler"
vibe routine add weekly "Sun 20:00" "what changed in ~/projects?" --flow digest
```

A workflow is a line of steps, each one a member of the [crew](#crew) or
`assistant`. Each step gets the task and the answer of the step before it; the
last step's answer is the result. A workflow is kept in
`~/.config/synui/ai/flows/<name>.json`.

| Steps | What happens |
|---|---|
| `researcher > writer` | the researcher's answer goes to the writer |
| `route(code: coder, research: researcher, else: writer)` | one lane, by the words in the work: `code`, `research`, or your own words — `"invoice, receipt": ledger`. `else` takes the rest |
| `each(researcher \| reviewer)` | both work on the same thing at once; their answers go on together, each under its name |
| `parts(coder \| coder)` | the work is split into numbered parts, a part to each. A numbered list from the step before is used as the parts; otherwise a planner writes them |
| `turns(alice \| bob)` | each run goes to the next one in turn |
| `loop(writer > reviewer, 3)` | draft and review, up to 3 passes (at most 5); it ends early when the reviewer answers `APPROVED` on a line of its own. `loop(writer, 2)` has the writer redo its own draft |
| `writer > @publish` | the result starts the `publish` workflow, as a run of its own |

Steps nest: `each(researcher > writer | reviewer) > writer`. A workflow has at
most 20 steps, and a chain of hand-offs at most 4 workflows. A hand-off happens
only when the run finished.

**Each step works the way a crew member does** when the assistant hands it
work: in its own mode or the run's, whichever does less, with anything that
asks first asking you and naming the member. Branches of `each` and `parts` run
at the same time when every member in them works on a cloud backend, and one at
a time otherwise. A branch that has not finished in 10 minutes (`--wait 1-120`)
is left out, and the result is marked partial.

A run is a job, and each step a job under it (`3f2a91c0.1`); `vibe jobs show`
on the run lists its steps. `--budget` is the limit for the whole run, every
step included; without one, the per-job limit applies. It is checked before
each step, and a run that reaches it stops and gives back what had finished.

In Agent and Plan mode the assistant can run a workflow with its `run_flow`
tool. In the [chat app](#chat-app), `@name task` runs a workflow when no crew
member has that name. In the chat window, **☰ ▸ Workflows** lists them, and
`/flow run <name> <task>` runs one in the conversation.

### Watching a run

In the chat window, a workflow run shows as a diagram of its steps. The step
that is working glows, with the work moving along the arrow into it. A
finished step is ticked, and a failed one is marked in red. A route shows the
lane it took, with the others dimmed. A loop shows which pass it is on, and the
pass it was approved on. Branches that run at once work side by side. A
hand-off starts a new diagram for the next workflow.

### Drawing one

**☰ ▸ Workflows ▸ Edit workflows…** opens the editor. Open a workflow, or start
a new one blank or from a preset. Click a step or a box to choose it, then use
the buttons under the diagram:

| Chosen | What you can do |
|---|---|
| a step | change who does it, add a step after or before it, move it left or right, put it in a box, remove it |
| a box | move it left or right, put it in another box, add a branch or a lane, change a loop's passes, take its steps out of the box, remove it |
| a route's lane | change its words |
| nothing | add a step at the end, or hand the answer on to another workflow |

The boxes are **copy to each**, **split the job**, **take turns**, **sort by
its words** and **draft and review**: `each`, `parts`, `turns`, `route` and
`loop`. The line under the diagram is the same line `vibe flow add` takes; edit
it and press Enter to redraw. A change that `vibe flow` would refuse is refused
here, with the same reason. **Save** keeps the workflow, with its description,
budget and wait; **Run…** puts `/flow run <name>` in the input, ready for a
task. Each step shows the member's role and level, and a name nobody on the
crew has is marked in red. On a small window the description and budget are
hidden to leave room for the diagram; **Full size** brings them back.

## XP and levels

```bash
vibe rate                            # the last job to rate, and who worked on it
vibe rate up                         # nailed it
vibe rate down 3f2a91c0              # missed
vibe xp                              # every agent's level, and yours
vibe xp show researcher              # its rated jobs
vibe station                         # who is working now, and on what
```

After a job that ran a tool or handed work to the [crew](#crew), you can rate
it: **▲ Nailed it** or **▼ Missed**. The buttons are under the answer in the
chat window and under the reply in the [chat app](#chat-app), and `vibe rate`
and `/rate` do the same. A job that only talked is not rated.

**Nailed it gives 25 XP to every agent that worked on the job**: the assistant
or member that ran it, and each crew member or [workflow](#workflows) step that
finished its part. Each nailed-it in a row adds 5 more, up to 50 more. Missed
gives no XP and takes none away. Rating a job again changes the verdict. XP
comes only from ratings: what a job cost or how many tools it ran does not
count.

| Level | 2 | 3 | 4 | 5 | 10 |
|---|---|---|---|---|---|
| XP | 50 | 150 | 300 | 500 | 2,250 |

A level unlocks nothing. Your own level is every agent's XP added up. `vibe
crew` shows each member's level. The ratings are kept in `jobs.db`.

`vibe station` lists who on the crew is working right now, on which tool, and
who is waiting for your answer; [Chibi](Chibi) draws the same around her.
`vibe station --json` prints it as JSON. In the chat window, **☰ ▸ Crew** has
**Levels and XP** and **Working now**.

## Quests

```bash
vibe goal add "Ship the photo site"     # a goal
vibe quest add "Pick a generator" --task "Compare Hugo and Zola for a photo gallery"
vibe quest add "Write the index page" --done-when ~/site/index.html
vibe quest                              # the active quest, and the open ones
vibe quest play                         # hand it to the assistant
vibe quest done                         # finish it
vibe quest next                         # make another one active
vibe quest suggest                      # up to 3 next steps, from one model call
vibe quest set 12 --task "…"            # change the task or --done-when; "-" clears one
vibe quest drop 12                      # take a step off its goal
```

A quest is a step toward one of your goals. The steps of a goal are its
quests: `vibe goal list` and `vibe quest` show the same steps, and finishing a
quest ticks its step and moves the goal's progress. `--goal ID` puts a new
quest on a goal other than the active quest's.

One quest is active, and a new conversation opens on it:

- in the chat window, as a card with **▶ Play**, **✓ Done** and **Next**;
- at the `vibe ❯` prompt, as a line under the welcome and after `/reset`;
- in the [chat app](#chat-app), after `/new`, with the same three buttons.

**Play** hands the quest's task to the assistant, or the quest's own words
when it has no task. When the run ends you are asked whether the quest is
done: **✓ Done** finishes it, **Not yet** leaves it open. A quest with
`--done-when PATH` says so when that file is there. Finishing a quest makes
the same goal's next step active, then the first open step of another goal.

`vibe quest suggest` asks the model once for up to three next steps toward the
active quest's goal (`--goal ID` for another) and adds them marked
**✦ suggested**. Quests are proposed only when you ask.

Quests give no XP. `vibe xp` and `/xp` show how many you have done and your
daily quest streak: the days in a row with at least one done. The run that did
the work is [rated](#xp-and-levels) like any other.

`/quest` does the same in the chat window, at the prompt and in the chat app,
and **☰ ▸ Quest — the next step toward a goal** shows it in the window.

## Learning from feedback

```bash
vibe rate down --say "too long, three bullets at most"   # a rating, and what it should have done
vibe learn                              # everything it has learned, newest first
vibe learn add "always answer in metric"                 # a rule of your own
vibe learn show 12                      # one lesson, and how later work is told it
vibe learn undo 12                      # take back the last change to a lesson
vibe learn forget 12                    # remove one (forget --all: every one)
vibe learn off                          # learn nothing and use nothing; every lesson is kept
```

A lesson is kept when you:

- rate a job: **▲ Nailed it** keeps "do it this way", **▼ Missed** keeps "do
  it differently", with your own words when you give them;
- correct the last piece of work in your next line: "you forgot the footer",
  "too long, three bullets", "No, the other folder";
- answer after **▼ Missed**: the next line you send is kept with that rating;
- state a rule: a line that starts with "from now on", "always" or "never", or
  `vibe learn add`.

A line that teaches something is still answered, so a correction also gets the
work done again. A new task ("fix the broken login"), a question, a polite no
("No, thanks."), "that's wrong" on its own, and a line that says not to
remember it teach nothing.

Every turn after that is told your lessons: the newest two, every rule, then
the rest by age, and older ones that share words with what you asked. They are
told as a record of what you said, and never allow anything the
[confirmation gate](#the-confirmation-gate) would not. [Crew](#crew) members,
workflow steps, routines and tasks from the [chat app](#chat-app) are told them
too.

In the chat window a lesson shows as a card — green for keep doing, amber for
avoid, the accent colour for a rule — with **Undo**. A turn told different
lessons from the turn before shows **◈ Briefed with your feedback**, with
**Forget** beside each one. **☰ ▸ Learning ▸ What it has learned…** lists every
lesson with how often it has been used, **Forget**, and a box to add a rule;
**Learn from feedback** turns learning on and off. In the terminal, `/rate down
--say …` and `/learn` do the same. In the chat app a lesson comes back with an
**Undo** button, `/learned` lists them and `/forget ID` drops one.
[Chibi](Chibi) shows what was learned beside her. Lessons are kept in
`jobs.db`.

## MCP servers

```bash
vibe mcp add files -- npx -y @modelcontextprotocol/server-filesystem ~/Documents
vibe mcp add search --env API_KEY=… -- uvx some-mcp-server
vibe mcp add remote --url https://example.com/mcp --header "Authorization: Bearer …"
vibe mcp add older --url https://example.com/sse --sse    # the older SSE transport
vibe mcp add notes --url https://example.com/mcp --oauth  # a server you sign in to
vibe mcp login notes                 # sign in, in the browser
vibe mcp logout notes                # forget the sign-in
vibe mcp import ~/.config/Claude/claude_desktop_config.json
vibe mcp tools files                 # connect, and list its tools
vibe mcp allow files read_file list_directory   # these run without asking
vibe mcp ask files --all             # every tool asks again
vibe mcp off search                  # keep it, offer none of its tools
vibe mcp log files                   # what the server printed
```

An MCP server either runs on this computer (a command) or at a URL
(Streamable HTTP, or the older SSE transport with `--sse`). The servers are kept in `~/.config/synui/ai/mcp.json`, in
the same `mcpServers` format Claude Desktop and Claude Code use, so
`vibe mcp import` takes their config files. MCP needs `python-mcp`
(`sudo pacman -S python-mcp`).

In Agent mode the assistant is offered every tool of every server that is on;
in Plan mode, only the tools the server marks read-only. Every MCP tool asks
you first, in the window or over the chat app, until you allow it with
`vibe mcp allow`. A server started here gets `HOME`, `PATH` and the `--env`
values you give it, and none of vibe's API keys. Put a server's key in
`--env` or `--header`; `vibe mcp` lists their names, never their values.

### Servers you sign in to

A server that signs in with OAuth is added with `--oauth`, and
`vibe mcp login NAME` opens the browser to sign in. vibe registers itself
with the server; for one that does not allow that, give the client you
registered with `--client-id ID`, and `--client-secret` if it has one (vibe
asks for the secret). The sign-in comes back to `http://127.0.0.1:8738/callback`,
or another port set as `"callback_port"` in the server's `"oauth"` settings.

The tokens are kept in a file only you can read, and renewed as they expire,
so routines and chat-app jobs keep using the server. When a server needs you
to sign in again, its tools are left out and `vibe mcp` says
`not signed in`; nothing opens a browser except `vibe mcp login`. A server
that answers 401 without `--oauth` is told the same way: sign in, or give a
key with `--header`.

On the local model, the tools of your servers share its context with the
conversation: they may take a quarter of it, and the answer says when some
were left out. Switch off the servers a task does not need, or use a cloud
backend.

In the chat window, **☰ ▸ MCP servers** lists them and `/mcp` does what the
command does; `/mcp login NAME` shows the sign-in address in the chat while
the browser is open. A client secret is typed in a terminal, not in the
window. A crew member's `--tools` takes `mcp` (every server's tools) or
`mcp:<server>`; a member with no `--tools` gets them all.

## Skills

```bash
vibe skill new release-notes "Write release notes from git log. Use when asked for a changelog."
vibe skill add ~/Downloads/pdf-skill   # copy in a skill folder
vibe skill                             # the skills, on or off
vibe skill show release-notes
vibe skill off release-notes
```

A skill is a folder with a `SKILL.md`: a `name` and a `description` in its
front matter, then instructions, and any scripts or reference files beside it.
It is the Agent Skills format, so a skill written for Claude Code or another
agent works here unchanged. Skills are read from `~/.config/synui/ai/skills/`
and `~/.agents/skills/`; `vibe skill new` and `add` write to the first.

In Agent and Plan mode the assistant sees each skill's description, and when a
task matches one it loads that skill's instructions with its `use_skill` tool
and follows them. A skill's scripts run through the `bash` tool, which asks
first; its sandbox can read and run the skill folders.

In the chat window, **☰ ▸ Skills** lists them and `/skill` does what the
command does. A crew member's `--tools` takes `use_skill`.

## Chat app

Telegram, Discord or Slack, one of them at a time.

```bash
vibe channel add telegram     # a Telegram bot's token; prints a pairing code
vibe channel add discord      # a Discord bot's token; prints a link and a pairing code
vibe channel add slack        # a Slack app's two tokens; prints a pairing code
vibe channel manifest slack   # the Slack app's manifest, to paste into Slack
vibe channel                  # the bot, who is paired, whether the listener is running
vibe channel pair             # a new code, to pair another account
vibe channel set --reports failures --wait 15
vibe channel test             # a message to every paired account
vibe channel rm               # forget the bot and its tokens, and stop the listener
```

- **Telegram:** make a bot with @BotFather (`/newbot`) and give its token to
  `vibe channel add telegram`. Within 10 minutes, send `/pair <code>` to the
  bot from your phone, or open the link it prints.
- **Discord:** at discord.com/developers/applications, make a **New
  Application**, then **Bot ▸ Reset Token**, and give the token to `vibe
  channel add discord`. Open the link it prints to add the bot to a server you
  are in — Discord lets you message a bot only when you share a server with
  it. Then send the bot `/pair <code>` in a direct message. The commands are
  in Discord's command menu.
- **Slack:** at api.slack.com/apps, choose **Create New App ▸ From a
  manifest** and paste what `vibe channel manifest slack` prints. Install the
  app to the workspace and copy its **Bot User OAuth Token** (`xoxb-…`). Under
  **Basic Information ▸ App-Level Tokens**, generate a token with the
  `connections:write` scope (`xapp-…`). Give both to `vibe channel add slack`,
  then type `/vibe pair <code>` in Slack. In Slack every command is `/vibe`
  and a word: `/vibe status`, `/vibe stop`.

Discord and Slack need `python-websockets` (`sudo pacman -S
python-websockets`). Connecting an app replaces the one before, and forgets
its paired accounts.

`add` checks the token with the app, keeps it in the keyring (or in
`~/.config/synui/ai/<app>.key`, mode 0600, where there is no keyring), starts
`vibe-channel.service`, and prints a code that works for 10 minutes. The
account that sends the code becomes an owner. The bot answers its owners in a
private chat and nobody else, and ignores group chats and server channels.
Give each computer a bot of its own.

**Send the bot a task in plain words**; the answer comes back as a reply. A
chart or picture in the answer comes first, as a photo; a routine's report
sends its pictures after the report. A chart needs `librsvg` to become a photo,
and is sent as text without it. A photo sent to the bot is a task too: its
caption is the words, and an album is one task. In Slack, sending a picture
needs the `files:write` scope and receiving one needs `files:read`. Apps made
from the manifest before vibe 63 lack `files:write`, and before vibe 64 lack
`files:read`: add them under **OAuth & Permissions ▸ Scopes** and reinstall the
app. Until then, charts arrive as text, and a photo sent is answered as one
that could not be fetched. Each task is a job of its own (`vibe jobs` lists it as `chat`), in Agent mode, under
the same spending limits. A task carries on from the last six in the chat;
`/new` starts afresh, and so do six hours without a message. `@researcher
<task>` gives a task to a member of the [crew](#crew), or runs a
[workflow](#workflows) of that name. At most three tasks run at once. A message that reaches the computer more than 10 minutes after it was
sent is not run, and the bot says so.

**When nobody is at the desk, the gate asks in the chat**: for a task from the
phone, a routine, and `vibe run --unattended`. The question names the tool and
shows the command, or the file and the start of its contents, with **Allow** and
**Decline**; writing `yes` or `no` answers it too. No answer within 10 minutes
(`--wait`) is a no. With no chat app paired, or its listener not running, the
action is declined and logged. What a routine's [allow list](#routines) names is
never asked.

A routine's result is sent to the chat when it ends: every result (the
default), only the ones that did not finish or were not allowed something
(`--reports failures`), or none.

| In the chat | |
|---|---|
| `/status` | what is running, open questions, and today's spend |
| `/jobs`, `/job ID` | the last runs; one run in full |
| `/stop`, `/stop ID` | stop the tasks and routines that are running |
| `/estop`, `/resume` | [E-STOP](#e-stop): stop every run and start none until `/resume` ("stop everything" works too) |
| `/new` | start a fresh conversation, opening on the [active quest](#quests) |
| `/quest`, `/quest play`, `/quest done`, `/quest next` | the active quest, with **▶ Play**, **✓ Done** and **Next**; `/quest add STEP`, `/quest suggest` |
| `/routines`, `/run NAME` | the routines; run one now |
| `/crew` | the crew |
| `/flows` | the workflows |
| `/rate up`, `/rate down` | nailed it or missed, for the last job that did work |
| `/xp` | every agent's level |
| `/usage`, `/usage spend`, `/usage tokens` | the usage calendar, a character a day |
| `/learned` | what your ratings and corrections taught it |
| `/forget ID` | forget one lesson, by its number from `/learned` |

In Slack these are `/vibe status`, `/vibe jobs` and so on.

The listener runs while you are logged in. The app's servers carry every
message, including the commands and file contents a question shows.

In the chat window, **☰ ▸ Chat app** shows the setup, connects a bot
(`/channel add telegram <token>`, `/channel add discord <token>` or `/channel
add slack <bot-token> <app-token>`), shows the Slack manifest and makes a
pairing code; `/channel` does what the command does.

## What it can touch

Alongside the file and shell tools it has always had:

- **`desktop_open`** — a folder by the name you use for it (`downloads`,
  `my pictures`, `home`), an application, a web address, or one of the desktop's
  own panels: control panel, task manager, displays, network, bluetooth,
  wallpaper, theme, widgets, clipboard history, emoji picker, calculator.
- **`desktop_action`** — any of the compositor's own verbs, checked against
  `synctl binds` so the list cannot drift from what this build answers to.
- **`desktop_setting`** — whitelisted `synuirc` keys, applied live.
- **`system_info`** — what this machine actually is, read off /proc, the DMI
  tables, `lspci` and `nvidia-smi`. A field it cannot read is left out rather
  than filled in.
- **`draw_chart`** — a chart under the answer: bars, a line over time, or how
  one whole splits up. See [Pictures in replies](#pictures-in-replies).
- **`show_image`** — an image file from this machine (PNG, JPEG, GIF, WebP or
  SVG), under the answer.
- **`dispatch`** — a task for a member of the [crew](#crew), offered once there
  is one.
- **`run_flow`** — a task carried through one of your [workflows](#workflows),
  offered once there is one.
- **`use_skill`** — a [skill](#skills)'s instructions, offered once there is one.
- **`mcp__<server>__<tool>`** — the tools of your [MCP servers](#mcp-servers).

### Pictures in replies

When numbers compare or change, the assistant draws a chart under its answer,
and it can show an image file from this machine. In the chat window the
picture sits in the conversation, in the window's theme. **Numbers** lists the
chart's values as text, and **Open** opens it full size. At the `vibe ❯` prompt
the chart is printed as text, with the path of its file. A task from the
[chat app](#chat-app) gets the picture as a photo. The newest 300 pictures are
kept in `~/.local/share/vibe/pictures`, and `vibe jobs show` lists a run's
pictures.

### Sending it a picture

Drop a picture on the chat window, or type `/attach PATH`. It waits over the
input until the next line is sent, and ✕ takes it off. Up to four go with one
message, and a picture can go with no words. At the `vibe ❯` prompt it is
`/attach PATH` and `/detach`; for one task, `vibe run --image PATH "…"`. A
photo sent to the [chat app](#chat-app)'s bot goes the same way. PNG, JPEG,
GIF and WebP are taken.

A model that can see is sent the picture itself, made smaller past 1568 pixels
(with `python-pillow`, or ImageMagick). The local model, llama.cpp and Claude
Code cannot see pictures: they are told one was sent, and where the file is,
and the answer says so. The same happens when a cloud model refuses a picture.
Pictures sent are kept in `~/.local/share/vibe/pictures/in`, the newest 100.

## The confirmation gate

The line is **does it write**, not *is it dangerous*. `bash`, `write_file`,
`edit_file`, `desktop_action`, `desktop_setting` and `move_file` pause for a
**y / n / always** prompt; `read_file`, `glob`, `grep`, `list_dir`,
`desktop_open`, `system_info`, `draw_chart` and `show_image` never do. Every MCP tool asks until you
`vibe mcp allow` it; `use_skill` never does. `dispatch` and `run_flow` do not
ask either: each tool a member reaches for passes the same gate, and the prompt
names the member.
With nobody at the desk the gate asks over the [chat app](#chat-app) instead,
and opening an app, a folder or music asks too.

In the chat window an ask says what it wants in a sentence ("Replace
~/notes/todo.md (42 lines)", "Run a command: …"), with the tool and its
arguments under it, and counts down: with no answer in 5 minutes it is
declined, and the chat says so. The bar under it drains, and turns red in the
last half minute. **Allow** and **Refuse** answer it.

Opening a folder is not a decision worth interrupting for, and a confirmation on
harmless things trains the hand to press Enter without reading — which is what
makes the prompt worthless on the request that matters. `--yolo` disables the
gate for a session.

## Modes

`Auto` is the default and picks one of three per message, then behaves exactly
as if you had chosen it:

| Mode | Behaviour |
|---|---|
| **Ask** | answers, with no tools at all — the fastest turn, and the right one for a question about the world |
| **Agent** | answers and acts, with the gate in front of anything that writes |
| **Plan** | read-only tools: it can look at the machine and change nothing, and the answer is the steps it would take |

The routing is evidence the process already has — whether `synsh` claims the
line, whether the words name a file or a setting or *this machine* — not a
question put to the model, which costs a round trip and is got wrong in exactly
the cases that matter.

## Requests that never reach a model

A line that plainly names a desktop action — "open downloads", "what's in my
documents", "lock the screen", "pc stats", "play steely dan" — is carried out
directly. No model is loaded, no tokens are generated, and the answer is the
tool's own words.

**Music by name.** "play steely dan", "play peg by steely dan" or "listen to aja"
plays the matching songs from YouTube Music in cliamp, each song once, replacing
whatever was playing. No YouTube account is needed. A game in your library or an
installed app is not searched for: "play diablo" is left to the model. The same
search is `syn-arcade big music yt play '<words>'`.

This is not an optimisation. Measured end to end on "open downloads" with the
model in the loop, the request reached the file manager in **2 runs out of 8**:
the shipped 7B has no structured tool-calling, so the tools are prompt text and
the calls are `<tool_call>` blocks a regex reads back — and it will announce a
tool, ask permission for one that never asks, or write its own *Tool result:*
and answer from the fiction. There is no prompt that fixes a request which
should not have been put to a model at all.

`vibe intents` lists what is answered this way; `vibe intents "<line>"` says
which rule claims a line and runs nothing.

It claims **whole lines only**. `open`, `run`, `list` and `lock` are real
programs as well as real English, so "how do I open my downloads from a script"
still reaches the model.

**Its own commands.** In the chat window and at the `vibe ❯` prompt,
`/crew add writer --preset writer` runs that command, and so does the shell
spelling, `vibe crew add writer --preset writer` — every command that has a `/`
there. Both show their hints in the `/` form. A command that runs only from a
shell, such as `vibe channel serve`, keeps the `vibe` form: run it in a shell.

## It is also a shell

`synsh` answers everyday lines from a table in milliseconds — "what time is it",
"is firefox installed", "open youtube" — and vibe asks it first. A line `synsh`
recognises as a command is **run** rather than described, after showing you the
command and waiting. See [synsh](synsh).

## Voice

The voice stack is `synapse-voice`, the speech engine [Chibi](Chibi) uses too,
not a second copy: piper for speech, faster-whisper for dictation, with their
models, so both work offline. `vibe voice` reads answers aloud and takes
dictation; `vibe wake on` listens for its name, and the bar's assistant button
changes while it is listening — a window you cannot see is not a disclosure that
the microphone is open.

The listener ships **disabled**, and an update never turns it on. The switches
are in the control panel and in `syn-settings`, and the wake words are yours.

When a line wakes it, a short chime plays and the assistant button changes: a
blinking speech bubble while it works on the answer, a speaker while it says it,
the microphone again once it is listening. With the chat window closed, a
notification shows the words it heard and is replaced by the answer. No chime
means it did not catch its name. `chime = off` in `~/.config/synui/wake.state`
silences it, and `chime = bell` (any sound-theme name, or a file) changes it.

Hands-free, anything that would ask first (a command, a file write, a setting)
is not done; a notification names it, and you can ask again in the chat window.

`vibe voice level` checks your microphone the way the assistant hears it: a live
meter for 8 seconds, then *good*, *too quiet*, *too loud*, *silent*, or *the room
never reads as quiet* (music or a fan loud enough to count as speech). The bar's
mixer also shows a live meter under each input device.

## Backends

```bash
vibe provider anthropic          # persisted for the next start
VIBE_BACKEND=ollama vibe         # or per-invocation
vibe host desktop.lan            # synapd's TCP bridge on another host
VIBE_SYNAPD_HOST=10.0.0.5 vibe   # ... or for one run only
```

`synapd` is the default and needs no account. `ollama` and `llama_cpp` are for
local setups you already run. **`anthropic`** goes through the official SDK
rather than an OpenAI-compatible shim, so adaptive thinking, tool-use blocks and
the refusal stop reason survive; **`openai`** reuses the chat-completions path.

Keys live in your keyring where there is one and a 0600 file where there is not.
`syn-settings ▸ Assistant` sets the backend and stores the key from a window —
the field is masked, and the key never becomes a command-line argument at any
point.

## How it talks to synapd

synapd is a single-shot request/response daemon with **no structured
tool-calling**, so vibe drives its text tool path: the tools are described in
the prompt, the model emits `<tool_call>{…}</tool_call>` blocks, and vibe parses,
executes and feeds the result back, looping until the task is done. It sends a
`SYN_QF_RAW` query (see [synapd](synapd)) so it owns the whole chat template and
is not capped at synapd's short default answer length.

Owning the template matters: SynapseOS ships a **Mistral**, whose template has
no system role and rejects one, so the system prompt folds into the first user
turn. Emitting somebody else's turn markers at it produces an assistant that
invents its own.

## Expectations

The stock model is a 7B — fine for questions about your files and this machine,
small edits and scaffolding, and mediocre at *agentic* tool-calling. That is why
the desktop requests above do not go through it at all. Swap in a stronger GGUF
(drop it in as `/var/lib/synapd/models/synapse.gguf` and restart synapd), point
vibe at a larger backend over the bridge, or give it a cloud key.

It is pure Python — `python-rich` and `python-prompt_toolkit` come from the Arch
repos, so there is no venv. The app lives at `/usr/lib/vibe/app`, the launcher at
`/usr/bin/vibe`, and the chat window is quickshell rendering
`/usr/share/vibe/vibe.qml` in its own process.

See also: [synapd](synapd) (the backend and wire protocol), [synsh](synsh) (the
shell it asks first) and [Chibi](Chibi) (which shares its speech engine).
