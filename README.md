# handoff

Write one handover file so a fresh session can resume work almost exactly where the last one stopped.

Long sessions end badly. The context window fills, compaction eats the detail, and the next session starts from a polished summary that omits the thing that actually mattered: the edit still sitting in chat, which version of the document controls, and whether the next step was approved or merely suggested. This skill writes the file that prevents that.

It also runs unattended. Paired with the [cache-tax](https://github.com/Linkaloon/cache-tax) mod, `/handoff keepwarm` fires when a keepwarm window ends or after 50 idle minutes on a large conversation, so the handover exists before the cache goes cold and nobody has to remember to ask for it.

## Install

```
git clone https://github.com/Linkaloon/handoff ~/.claude/skills/handoff
```

Start a new session, then run `/handoff`.

`SKILL.md` is plain Markdown with YAML frontmatter. Nothing in it is specific to one tool, so any agent that accepts a system prompt can use it.

## Use

```
/handoff                         full handover of the session
/handoff just the drilling work   focus, scope or destination notes
/handoff keepwarm                unattended, no questions, writes one file
```

The file lands in the working folder as `YYYY-MM-DD_HHMM - handover.md`, or `_keepwarm_handover.md` in unattended mode. It never overwrites: a taken name gets `_2`, `_3` and so on.

## What makes it different from "summarize the session"

A summary records what happened. A handover records what is true now, and it is written for an agent that was not in the room.

- **It separates saved work from proposed work.** Settled wording still sitting in chat, an unsaved edit, a queued action, and an action attempted without confirmed success are four different states, and it will not collapse them into "done".
- **It never infers approval from silence.** Every next step is labelled agreed, agent-recommended or awaiting decision. A suggestion does not become a plan because nobody objected.
- **It says which version controls, and on what evidence.** Not the newest filename or the latest mtime. What the user actually said or did, labelled "user designated" or "agent inferred".
- **It distinguishes a path check from a content check.** "The file exists" and "I read it and it says this" are recorded differently, because the next agent will otherwise trust both equally.
- **It writes unknown as unknown.** No invented deadlines, commitments or figures, and no implication that a carried-forward number was recalculated.
- **It reads the file back** before reporting success, and reports failure honestly if it cannot.
- **It stands alone.** An earlier handover may add history but is never needed to reconstruct the current state.

It ends with a paste-ready resume prompt naming its own absolute path and the specific next action, so starting the next session is one copy and paste.

## Unattended mode

The `keepwarm` argument means nobody is at the keyboard. In that mode the skill asks no questions, requests no permissions, touches no network, and makes exactly one change: creating one new file. If a check is unavailable it records the limitation and carries on rather than retrying with broader access. If it cannot write to the working folder it writes nowhere else and reports a one-line failure instead of claiming a file was saved.

The `allowed-tools` line in the frontmatter is deliberately narrow: read, search, write, and five exact read-only shell commands. Worth reading before you install it.

## Make it yours

The Style line in the Rules section carries one set of conventions, Canadian spelling among them. Edit it. The structural rules, which separate fact from inference and saved from proposed, are the part worth leaving alone.

## License

MIT. Copyright (c) 2026 Jeremy Link. See [LICENSE](LICENSE).
