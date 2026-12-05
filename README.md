# CS6983 HW5: Custom Skill + MCP Integration

Jingyi (Gin) Fu. Everything here is for my P3 project, [AI Planning Companion](https://github.com/Gingobell/ai-planning-companion).

## Part 1: Custom skill, `clear-review`

`/clear-review` reviews a pull request the way our team does: one comment point per C.L.E.A.R. letter, checks run on the PR merged with current main, and a draft shown to me before anything is posted. Before I push my own work, it also checks what main and my partner's open PRs changed.

- v2 (current): [.claude/skills/clear-review/SKILL.md](.claude/skills/clear-review/SKILL.md)
- v1: [.claude/skills/clear-review/SKILL.v1.md](.claude/skills/clear-review/SKILL.v1.md) (renamed so only v2 loads as a skill)
- Real use: [evidence/part1-skill/clear-review-real-use.txt](evidence/part1-skill/clear-review-real-use.txt)

The skill was written for the P3 repo, where it lives at the same path. It refers to that repo's CLAUDE.md and pre-push hook, so it runs there, not in this folder. v1 was merged in P3 [PR #67](https://github.com/Gingobell/ai-planning-companion/pull/67) and v2 in [PR #71](https://github.com/Gingobell/ai-planning-companion/pull/71).

**What changed from v1 to v2, and why.** I used v1 on three real tasks: reviewing two of my partner's PRs, and the pre-push check on several pushes. Each change in v2 comes from something that went wrong or was missing:

1. The pre-push check sometimes looked at the wrong branch (when the command was `git checkout x && git push origin x`). v2 checks the branch named in the push command.
2. Two real problems found in reviews weren't on the checklist: client and server treating the same value differently, and a scope decision written in the wrong document. v2 adds both.
3. Claude once posted a short PR comment without showing it to me. v2 says every comment is shown first.

## Part 2: MCP integration, Neon

The Neon MCP server connects Claude Code to our database. Each Vercel preview deployment gets its own Neon branch, so Claude can now check what's on each preview database itself. It's set up read-only and limited to our one project.

- Config: [.mcp.json](.mcp.json)
- Setup steps, a troubleshooting note, and the demonstrated task: [docs/mcp-setup.md](docs/mcp-setup.md)
- Session log of the demo (every tool call and its result): [evidence/part2-mcp/neon-demo-session.txt](evidence/part2-mcp/neon-demo-session.txt)

Demonstrated task: check whether a new migration is applied on [PR #72](https://github.com/Gingobell/ai-planning-companion/pull/72)'s preview database, and find old preview branches to clean up.

## Part 3: Retrospective

[docs/retrospective.md](docs/retrospective.md)

## Evidence

Everything showing the skill and MCP in action is in [evidence/](evidence/):

- [part1-skill/](evidence/part1-skill/): real uses of `clear-review` v1 and the v2 hook test
- [part2-mcp/](evidence/part2-mcp/): the Neon MCP demo session log, and a screenshot of `neon` connected as a project server in Claude Code ([neon-connected.png](evidence/part2-mcp/neon-connected.png))
