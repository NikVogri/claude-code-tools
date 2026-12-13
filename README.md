# Claude Code Tools

This is my personal stash of agents, slash commands and skills for [Claude Code](https://claude.com/claude-code). Drop the folders into `~/.claude/` if you want them everywhere, or into a project's `.claude/` folder if you only want them there.

```
agents/     subagents Claude can hand work off to
commands/   slash commands you type, like /implement
skills/     instructions Claude pulls in when it needs them (or when you ask)
```

### What you need installed

Most of this works out of the box, but the review commands lean on a couple of outside tools:

- **The [ponytail](https://github.com/DietrichGebert/ponytail) plugin.** It isn't part of this repo, so you have to install it yourself. `/full-review` calls its `/ponytail:ponytail-review` command, and `/ponytail-plan-review` loads its `ponytail:ponytail` skill for its rules. Without it, `/ponytail-plan-review` has nothing to check against, and `/full-review` and `/full-plan-review` run with one reviewer fewer. To install it, run these in Claude Code:

  ```
  /plugin marketplace add DietrichGebert/ponytail
  /plugin install ponytail@ponytail
  ```

  If you install it at project scope, it's only there for that one project. Use user scope if you want it everywhere.

- **The GitHub Copilot CLI** (`copilot`), signed in. You only need it for `/copilot-review`.

---

## Agents

There are just two.

### `coder` ([file](agents/Coder.md))
This one writes the code, and nothing else. You give it a plan that's already been approved and it builds it. It won't redesign anything or do its own review. If the plan looks off, it stops and tells you instead of guessing. It sticks to the project's existing style, leaves unrelated code alone, and finishes with a quick rundown of what it changed. Runs on Opus, and `/implement` uses it for every chunk.

### `DocsExplorer` ([file](agents/DocsExplorer.md))
Use this one when you need up-to-date docs for a library. It looks everything up in parallel, tries Context7 first, and if that comes up empty it goes to the web. On the web it looks for `llms.txt` or plain markdown docs before it scrapes HTML pages. You get back a short section per library with the source, the key info and some code examples. Runs on Sonnet.

---

## Commands

### The main workflow

**`/implement <task>`** is the big one, and it pulls most of the other tools together. Roughly:

1. **Planning.** If the task is fuzzy, it grills you first (see the `grilling` skill). Then it writes a plan, with mermaid diagrams where they help, and splits it into chunks small enough to review one at a time. If you want, it'll also run the plan through `/full-plan-review` a few times before showing it to you. Nothing gets built until you say go. The approved plan is saved to `.claude/plans/<task>.md`, and from then on that file is what everything works from.
2. **Building, one chunk at a time.** The `coder` agent writes the chunk. Then the project's checks run (build, types, lint, tests, whatever it has), UI changes get a look in the browser, and the diff gets checked for leaked secrets and new dependencies. After that the diff is compared against what the chunk was supposed to do, and `/full-review` reviews it. Then it waits for you to say "continue".
3. **Wrapping up.** There's one last review of everything, then `/write-summary` for the PR. If something went wrong that's likely to happen again, it adds a rule to `CLAUDE.md`. If the architecture changed, it offers to update the docs.

For small stuff (one or two files, nothing to decide) it takes a shortcut: one chunk, no grilling.

**`/write-summary`** writes your PR title and description. It uses your `.github/PULL_REQUEST_TEMPLATE.md` if you have one (and a simple default layout if you don't), works out which branch you branched off, reads the diff and fills in the template. The writing is plain and to the point, and the title looks like `feat: something (#<nr>)`. You get two code blocks you can paste straight into GitHub.

### Reviewing code

**`/code-review [MODE]`** does a thorough review of whatever's changed, plus the files that code touches. It checks that you're using the surrounding code the way it's meant to be used, watches for architecture problems, and checks against `SPEC.md` if there is one. You can narrow it with `BUGS`, `SECURITY`, `PERFORMANCE`, or mix them like `BUGS,SECURITY`. Findings get a 1–10 score and a colour so you can skim them.

**`/copilot-review`** hands the review to GitHub Copilot's CLI instead. Copilot isn't allowed to push, delete or write anything. Claude only tidies up the output. It doesn't add its own opinions, and if Copilot fails it doesn't quietly do the review itself.

**`/full-review [scope]`** runs `/code-review` and the `ponytail` plugin's review side by side, merges the duplicates, and gives you one table sorted from 🔴 to 🟢 that shows who found what. By default it looks at everything on your branch compared to the default branch, plus uncommitted changes. If one reviewer can't run (for example, ponytail isn't installed), it says so and the other carries on.

#### Adding another reviewer

Any review command can be added to `/full-review`. Open [`commands/full-review.md`](commands/full-review.md) and add it to the numbered list in **Step 1**. For example, `/copilot-review` isn't part of `/full-review` right now, but adding it is a one-line change:

```markdown
1. `/code-review`
2. `/ponytail:ponytail-review`
3. `/copilot-review`
```

The rest works on its own. Each reviewer runs in its own subagent, which is told to return findings in the shared format (severity, location, issue, fix). The new reviewer then shows up in the "Found by" column and gets its own count line under the table.

Some things to keep in mind:

- **Scale:** Step 2 already maps 1–10 scores and ponytail's "must / should / nice to have" groups to Critical / High / Medium / Low, and anything else goes to the closest level. If your reviewer has a weird scale, add a line for it there so the merged severities stay consistent.
- **Scope:** some reviewers ignore the scope you pass in. Copilot is one: it finds the diff itself and always reviews the whole branch. For a reviewer like that, add a note to its line telling the subagent to drop findings outside the scope, for example `` 3. `/copilot-review` (it ignores the scope, so keep only its findings that are inside the scope) ``. Otherwise, inside `/implement`, it'll report on more than the current chunk.
- **Setup:** whatever the reviewer needs has to be installed. For Copilot that's the `copilot` CLI, signed in.

Plan reviewers work the same way: add them to Step 1 of [`commands/full-plan-review.md`](commands/full-plan-review.md).

### Reviewing plans

These catch problems before any code exists, when fixing them is still cheap.

**`/plan-review <plan>`** reads the plan, then reads the actual code to see if the plan's claims are true. It looks for files or functions that don't exist, work the plan forgot, design problems, things that break `CLAUDE.md` rules, and chunks that are too big or would break the build. Every finding has to point at something concrete.

**`/ponytail-plan-review <plan>`** asks one question for each step: is this the smallest thing that works? Does it need to exist at all? Is there already something in the codebase that does it? Can the standard library or an installed dependency handle it? Could it just be one line? It calls out over-engineering and finishes with a verdict.

**`/full-plan-review <plan>`** runs both of those together and merges the results into one table. `/implement` uses it in its planning loop.

If you don't pass a plan file to any of these, they pick the newest one in `.claude/plans/`.

---

## Skills

Some skills are **manual only**. Claude won't reach for them by itself, so you have to call them by name. The rest Claude can load on its own when they fit the task.

### Thinking things through

- **`grilling`** asks you question after question until you both actually agree on what you're building. It keeps track of which decisions depend on which, asks everything it can ask right now in one numbered batch, and suggests an answer for each one. If it needs a fact it can look up, it looks it up instead of asking you.
- **`to-questionnaire`** *(manual)* is for when you're stuck on something only someone else knows. It asks who it's for and what you need back, then writes a questionnaire you can send them or go through together in a meeting.
- **`handoff`** *(manual)* squashes the current conversation into a handoff doc so a fresh session can pick up where you left off. It links to existing files instead of copying them, suggests which skills to load, and strips out secrets.
- **`research`** sends a background agent off to dig into a question using primary sources (official docs, source code, specs), and writes up what it found, with sources, as a markdown file in the repo.
- **`retro`** *(manual)* looks back at a coding session and suggests changes to the setup so the next one goes better. Things like missing pointers to the right files, checks that would've caught a mistake, review rules, a bloated `AGENTS.md`, wasteful tool calls, or info the agent couldn't get to.
- **`wait-what`** *(manual)* is basically "wait, I lost you". Claude re-explains its last message with more context, in simpler language, using the project's own terms (from `CONTEXT.md`, if there is one).

### Design and writing

- **`codebase-design`** gives Claude a shared vocabulary for designing "deep" modules: a lot of behaviour hidden behind a small, simple interface. It covers things like seams, adapters and the "what if I deleted this?" test, plus ideas for making code easier to test. It comes with two extra files: [`DEEPENING.md`](skills/codebase-design/DEEPENING.md) for safely merging shallow modules, and [`DESIGN-IT-TWICE.md`](skills/codebase-design/DESIGN-IT-TWICE.md) for having a few subagents sketch different interfaces so you can compare them.
- **`writing-for-agents`** is a guide to writing docs that agents read, like skills and `CLAUDE.md`. It covers how to word the short descriptions that decide when a skill gets loaded, what belongs in the main file and what should live in a separate one, and how to write steps with a clear "done" point. [`SKILL-MECHANICS.md`](skills/writing-for-agents/SKILL-MECHANICS.md) covers the skill-specific bits.

### Coding style

These are mostly short lists of house rules.

- **`typescript-expert`**: no `any`, no `enum`, no `!` non-null assertions. Prefer `type` over `interface`, explicit return types on public functions, and errors you can see in the types.
- **`bun-first`**: use Bun for everything (running code, installing packages, scripts), but Vitest for tests and Vite for builds.
- **`modern-best-practice-react-components`**: React 19+. Keep components small, stay away from `useEffect` and extra state, work values out while rendering, and fetch with TanStack Query. Comes with the ["You Might Not Need an Effect"](skills/modern-best-practice-react-components/references/you-dont-need-useeffect.md) guide.
- **`modern-best-practice-nextjs`**: App Router, server components by default, server actions for writes, `loading.tsx` / `error.tsx`, and the Metadata API. Next changes a lot, so it tells Claude to check the current docs.
- **`modern-accessible-html-jsx`**: semantic HTML, proper heading order, real elements before ARIA, labels on every input, and useful `alt` text.
- **`modern-tailwind`**: utilities first, a consistent class order, `data-*` / `aria-*` / `group` / `peer` variants, container queries, and go easy on `@apply`.
- **`use-modern-browser-apis`**: use what the browser already gives you (Popover, View Transitions, observers, Web Locks, workers, and so on) before adding a library, with a fallback for browsers that don't support it.
- **`web-security`**: the basics. Don't trust input, don't inject raw HTML, keep tokens in HTTP-only cookies, check permissions on the server, use CSP, and don't log sensitive stuff.

---

## How it all connects

```mermaid
flowchart TD
    I["/implement"] --> G[grilling]
    G -. need someone else's answer .-> Q[to-questionnaire]
    I --> P[plan + chunks]
    P --> FPR["/full-plan-review"]
    FPR --> PR["/plan-review"]
    FPR --> PPR["/ponytail-plan-review"]
    P -->|approved| C[coder agent]
    C --> V[run project checks]
    V --> FR["/full-review"]
    FR --> CR["/code-review"]
    FR --> PTR["ponytail review (plugin)"]
    FR -->|all chunks done| WS["/write-summary"]
```
