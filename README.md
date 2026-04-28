# claude-skill-book-club

A Claude Code skill that acts kinda like a book club.

Give it a book text. As you read, you tell it your takes. It logs predictions, answers lore questions, keeps track of what chapter you're on, and avoids mentioning anything past where you are. I also have it look for links between books or recall scenes from earlier in a series so I don't need to dig through the text myself.

The screenshot below is from the middle of *The Expanse* book 6, where there's a confusing space battle scene. Among other takes, I asked Claude to draw the battle so I could understand it:

![Claude drawing a space battle from The Expanse, ch 6](docs/space-battle.png)

## How it works

- **Spoiler boundary** — hard rule that the agent never references content past your current chapter. No "you'll see", no confirming or denying predictions, no body language hints. Engages with predictions only on the basis of what you've actually read.
- **Library-first** — never answers plot specifics from training data. Always reads the actual chapter text from a configured library before discussing scenes or quotes. Catches the LLM-confidence-without-verification failure mode that bites every reading-companion bot (fabricated quotes, dead-character contamination, etc.).
- **Take logging** — appends your reactions, analyses, and predictions to a per-book journal under the right chapter. Predictions get **PREDICTION** prefix; resolutions get **CONFIRMED ch14** or **WRONG — actually...** when they pay off (or don't).
- **Cross-book** — for series, completed books are within the spoiler boundary. Useful for "remember when X said Y in book 2" without flipping back through pages.

## Setup

Two paths to configure (in your project's `CLAUDE.md` or in conversation):

- **Library path** — directory of plaintext book files. One subdirectory per book; chapter files inside named `NN.chapter-slug.txt` (or `NN.chapter-slug-pov.txt` for multi-POV books). Books must be plaintext, not EPUB.
- **Journal path** — directory where the skill keeps per-book reading journals (one markdown file per book).

## Install

Clone into your `~/.claude/skills/`:

```bash
cd ~/.claude/skills
git clone https://github.com/epechuzal/claude-skill-book-club.git book-club
```

Restart Claude Code (or reload skills).

## Use

```
/book-club
```

Or just open a conversation about a book you're reading — the skill auto-triggers.

## License

MIT — see [LICENSE](LICENSE).
