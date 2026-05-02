# AI-native CLI — a spec

A working spec for command-line tools designed for LLM agents
alongside humans. The pattern is being articulated independently by
several teams; this document doesn't claim to invent it. What it
tries to do is name it precisely, list the verifiable invariants,
and link the production implementations that already satisfy them.
See [Prior usage of the term](#prior-usage-of-the-term) for the wider
landscape.

This is a working draft, version 0.1. Feedback, push-back, and
alternative phrasings are welcome via Issues.

## The underlying idea

LLM agents are a new kind of operator. Anything that has *operated* a
system in the past — humans typing commands, shell scripts, CI
pipelines — has used the same primitive: the command-line interface.
The Unix philosophy spent fifty years optimizing that primitive:
composable, self-describing, deterministic, plain-text,
one-tool-one-job.

When agents arrived, the dominant response was to invent a parallel
universe: SDKs, MCP servers, custom transports, JSON-RPC schemas
delivered out-of-band. That works, but it splits the world in two — a
"human surface" (the CLI) and an "agent surface" (the MCP server) —
and now you maintain both, document both, debug both, and audit
both.

The AI-native CLI claim is simpler: **the existing CLI already does
most of what an agent needs.** The handful of additions are small,
local, and don't require a parallel ecosystem:

- A short embedded **skill** the agent reads up-front — the agent's
  equivalent of skimming a man-page preface (*what is this for, when
  do I reach for it?*).
- **Schema introspection** so the agent can pull only the actions it
  needs — the equivalent of `man -k` plus `--help <subcmd>`, but
  machine-readable.
- A **uniform structured output** so the agent doesn't have to parse
  free text — the equivalent of `git status --porcelain` or
  `kubectl -o json`, generalized.

Everything else — distribution (Homebrew, Cargo, npm, package
managers), discoverability (`<bin> --help`), debuggability (`strace`,
`2>&1 | jq`), reproducibility (the user can re-run the exact command
the agent ran) — comes for free. Humans and agents share one surface;
debugging an agent run looks like debugging a shell script, because
it *is* a shell command.

## What an AI-native CLI looks like

A single self-contained binary that:

1. **Ships an embedded skill** — a short markdown file (~100–500 lines)
   the agent loads once. The skill explains *when* and *why* to reach
   for the tool. It deliberately lists no actions.
2. **Exposes its surface through built-in schema introspection**, with
   a 3-level drill-down (the exact subcommand names vary; the shape
   doesn't):
   ```text
   <bin> schema                 # catalog: every action with category + summary
   <bin> schema <category>      # actions in that category
   <bin> schema <category> <action>  # full spec: parameters, examples, errors
   ```
   The agent discovers actions on demand, only when it needs them.
3. **Returns a uniform JSON envelope** for every action:
   ```json
   {"ok": true,  "result": { ... }}
   {"ok": true}
   {"ok": false, "error": {"code": 0, "kind": "user_error", "message": "..."}}
   ```
4. **Honours humans too**: meta commands (`version`, `skill show`, …)
   default to plain text; structured output is `--format json`
   opt-in. Action commands default to JSON, with `--format text`
   opt-in for piping.

## How an agent uses it

```text
1. Agent loads the skill (one markdown, declarative, ~200 lines).
   → It now understands when this CLI is the right tool.

2. The user asks: "open foo.R at line 42"

3. Agent has never used `editor open`, so it discovers:
   $ <bin> schema editor open
   → Returns the full ActionSpec: parameters, examples, errors.

4. Agent runs:
   $ <bin> editor open foo.R --line 42
   → {"ok": true, "result": {"id": "1A2B3C4D"}}

5. Agent parses the envelope and reports back to the user.
```

The static cost of the integration is the skill markdown — bounded
and predictable, regardless of how many actions the CLI exposes.

## Core principles

- **One binary, no SDK.** No language runtime to embed in the host. Ships
  through Homebrew, Cargo, npm, GitHub Releases.
- **Uniform structured output.** Every action returns `{ok, result | error}`
  (or an equivalent envelope). Agents learn the contract once, never
  per-tool.
- **Schema-as-discovery.** Three drill-down levels: catalog → category →
  full action spec. The agent never sees the full surface up-front.
- **Lockstep CLI ↔ skill version.** A single version constant drives both;
  the skill ships *inside* the binary. The agent can't load a skill that
  doesn't match the binary it's calling.
- **Audience-aware defaults.** Action commands default to structured
  output (agent-first); meta commands default to text (human-first).
  Either side opts in.
- **Discoverable contract.** Each schema entry traces back to its
  upstream API method (function, RPC, postback). The contract is
  inspectable without reading source.

## Where MCP fits

MCP isn't wrong — it's a different choice. The MCP model front-loads
every tool's description into the agent's context. For tools called
on nearly every prompt (filesystem, search), that overhead is
amortized; the front-load is the right tradeoff.

For tools with large surfaces called occasionally — a Workspace CLI,
an IDE bridge, a project-management tool — the front-load cost
dominates. Linearis measured it: ~500–700 tokens via schema-on-demand
versus ~13k for the Linear MCP. Mornati's "MCP vs CLI" study
([Mornati 2026](https://blog.mornati.net/the-future-of-agentic-tooling-mcp-servers-vs-cli-a-data-driven-comparison))
finds the same shape on a broader sample.

Both can coexist in the same binary. The Google Workspace CLI ships
both modes: a native CLI for shell use, and `gws mcp` exposes the
same surface via MCP for agents that prefer that contract. The
AI-native CLI is the *minimum* shape. MCP is one of several extensions.

## Reference implementations

Tools that adopt some or all of this pattern:

- **[`googleworkspace/cli`](https://github.com/googleworkspace/cli)
  (a.k.a. `gws`)** — Google Workspace CLI for
  Drive/Gmail/Calendar/Docs/Sheets/etc. Structured JSON output, 100+
  agent skills (`SKILL.md`) shipped with the binary, dynamic command
  surface built from the Google Discovery Service at runtime. The
  largest production-scale instance of the pattern.
- **[`linearis-oss/linearis`](https://github.com/linearis-oss/linearis)**
  — Linear.app CLI explicitly *"designed for LLM agents and humans
  who prefer structured data"*. Implements the exact drill-down:
  `linearis usage` (~200 tokens overview) → `linearis <domain> usage`
  (~300–500 tokens). JSON-only output.
- **[`aclemen1/rstudio-cli`](https://github.com/aclemen1/rstudio-cli)**
  — Rust CLI driving an RStudio Server/Desktop IDE. ~76 actions
  across 11 categories, embedded skill (`rstudio skill install`),
  3-level schema (`rstudio schema [<cat>] [<action>]`), uniform JSON
  envelope, audience-aware text defaults for meta commands.

## Prior usage of the term

The term "AI-native CLI" — and its close variant "agent-native CLI" —
has appeared in articles and product descriptions before this
document. The concept is being articulated independently in several
places. A non-exhaustive sample:

**As "AI-native CLI":**
- *MCP vs. CLI for AI-native development*
  ([CircleCI](https://circleci.com/blog/mcp-vs-cli/)).
- *CLI is ALL you need*
  ([Lucifer1004 on DEV](https://dev.to/lucifer1004/cli-is-all-you-need-4n2o)).
- *How AI is Revolutionizing CLI*
  ([guptadeepak](https://guptadeepak.com/the-command-line-revolution-how-ai-is-transforming-cli-for-everyone/)).

**As "agent-native CLI":**
- *Super CLI: The First-ever Agent-Native CLI*
  ([Jagtap, Oct 2025](https://medium.com/superagentic-ai/super-cli-the-first-ever-agent-native-cli-built-for-developing-and-optimizing-ai-agents-34c0bdc628ea))
  — explicit anteriority claim, applied to AI-agent development tooling.
- *CLI-Anything: Making ALL Software Agent-Native*
  ([HKUDS](https://github.com/HKUDS/CLI-Anything)) — academic project.
- *Why CLI is the New MCP for AI Agents*
  ([OneUptime, Feb 2026](https://oneuptime.com/blog/post/2026-02-03-cli-is-the-new-mcp/view)).

**Articles describing the same concept without coining a single term:**
- *Making your CLI agent-friendly*
  ([Speakeasy](https://www.speakeasy.com/blog/engineering-agent-friendly-cli)).
- *Writing CLI Tools That AI Agents Actually Want to Use*
  ([Uenyioha on DEV](https://dev.to/uenyioha/writing-cli-tools-that-ai-agents-actually-want-to-use-39no)).
- *Learn To Love the CLI With Agentic LLMs*
  ([The New Stack](https://thenewstack.io/learn-to-love-the-command-line-interface-with-agentic-llms/)).
- *What is a CLI, and why do AI agents like using them?*
  ([parallel.ai](https://parallel.ai/articles/what-is-a-cli)).

What this document tries to add to the conversation is **a crisp,
implementation-anchored spec** — three concrete mechanisms (embedded
skill, schema drill-down, JSON envelope), six invariants, and a list
of production CLIs that already satisfy them — rather than the
looser "agents like CLIs" thesis those earlier writings develop.

## Related reading

- *MCP vs CLI: Measuring the Real Token Cost for AI Agents*
  ([Mornati, 2026](https://blog.mornati.net/the-future-of-agentic-tooling-mcp-servers-vs-cli-a-data-driven-comparison)).
  Empirical measurement of token cost per call across MCP and CLI;
  the gateway-pattern recommendation is essentially this pattern.
- *Structured CLI Output as Pipeline Glue*
  ([Kinney](https://stevekinney.com/courses/self-testing-ai-agents/structured-cli-output-as-pipeline-glue)).
  On treating CLI invocation as a pipeline step the agent's
  structured output flows through.
- *The Binary Skill: High-Performance Agentic Orchestration via CLI*
  ([Mysore, 2026](https://medium.com/@visrow/the-binary-skill-high-performance-agentic-orchestration-via-cli-4de657a7c75e)).
  Same idea framed as orchestration via local executables.
- *Anthropic Skills* (Claude Code skills, Cursor skills, etc.). The
  "skill" half of the pattern is now industry vocabulary; this
  document is mostly about how a CLI should *expose* itself given
  that vocabulary.

## Status

Draft 0.1. The pattern is shaped by the implementation experience of
the reference CLIs cited above; the abstraction may shift as more
tools adopt it.

## License

The text of this document is released under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — feel free
to fork, adapt, and cite.
