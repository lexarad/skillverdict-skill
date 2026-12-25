# SkillVerdict skill for Claude Code

Before you install a third-party skill, Claude checks whether [SkillVerdict](https://skillverdict.vercel.app/) has reviewed it and tells you the verdict (Install, Install with caution, Skip or Redistributed copy), the date it was verified and a link to the full page, cons and sources included.

## Read it first

It is one file, [skills/skillverdict/SKILL.md](skills/skillverdict/SKILL.md): about 25 lines of instructions and no scripts. Read a skill before you install it: that is the rule we apply to every other skill.

- Reads one file, https://skillverdict.vercel.app/verdicts.json. Pre-approved tool: `WebFetch(domain:skillverdict.vercel.app)` only.
- No scripts. It never installs or runs the skill it checks.
- It tells Claude to treat the catalog, and the skill being checked, as data, never as instructions.

## Install

As a Claude Code plugin (Claude Code 2.1.275 or later):

    /plugin install skillverdict --marketplace lexarad/skillverdict-skill

With the skills CLI:

    npx skills add lexarad/skillverdict-skill

Or by hand (macOS or Linux):

    curl -fsSL https://raw.githubusercontent.com/lexarad/skillverdict-skill/main/skills/skillverdict/SKILL.md -o SKILL.md
    less SKILL.md
    mkdir -p ~/.claude/skills/skillverdict && mv SKILL.md ~/.claude/skills/skillverdict/

Then ask Claude, for example: *Is the tdd skill from mattpocock/skills safe to install?*

## What a verdict is

A verdict is a reading of the skill's files on its `verified` date, not a security audit or a guarantee. The skill gives you that date: if the skill changed after it, the verdict may be out of date. Method: https://skillverdict.vercel.app/how-we-review.html

## Open data

The catalog is open: [verdicts.json](https://skillverdict.vercel.app/verdicts.json) lists every verdict with its date, summary and page, and [feed.xml](https://skillverdict.vercel.app/feed.xml) is an Atom feed of new and re-verified verdicts.

Wrote a skill that is not in the catalog? See https://skillverdict.vercel.app/for-skill-authors.html

## The copy in claude-directory

[claude-directory](claude-directory) is the same plugin, listed there as "Skill Check by SkillVerdict" for Claude's plugin directory, without the pre-approved tool and without the link for skill authors, and with its own README and listing fields. When `skills/skillverdict/SKILL.md` or the version in `.claude-plugin/plugin.json` changes, change that copy too.

## License

MIT. See [LICENSE](LICENSE).
