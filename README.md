# Project Overhaul

**Redesign a workflow without breaking the work that depends on it.**

A team keeps sending a draft instead of the approved guide. Moving the file seems easy, but a scheduled job still reads the old path. Project Overhaul asks your agent to trace both routes, compare fixes, and show how to test and reverse the change **before it touches the project**.

[Install](#install) · [Try it](#try-it) · [How it works](#how-it-works) · [English skill](SKILL.md) · [한국어 원본](docs/ko/개편작업.md)

## When to use it

Use it when a change affects how people classify, find, approve, maintain, or hand off work. That includes folders, documentation, operational workflows, and the automations that connect them.

| Request | Expected behavior |
| --- | --- |
| “Group these notes under the existing headings.” | Return the grouped notes. Skip the overhaul process. |
| “Redesign the headings and decide who owns each queue.” | Investigate, compare designs, test the handoff, and stop for approval. |
| “Consolidate these copies. One might be our only backup.” | Identify unique content and recovery roles before proposing any removal. |

**Requirements:** This is an instruction-only agent skill, not a standalone program. A full overhaul needs a lead that can call at least two other real agents for independent proposals and written challenges, plus a tester who did not design the solution. If the host cannot support this, the agent should explain what is missing and stop. Installing the skill does not enable delegation, grant access, or enforce permissions at the system level.

## Install

Install just [SKILL.md](SKILL.md) in a folder named `project-overhaul`. The repository name ends in `-skill`; the installed folder name does not. No clone, extra packages, or private work logs are required.

### Manual installation

1. Open [SKILL.md](SKILL.md), select **Raw**, and save the plain text as `SKILL.md`, not as an HTML page.
2. Pick **one** destination below. Create the parent folders if needed. Review any existing installation before replacing it.
3. Open a new session. For a project installation, launch the tool inside that project. Invoke the skill explicitly as shown below.

| Tool | Personal installation | Project installation | Invoke |
| --- | --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/project-overhaul/SKILL.md` | `.claude/skills/project-overhaul/SKILL.md` | `/project-overhaul` |
| [Codex CLI](https://developers.openai.com/codex/skills/) | `~/.agents/skills/project-overhaul/SKILL.md` | `.agents/skills/project-overhaul/SKILL.md` | `$project-overhaul` |

Here `~` means your home directory. Project paths are relative to the project root. These instructions cover local tools, not hosted chat sessions.

### Terminal installation (macOS or Linux)

Alternatively, choose one personal destination in the block below. It downloads the versioned instructions with `curl`, does not run downloaded code, and stops if the skill folder already exists.

```sh
(
  set -eu
  dir="$HOME/.claude/skills/project-overhaul"     # Claude Code
  # dir="$HOME/.agents/skills/project-overhaul"   # For Codex CLI, uncomment this line
  url="https://raw.githubusercontent.com/thyeon625-pixel/project-overhaul-skill/v2026.12.21.4/SKILL.md"
  mkdir -p "$(dirname "$dir")"
  mkdir "$dir"
  if ! curl -fsSL "$url" -o "$dir/SKILL.md"; then
    printf '%s\n' 'Download failed. Check the new folder before retrying.' >&2
    exit 1
  fi
  head -n 8 "$dir/SKILL.md"
)
```

The first lines should include `name: "project-overhaul"` and version **2026.12.21.4**. That verifies the file, not whether the host can run multiple agents.

## Try it

In Claude Code, start with `/project-overhaul`. In Codex CLI, select `$project-overhaul`. Add this request in the agent chat, not in your shell:

> Review our shared documentation workflow. Writers sometimes send a draft instead of the approved guide. Compare keeping the layout, changing the entry point, and restructuring it. Check what still references the existing paths. Give me a proposal and rollback plan only. Do not change files.

Expect a report that separates observations from simulations. If access is missing, the agent should identify the gap rather than inventing an inventory. If delegation is unavailable, expect a clear stop, not a fictional panel of reviewers.

For a smaller test, ask: “Group these notes under the existing labels: Draft: check title. Approved: release guide.” You should get a grouped list without a redesign report.

## How it works

The lead asks for independent proposals before reviewers see one another's answers. Each side challenges a concrete claim. The lead decides from evidence rather than polling the agents.

| Phase | Question | Output |
| --- | --- | --- |
| 1. Trace actual work | Who needs what, and what depends on it? | Requirements, baseline behavior, dependencies in both directions |
| 2. Identify duplication | Is it a redundant copy, another route, or a recovery copy? | Candidates to consolidate and items to protect |
| 3. Compare options | What would we build from scratch? Would a smaller change do as well? | Current, targeted, and redesigned options compared on the same task |
| 4. Assign responsibility | Which version is authoritative? Who picks up unfinished work? | Structure, ownership, handoff route, and migration order |
| 5. Test with a newcomer | Can someone use the design without coaching? | A normal task and an independently chosen counterexample |

**Approval is a separate decision.** The agent stops after the first report. You can approve a subset, request revisions, or decline. For example: “Approve the index change only. Leave the originals, backups, and scheduled jobs untouched.” New deletions or wider scope need separate approval.

After approval, the agent checks for intervening edits, applies only agreed changes, and repeats the task at the actual point of use. If verification fails, it stops the affected transition, protects new edits, and follows the approved rollback plan. A matching file count alone is not proof of recovery.

### How to read the result

Look for separate judgments on **fitness for purpose, efficiency, clarity, safety, and continuity**. A demonstrated failure is *not met*. Missing evidence is *undetermined*. A quick automated check does not prove the entire job got faster, and a successful local test does not prove another person received or used the result.

## Troubleshooting and maintenance

- **Skill missing:** Check the exact folder name and filename, restart the client, and try explicit invocation. In Codex CLI, check `/skills`. Avoid duplicate personal and project copies.
- **Agent stopped before the report:** Check whether the host allows independent agents, cross-review, and access to the agreed scope. Do not substitute a single agent playing several roles.
- **Update:** Compare your installed file with [the current English instructions](SKILL.md). Preserve local edits before replacing a copy. The terminal example is pinned to the version shown above.
- **Remove:** Remove only the skill file you installed, then remove its folder if empty. Do not remove a shared skills directory.
- **Capture a lesson:** Use an authorized private record. Note the version, evidence, counterexample, and proposed test. Keep project-specific records out of this public repository.

## Source

The English edition follows the [Korean original](docs/ko/개편작업.md), version **2026.12.21.4**. The source is included for comparison, not as a second installation. The accompanying Korean log is a blank template. The English skill uses a private record designated by the user instead of a fixed local path.
