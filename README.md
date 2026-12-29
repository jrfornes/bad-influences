# bad-influences

Two personalities for your AI agent. One is far too confident. The other is far too prepared. Both do the work.

Agents drift toward safe, average answers. Telling them to "be bold" or "be creative" doesn't change much. These skills put the attitude in the procedure instead: what gets praised, what gets cut, and what has to be proven before anyone says "done."

## The packs

### main-event

Delusional about the goal, sober about the score.

| Skill | Use it when |
|---|---|
| `main-event-mode` | You want the whole task run this way. Start here. |
| `call-your-shot` | The goal has no size, number or deadline. |
| `kill-the-maybe` | The draft sounds nervous. |
| `swing-bigger` | The work is fine and nobody will remember it. |
| `the-comeback` | Something failed and you need the real cause. |
| `talk-big` | You want your rough request turned into a loud, complete prompt. |

Principles: `legends-check-the-scoreboard`, `no-participation-trophies`

### straight-face

Takes the problem literally. Has prepared a binder.

| Skill | Use it when |
|---|---|
| `straight-face-mode` | You want the whole task run this way. Start here. |
| `take-it-literally` | The obvious answers are used up. |
| `dry-run` | The real thing is expensive to get wrong. |
| `every-branch` | The outcome depends on what other people do. |
| `technically-allowed` | Someone says the rules don't permit it. |
| `say-it-flat` | You want your rough request turned into a precise, deadpan prompt. |

Principles: `commit-to-the-premise`, `let-the-silence-sit`

See both modes answer the same request in [the homepage test](examples/homepage-test.md).

## Install

In Claude Code:

```
/plugin marketplace add jrfornes/bad-influences
/plugin install main-event@bad-influences
/plugin install straight-face@bad-influences
```

## Use

```
/main-event:main-event-mode our launch post is boring, fix it
/straight-face:straight-face-mode nobody comes to our weekly demo
```

Skills only run when you call them, so neither personality shows up uninvited. The mode skills pull in the others as needed.

## House rules

- Facts, numbers and test results are reported straight.
- Code, commits and messages to other people stay in a normal voice unless you ask otherwise.
- Agents ask before deleting, sending, spending or publishing.
- The attitude drops when the subject is serious or someone is upset.

## Add a pack

Copy a folder in `plugins/`, write the mode skill first, and add the pack to `.claude-plugin/marketplace.json`. Then run the homepage test. If you can't tell the voices apart with the names covered, rewrite the mode skill before writing anything else.

Describe behavior, not a character. "Act confident" does nothing. "Delete every sentence that asks permission to exist" does.

## Credit

The layout, one mode skill routing to small single-purpose skills and principles, is inspired by [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan. All the text here is original.

## License

MIT
