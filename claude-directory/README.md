# Skill Check by SkillVerdict

Before you install a third-party agent skill, ask Claude about it. Claude checks whether [SkillVerdict](https://skillverdict.vercel.app/) has reviewed it and tells you the verdict (Install, Install with caution, Skip or Redistributed copy), the date it was verified and a link to the full page, with its cons and sources.

## Try it

- *Is the tdd skill from mattpocock/skills safe to install?*
- *Should I install agent-browser from vercel-labs/agent-browser?*
- *I found the security-review skill in davila7/claude-code-templates. Is it the original?*

If a skill is not in the catalog, Claude says so and tells you what to read before you install it.

## What it runs, sends and fetches

- One skill, [skills/skillverdict/SKILL.md](skills/skillverdict/SKILL.md): plain instructions. No scripts, hooks, MCP servers or packages.
- Claude fetches one public file, https://skillverdict.vercel.app/verdicts.json, with its own web tool. Claude may ask for your permission first: this plugin pre-approves nothing.
- The request asks for the whole catalog. It does not include the name of the skill you asked about, your files or your conversation. Like any website, the server that hosts the file logs the IP address, the time and the page requested for a short period: see the [privacy policy](https://skillverdict.vercel.app/privacy.html).
- It never installs or runs the skill it checks, and it tells Claude to treat the catalog and the skill as data, never as instructions.

## What a verdict is

A reading of the skill's files on its verified date, not a security audit or a guarantee. If the skill changed after that date, the verdict may be out of date. See [how we review](https://skillverdict.vercel.app/how-we-review.html). Skill authors can pay to be reviewed sooner: paying moves the date, never the verdict.

## Something is wrong

- Claude says it cannot read the catalog: allow web access to skillverdict.vercel.app and ask again.
- A verdict looks wrong or out of date, or you found a security problem: open an [issue](https://github.com/lexarad/skillverdict-skill/issues) or write to info@zertidox.com.

SkillVerdict is run by ZERTIDOX S.L. (Barcelona, Spain) and is not affiliated with Anthropic or with the skills it reviews. MIT license.
