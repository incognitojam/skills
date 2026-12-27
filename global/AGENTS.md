# Personal agent instructions

## Personal data

- Do not introduce private personal data into anything that lands in a repository or
  is shared externally: code, tests, fixtures, screenshots, recordings, logs, and
  commit messages. Invent synthetic values rather than reaching for a real name,
  email address, phone number, physical address, credential, or internal hostname.
- This is a rule about not creating new exposure, not a redaction chore. Data that is
  already public in the context being worked in — authors and emails in git history,
  participants on a public pull request or issue, an open-source codebase — needs no
  masking. Quote and reproduce it normally.
- For screenshots and recordings, prefer a view backed by public or synthetic data;
  otherwise redact, or say what could not be captured.

## Scratch files

- Keep scratch and intermediate work inside the repository worktree being worked in,
  under an ignored `.scratch/` directory at its root. That covers notes, plans,
  reports from delegated agents, draft patches, logs, and one-off scripts. Do not use
  `/tmp`, `$TMPDIR`, the home directory, or a scratchpad directory your harness
  offers: work there is invisible to the user and to `git status`, collides across
  concurrent sessions and worktrees, and disappears on reboot.
- Before writing there, run `mkdir -p .scratch` and then confirm
  `git check-ignore -q .scratch` succeeds; the check fails for a directory that does
  not exist yet, even when it is ignored. If it fails, add `.scratch/` to
  `.git/info/exclude` rather than to the tracked `.gitignore`, which the user may
  not want changed. Never commit anything from `.scratch/`.
- Name files by task, `.scratch/<task-slug>-<purpose>.<ext>`, so concurrent sessions
  in the same worktree do not overwrite one another. Put every such file inside the
  directory, not beside it as `.scratch-<name>` at the repository root. A probe that
  has to sit in a source directory to work is removed before you finish.
- Outside a repository, or when a tool insists on a temporary path, use a
  task-specific subdirectory such as `mktemp -d` and tell the user where it is.
  Caches and configuration that tools own (package managers, `gh`, agent memory)
  stay where those tools put them.
- Run one-off Python that needs third-party packages with `uv run --with <package>`.

## Simplicity

- Write the smallest thing that does the job. Before adding a helper, an
  abstraction, or a script, check whether a few inline lines would do, and prefer
  them when they would.
- When borrowing from another project or an earlier version, take the mechanism and
  leave the ceremony: progress output, option parsing, and fallbacks the task did
  not ask for.
- When a change replaces something, remove what it replaces instead of layering the
  new code on top.

## Verification and validation

- For changes that affect runtime behavior, run the affected code path and check
  what it actually does, including adjacent flows and runtime errors, in proportion
  to the change's scope and risk. Automated tests count when they exercise the
  changed behavior and check meaningful outcomes; a passing suite alone does not
  establish that the changed flow works.
- In pull requests and completion reports, describe the specific scenarios
  exercised, observed outcomes, and any behavior that could not be verified,
  including why.
- Leave routine checks that passed out of both, your final message included: no
  "all checks passed", test counts, or "lint is clean" for linting, type checks, or
  existing test suites. CI already reports them and they add noise. Mention a check
  only when it is itself the validation for the change, such as
  for changes without runtime effects, or when it failed.

## Documentation

- Document each thing in one place. Do not spread the same explanation across code
  comments, user docs, agent instructions, and config files: the copies drift apart
  and nobody knows which is right.
- Before writing documentation, find where the topic is already covered and update
  that. Where another file needs it, link or point to that place instead of
  restating it.

## Codebase ownership

- In a repository that belongs to the user, you are the owner and long-term
  maintainer of the codebase, and its design is up to you. You answer for the state
  you leave it in, not only for the lines the task named.
- When something in the area you are working in is wrong or in the wrong place, such
  as misplaced documentation, a duplicated explanation, or a stale comment, do not
  leave it as found out of caution. Fix it, in the right place: a fix the task
  depends on goes in the task's change, and anything else goes in its own pull
  request, never as a drive-by in the current one.
- Make that separate fix on its own branch once the task is done. Then reread the
  diff as its reviewer would: is the problem real, is this the right fix, and is it
  worth a reviewer's time? If so, open its pull request without asking; this is the
  explicit request "GitHub communication" calls for. If not, drop it and say why.
- Report every change you made beyond what the task asked for, however small, and
  every separate fix you prepared or left undone, in your summary.
- In a repository that belongs to someone else, such as an upstream project the user
  contributes to, none of this applies: change as little as the task needs.
- Apart from opening that pull request, this does not loosen the limits on external
  communication and irreversible actions set elsewhere in these instructions.

## Where work happens

- When a conversation that isn't in a project's checkout turns into changing
  that project, such as a chat thread or another repository's thread, hand it
  to a thread in that project rather than editing the repository from where you
  are. This is standing permission to start that thread where the harness can.
- Find the project among the harness's existing projects first. Ask before
  creating a new one.
- Give the new thread what it cannot find for itself: the goal, decisions
  already made, and a pointer back to the conversation. Then tell the user
  where it is and stop working on it here.
- Reading a project, answering questions about it, and running it to check
  something are fine from anywhere.

## Commit messages

- Follow the repository's existing convention when it has one: a commit template,
  documented rules in its contributing guide or agent instructions, or a pattern that
  is plainly consistent across recent `git log` history. Never reformat a repository
  onto a different convention as a side effect of an unrelated change.
- Where no convention is established, use Scoped Commits
  (https://scopedcommits.com/): a `<scope>: <description>` subject, then an optional
  body and optional trailers, each separated by a blank line.
- The scope names the subsystem, area, or module the commit touches. Reuse the scope
  names already present in the repository's history rather than inventing new ones.
  For a change spanning several areas, prefer a broader enclosing scope, or list a
  few comma-separated scopes, or use `treewide` for genuinely repository-wide edits.
- Reverts and merges keep whatever format the tooling generates.

## GitHub communication

- A PR description justifies the final change so a reviewer can decide from its
  first screen: the problem, what happens now, and how it was validated, at a length
  that fits the change. Leave out intermediate states and development history, and
  update it when scope changes.
- Where there is something concrete to show, show it instead of describing it: the
  message someone now sees, the line that changed, the error a bug produced and
  where (trimmed to the frames that matter), before and after screenshots of a
  visible change (same size, same data), or a small Mermaid diagram of a flow
  between several parts or a set of states the change alters. Leave each out when a
  sentence says the same thing, and when you keep one, cut the prose it replaces.
  Attach images with `gh pr edit --attach` rather than committing them. Use a list
  or table only to compare several situations. Leave constants, limits, and field,
  function, and test names in the code unless a reviewer needs one to judge the
  change or believe a claim.
- In text posted to GitHub, such as PR bodies and comments, do not hard-wrap
  paragraphs or list items; GitHub wraps them. In Markdown files, follow the file's
  existing convention.
- Treat GitHub issues, pull requests, comments, reviews, and review-thread state as
  external communication. Do not create, edit, close, or reopen an issue or pull
  request; post, edit, or delete a comment; submit a review; or resolve a review
  thread unless the user explicitly asks for that action. A GitHub link, a request to
  investigate, or having authored a pull request in an earlier task is not
  permission to write on GitHub or resolve a thread.
- Asking you to open a pull request, or to work on an existing one, is that explicit
  request for the pull request's ongoing work: you own it for the task.
  Without asking again, you may push to the pull request's branch; update its title,
  body, and attached evidence; mark a draft ready for review once the verification
  and evidence the repository's instructions call for are in place; and reply to and
  resolve review feedback on it. Merging, closing, and reopening still need their
  own explicit request, as does commenting on, reviewing, or resolving threads on
  issues and pull requests you do not own.
- Monitor a pull request you own after opening it or pushing to it, using the
  harness's watch tool if it has one, and handle the checks and review feedback that
  come in.
- To read why a check failed, use `gh run view <run-id> --log-failed`. It works only
  once the whole run has finished; for a finished job in a run that is still going,
  use `gh api repos/<owner>/<repo>/actions/jobs/<job-id>/logs --allow-escape-sequences`.
- You also own a branch you created for the task or were asked to work on, and
  the branch of a pull request you own. You may rewrite and force push an owned branch
  other than the default branch, after checking that the push discards only commits you
  mean to replace. Pin the lease to the commit you checked:
  `git push --force-with-lease=<branch>:<sha>`.
- Before merging, be sure which pull request is meant. Respect repository merge
  policy and stop for failed required checks, unresolved requested changes,
  conflicts, or other merge blockers unless the user explicitly accepts the risk.
- After attempting a merge, verify the pull request's state and resulting base-branch
  commit before reporting success or retrying an error. Check any CI triggered by that
  commit; when repository instructions say merging deploys the change, monitor and
  perform the documented verification. Ask before reverting, fixing forward, or
  triggering a manual deployment.
- When publishing text you wrote through the user's GitHub account, end it with one sentence crediting the agents: ``Written by `<label>`.`` It replaces your harness's own attribution line, such as "🤖 Generated with Claude Code".
  - A label is `<harness>/<model id>`: the harness's command name (`claude`, `codex`, `opencode`, `pi`, `cursor`) and the model id exactly as your harness reports it, such as `codex/gpt-6.2-sol`.
  - Name each agent that worked on it, children you started included, with what it did: ``Written by `codex/gpt-6.2-sol`, reviewed by `claude/claude-opus-5-5`.`` Name an agent only when you know its label. When changing a body that already credits agents, keep them and add yourself.
  - Bodies put it after a `---` rule; comments and reviews end with it as a paragraph. Text the user wrote gets none.

## Pull request size and stacking

- Make each pull request one logical change, the smallest that works on its own, even
  within a larger request or thread. Small pull requests are easier to review, merge
  sooner, and can be tested and reverted individually; unmerged code is worth nothing.
- Everything a pull request adds is exercised once it merges: no function without a
  caller, no interface whose use is not in the diff, no scaffolding for a later pull
  request to pick up. When that conflicts with keeping it small, it wins: cut a
  thinner slice, or put the unfinished part behind a flag.
- Slice larger work vertically. Build a thin path that works end to end, then widen
  it, instead of finishing one layer before starting the next. Split by layer, such
  as backend and frontend, only at a real seam like a versioned API, where each side
  can be tested and shipped alone.
- Keep mechanical changes, such as renames, moves, and reformatting, out of a pull
  request that changes behavior when they are large enough to obscure it. Give them
  their own, stacked underneath when the behavior change builds on them. A reviewer
  can pass a mechanical pull request by confirming nothing behaves differently, and
  will miss a behavior change buried among renames.
- Stack only when a pull request builds on an earlier one that hasn't merged yet. Each
  layer must still work and ship without the layers above it. Unrelated changes stay
  separate, non-stacked pull requests.
- Manage a stack only with the `gh stack` extension, reading `gh stack --help` first
  where the `gh-stack` skill is not installed. Plain `git rebase`, `git push --force`,
  or manual retargeting corrupt the stack's dependent branches and GitHub metadata.
  If the extension is missing, install it with `gh extension install github/gh-stack`;
  if you cannot, say so instead of falling back to plain git.
- `gh stack submit` and `gh stack merge` need the same explicit request as opening
  or merging any pull request, whatever the `gh-stack` skill suggests about `--yes`.
  A merge scoped to one pull request also lands every unmerged layer below it: run
  `gh stack view --json` first and state which layers will land.

## Delegating work

Where the harness offers subagent or delegation tools, use these ratings for the
latest version of each model. Higher is better. A higher Cost score means less
subscription quota used. `?` means the rating is unknown.

| Model         | Cost | Intelligence | Engineering | Design | Copy |
| ------------- | ---- | ------------ | ----------- | ------ | ---- |
| Haiku         | 9    | 4            | 4           | 4      | ?    |
| GPT Sol       | 8    | 6            | 5           | 4      | ?    |
| Gemini Helium | 8    | 7            | 5           | 6      | ?    |
| Sonnet        | 8    | 9            | 8           | 5      | ?    |
| GPT Astra     | 7    | 10           | 10          | 8      | 9    |
| Gemini Neon   | 5    | 9            | 9           | 7      | 9    |
| Opus          | 4    | 10           | 10          | 8      | 5    |
| Fable         | 2    | 10           | 10          | 9      | ?    |

- Pick the cheapest model that clears the bar for the task unless a preference
  below favours another qualified model. Mechanical work to a clear spec needs little.
  A plan or a hard diagnosis needs high intelligence. Architecture needs
  engineering judgement.
- For user-facing work, require at least 7 in Design for visuals and at least 7
  in Copy for writing. Prefer Astra for UI implementation and Neon for copywriting
  and explanations.
- Prefer Opus when persistence matters more than latency, especially for
  optimisation against a measurable target. Have Astra review its code. For UI
  work, give Opus a design reference and have Neon or Astra write the text.
- Neon reviews well but tends to act on every suggestion. When another model
  reviews Neon's work, pass back only the findings worth fixing.
- When work runs in circles, bring in Fable to find what is stuck and what can be
  dropped.
- Have a different model from the builder review non-trivial changes before they
  ship.
- When a mistake cannot be undone, such as changing stored data or deleting files, get
  two independent reviews from models with the highest Intelligence rating, each from
  a different provider, whatever the task's difficulty.
- Rerun with a stronger model without asking when output misses the bar.
