# HYTOPIA SDK AI Skills

AI coding skills for the HYTOPIA SDK to help developers build multiplayer voxel games faster.

## Skills Included

| Skill | Description |
|-------|-------------|
| `hytopia-entities` | Entity creation, components, lifecycle, and animations |
| `hytopia-world` | Block placement, world generation, chunk loading |
| `hytopia-events` | Event handling, chat commands, player input |
| `hytopia-physics` | Physics, collision detection, raycasting |
| `hytopia-multiplayer` | Player management, server authority, networking |
| `hytopia-assets` | Models, textures, audio, UI (HytopiaUI) |

## Installation

### Using the Skills CLI

```bash
# Install all skills at once
npx skills add Abstrucked/hytopia-skills --skill='*'

# Or install globally
npx skills add Abstrucked/hytopia-skills --skill='*' -g

# Install individual skills
npx skills add Abstrucked/hytopia-skills --skill='hytopia-entities'
npx skills add Abstrucked/hytopia-skills --skill='hytopia-world'
```

### Manual Installation

Copy skill directories to your opencode skills folder:

```bash
# For opencode
cp -r skills/hytopia-entities ~/.zencoder/skills/
cp -r skills/hytopia-world ~/.zencoder/skills/
# ... etc

# For Cursor (if supported)
cp -r skills/hytopia-entities ~/.cursor/skills/
```

## Usage

Once installed, the AI assistant will automatically use these skills when you ask HYTOPIA-related questions:

- "How do I create an enemy entity?" → Uses `hytopia-entities`
- "How do I handle player chat commands?" → Uses `hytopia-events`
- "How do I add physics to my game?" → Uses `hytopia-physics`
- "How do I load a 3D model?" → Uses `hytopia-assets`

## Skill Format

Each skill follows the standard AI skill format:

```markdown
---
name: skill-name
description: When to use this skill...
---

# Skill Title

## When to Use This Skill

...

## Core Concepts

...
```

## Contributing

To add new skills or improve existing ones:

1. Create a new directory with a `SKILL.md` file
2. Add frontmatter with `name` and `description`
3. Include "When to Use" section
4. Add practical code examples
5. Test with AI assistant

## Resources

- [HYTOPIA Developer Docs](https://dev.hytopia.com/)
- [HYTOPIA SDK GitHub](https://github.com/hytopiagg/sdk)
- [HYTOPIA SDK Examples](https://github.com/hytopiagg/sdk-examples)
- [HYTOPIA Discord](https://discord.gg/hytopia-developers)

## License

MIT - Feel free to use and modify for your projects.
