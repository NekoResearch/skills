# NekoResearch development skills

Organization-wide agent skills for NekoResearch projects. Each skill follows the Agent Skills convention: a directory with a `SKILL.md` carrying `name` and `description` frontmatter.

## Skills

- `skills/tigerstyle/SKILL.md`: write, design and review code in TigerStyle. Safety first, then performance, then experience. Explicit limits, assertions, zero unnecessary dependencies.
- `skills/supertree/SKILL.md`: create, use and clean up fast copy-on-write Git worktrees with the `supertree` CLI. Use for any isolated worktree or parallel agent workflow.

## Install

Install a single skill into your agent's user-level skills directory with the `skills` CLI:

```sh
npx skills add NekoResearch/skills --skill tigerstyle --global
npx skills add NekoResearch/skills --skill supertree --global
```

Install every skill in this repo:

```sh
npx skills add NekoResearch/skills --global
```

Target a specific agent:

```sh
npx skills add NekoResearch/skills --skill tigerstyle --global --agent opencode
npx skills add NekoResearch/skills --skill supertree --global --agent claude-code
```

Install for one project instead of globally by omitting `--global` inside that repository. The CLI writes to `.claude/skills/<name>` or `.opencode/skills/<name>` depending on the agent.

Manual install:

```sh
git clone https://github.com/NekoResearch/skills.git
mkdir -p ~/.claude/skills ~/.config/opencode/skills
cp -R skills/skills/tigerstyle ~/.claude/skills/tigerstyle
cp -R skills/skills/supertree ~/.claude/skills/supertree
cp -R skills/skills/tigerstyle ~/.config/opencode/skills/tigerstyle
cp -R skills/skills/supertree ~/.config/opencode/skills/supertree
```

The `supertree` skill also needs the `supertree` binary on `PATH`. Check with `supertree version`. Build it from https://github.com/NekoResearch/supertree when missing.
