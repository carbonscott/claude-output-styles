# claude-output-styles

Custom [output styles](https://docs.claude.com/en/docs/claude-code/output-styles) for Claude Code.

An output style replaces Claude Code's default response-formatting instructions with your own,
while `keep-coding-instructions: true` preserves the software-engineering behavior underneath.

## Styles

| File | Style name | What it does |
|------|-----------|--------------|
| `readable.md` | `readable` | Answer-first, read-optimized reporting — plain headers, glossed codenames, audit trail kept separate from the answer. |
| `plain-english.md` | `Plain English` | Plain, simple English (Basic English vocabulary) for non-native speakers, without losing technical precision. |

A style's name comes from the `name:` field in its frontmatter, falling back to the filename.

## Install

Claude Code reads user-level styles from `~/.claude/output-styles/`. Clone this repo anywhere and
symlink it into place:

```bash
git clone https://github.com/carbonscott/claude-output-styles.git ~/codes/claude-output-styles
ln -s ~/codes/claude-output-styles ~/.claude/output-styles
```

## Use

Switch for the current session:

```
/output-style readable
```

Or set the default in `~/.claude/settings.json`:

```json
{ "outputStyle": "readable" }
```
