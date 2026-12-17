# The Arcturion Brain

A governed memory for AI agents. It's a typed knowledge graph with a write validator, a command risk check and an advisory tier, all served from one implementation over a CLI, MCP and a local HTTP port.

**Get it:** [Governed Agent Memory Starter on Gumroad](https://arcturiontech.gumroad.com/l/arcturion-brain) · $149 · commercial software from Arcturion Technologies. This page describes the product; the source ships with the kit.

## The problem

Agents forget. They repeat decisions you already retired, write malformed or secret-bearing notes, and every harness you use enforces different rules.

## What it does

You keep notes as Markdown you can read. The Brain indexes them into a graph that knows what replaced what. It answers "may I write this?" and "may I run this?" with the same verdict, whether the caller is an MCP client, a shell script or `curl`.

```text
$ brain query "where does the tide data come from" --limit 1 --radius 1   # output trimmed
state: answer
- Tide data source  <corpus/decisions/tide-data-source.md>
- Scraped tide tables [superseded] (via supersedes)
$ brain check-risk "rm -rf /"
decision: block
rule_id: rm-recursive-root
tier: red
$ brain query "quantum banana submarine"
state: no_match
```

- **A typed graph.** Frontmatter such as `depends_on`, `supersedes` and `part_of` becomes typed edges, drawn from one vocabulary of 82 predicates. A test keeps the validator's list identical to that vocabulary.
- Honest retrieval. Full-text and title matches are fused by rank. A superseded note is always shown after the one that replaced it, and when nothing matches the answer is `no_match` instead of a guess.
- **A write validator** that blocks secret-shaped strings, invalid status values and writes to the Brain's own database, settings and hook scripts.
- A risk check that blocks a short list of destructive commands (recursive delete of a root or home folder, disk overwrite, pipe-to-shell, force-push to main) and fails closed if a configured hook is missing or crashes.
- **One verdict everywhere.** The CLI, MCP and HTTP layers only parse input and call one function, so they can't drift apart. Tests compare the HTTP and MCP results.
- An advisory tier that rates an action green, yellow or red by asking whether it can be undone in a minute, whether it reaches a big or new audience, and whether it moves private data. It is advice about where to pay attention, not permission.

## What's in the kit

- The full Python source and test suite. The only required dependency is PyYAML; vector search is an optional extra.
- An invented demo corpus about a tide kiosk for a small museum, so the quickstart runs in two minutes.
- Setup for MCP clients, plain HTTP and shell hooks.

## Limits, stated plainly

- The risk rules are regular expressions. They catch common mistakes, not a determined caller, and the Brain is not a sandbox.
- It only checks what your harness asks it to check. A pre-tool hook has to call it.
- The HTTP server listens on 127.0.0.1 only and has no authentication.
- Retrieval has been tested on the small demo corpus only. No accuracy or speed figures are claimed; it suits thousands of notes, not millions.
- Python 3.11 or newer on macOS or Linux. Windows is untested.

---
Arcturion Technologies
