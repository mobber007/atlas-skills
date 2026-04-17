# Atlas Skills

Open-source skills catalog for the Atlas AI Assistant.

## Overview

This repository contains the first-party skill library for Atlas. Skills are markdown-based instruction files (`SKILL.md`) that extend Atlas's capabilities — from browser automation to voice synthesis.

## Structure

```
├── catalog.json          # Manifest of all available skills
├── <skill-id>/
│   ├── SKILL.md          # Skill instructions (OpenClaw-compatible)
│   ├── package.json      # Optional: Node.js dependencies
│   └── ...               # Optional: additional skill files
```

## Skill Format

Each skill follows the OpenClaw `SKILL.md` format. Skills are simple markdown files with frontmatter metadata and instructions for the AI assistant.

## Installation

Skills are automatically available in the Atlas Skills Library. To install manually:

```bash
# From the Atlas CLI
atlas skills install <skill-id>
```

## Contributing

1. Create a new directory with your skill ID (lowercase, hyphenated)
2. Add a `SKILL.md` following the format above
3. Add your skill to `catalog.json`
4. Submit a pull request

## License

MIT
