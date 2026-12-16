---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round, using the **AskUserQuestion** tool — never plain-text question lists. Put your recommended answer first in the options list and mark it "(Recommended)" in the label, per that tool's own convention. Give each question a real set of distinct options (not just a recommendation plus filler). The tool caps a single call at 4 questions, so if the frontier is larger, split it across multiple AskUserQuestion calls in the same turn (in parallel) rather than trimming the frontier or falling back to text. Wait for the user's answers before the next round.

A question also caps at 4 options. When a **multi-select** question has more than 4 worthwhile ideas, don't drop any: split them across several questions sent in the same call, worded "(part 1 of N)", "(part 2 of N)", and say that picks from all parts count together. Group the parts by theme when that makes sense, but give each part at least 2–3 options. Put the recommended or strongest ideas in part 1. Treat all parts as one decision in the design tree. Never split a single-select question, because the user could then pick one option in each part. Keep the 4 best options and let "Other" cover the rest.

The user can always answer by typing their own text directly into the built-in "Other" box instead of picking a listed option — that typed text **is** their settled answer for that decision, not a request to defer or explain later. Treat it exactly like picking a listed option: fold it into the design tree and move on to the next round. Never word a listed option as a deferral (e.g. "let me explain", "I'll clarify") — a deferral option just re-asks the same question a beat later for no reason, when the user could have typed the real answer immediately via "Other".

Design decisions (how something looks or is laid out: a UI, a menu, a page, a diagram; or the shape of code, config or an API) need something to compare side by side. AskUserQuestion has no `preview` field in the terminal (the tool rejects it), so show the previews in the chat instead: first print each option's ASCII mockup or snippet as its own code block, headed by the option's exact label. Let that text render: write it, then make the AskUserQuestion call after it, never as the only content of the message. The question refers to them ("see the mockups above") and keeps its plain options with the free-text "Other" box; describe the trade-offs in each option's `description`.

If AskUserQuestion itself gets rejected (the user declines the tool use, not just an option inside it), that is not necessarily a signal to stop using the tool — check with the user first. They may want the same questions re-asked through the tool rather than switched to plain text; only fall back to plain text if they say so.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent to find it; don't ask the user for anything you could look up yourself. Don't block on it: a running exploration is an unsettled prerequisite, so only the questions downstream of it wait for the sub-agent to report; ask the rest of the frontier now. The _decisions_ are the user's: put each to them and wait.

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.
