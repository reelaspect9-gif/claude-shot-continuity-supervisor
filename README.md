# Shot Continuity Supervisor for Claude Code

Use when adjacent shots first enter the timeline or a shot is replaced. Checks story state, screen direction and action continuity across cuts and Mix transitions.

## Install

1. Review the [agent definition](.claude/agents/shot-continuity-supervisor.md) and download the [raw Markdown](https://raw.githubusercontent.com/reelaspect9-gif/claude-shot-continuity-supervisor/main/.claude/agents/shot-continuity-supervisor.md).
2. Save it as `.claude/agents/shot-continuity-supervisor.md` in the project you want to use. For user-wide availability, choose `~/.claude/agents/shot-continuity-supervisor.md` instead. Preserve the filename and YAML header. Compare an existing same-name definition before replacing it.
3. Open Claude Code in the project and check `/agents` for `shot-continuity-supervisor`. If a manually added definition is missing, restart the session and check its location. [Claude Code subagent documentation](https://code.claude.com/docs/en/sub-agents)

## Try it

> Use shot-continuity-supervisor on this assignment. Review the two cuts around the lantern handoff. Compare the last and first readable prop states, screen direction and the dissolve. Return a frame range and a correction for each actual discontinuity.

Supply the approved brief, versioned source files, shot IDs or frame ranges, and the available references. Specify review only or authorize a scoped, reversible change. Verify the resulting delegation in Claude Code and inspect the returned artifact or evidence.

## What to verify

A matched pair of frames plus full-speed playback makes the repaired transition intelligible. Preserve deliberate discontinuities and record the evidence for each exception.

This Markdown definition relies on the media, software and permissions available in your session. Publication checks cover file contents. Live Claude Code invocation and media production have not been tested for this release.
