# grill-me-claude

`grill-me` and `grilling` agent skills, fine-tuned for [Claude Code](https://claude.com/claude-code).

## Origin

Both skills come from Matt Pocock's [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/productivity/`), under the MIT license (see [LICENSE](LICENSE)).

## Changes from upstream

`grill-me` is unchanged. `grilling` is adapted to Claude Code's `AskUserQuestion` tool:

- Each round of questions goes through `AskUserQuestion` instead of a numbered plain-text list, with the recommended answer first and marked "(Recommended)". Rounds larger than the tool's 4-question limit are split across parallel calls.
- Text typed into the "Other" box counts as a settled answer. Options are never worded as deferrals ("let me explain").
- Design decisions (UI, layout, code/config/API shape) get their mockups or snippets printed in the chat, one block per option, in a turn of their own: the question is asked in the next turn, once the user has read them, since the question dialog covers text written in the same turn and the tool itself has no previews in the terminal.
- If the user rejects the `AskUserQuestion` call itself, ask before falling back to plain text.

## Install

As a Claude Code plugin:

```
/plugin install grill --marketplace Suolumi/grill-me-claude
```

On older Claude Code versions, add the marketplace first:

```
/plugin marketplace add Suolumi/grill-me-claude
/plugin install grill@grill-me-claude
```

The skills are then available as `/grill:grill-me` and `/grill:grilling`.

Or as standalone skills: copy both directories from `plugins/grill/skills/` into `~/.claude/skills/`. `grill-me` only invokes `grilling`, so install both.
