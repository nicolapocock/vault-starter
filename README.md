# Vault starter

A free brand memory folder for any AI. Fill in four notes about your brand once, then Claude Code, Codex, Cursor or any AI that can open a folder writes in your voice.

From [getgitgirl](https://www.instagram.com/getgitgirl/).

## How to use it

1. Click the green **Code** button, then **Download ZIP**. You don't need a GitHub account.
2. Unzip it and open the folder in [Obsidian](https://obsidian.md) (free). Choose "Open folder as vault".
3. Fill in the four notes in `brand/`. Each one has prompts in [brackets]. Replace them with your own words, then delete the brackets.
4. Open the same folder in Claude Code, Codex or Cursor and ask for a caption. It reads `AGENTS.md` first, which tells it to read your brand notes before it writes anything.

## What's inside

- `AGENTS.md`: the "read this first" file. Claude Code, Codex and Cursor all read it.
- `CLAUDE.md`: points Claude Code at `AGENTS.md`, so you only keep one rules file.
- `brand/`: your voice, who you're for, your look and your facts.
- `drafts/`: where your AI saves new drafts.
- `skills/write-caption/`: a skill that writes captions from your brand notes. It's linked into `.claude/skills` and `.agents/skills`, so Claude Code and Codex both find it.

## Keep it backed up

Put the folder in a private GitHub repo so it's backed up and you can open it on any computer. Never make your filled-in copy public.

## On Windows

Unzipping on Windows can break the two skill links. If Claude Code or Codex can't find the caption skill, copy the `skills` folder into `.claude/` and `.agents/` by hand.

## License

MIT, so you can use and change it freely.
