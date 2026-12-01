# skills

Dépôt de skills pour Claude Code.

| Skill | Rôle |
|---|---|
| [`hexagonal-architecture`](skills/hexagonal-architecture/SKILL.md) | Crée/structure un projet en architecture hexagonale (ports & adapters) |
| [`given-when-then-tests`](skills/given-when-then-tests/SKILL.md) | Impose le nommage des tests en `given…when…then` |
| [`tdd-feature`](skills/tdd-feature/SKILL.md) | Force l'écriture de toute nouvelle fonctionnalité en TDD (red → green → refactor) |

## Installation

Copier (ou lier) les skills souhaités dans :

- `~/.claude/skills/` pour un usage global, ou
- `<projet>/.claude/skills/` pour un usage par projet.

```sh
ln -s "$(pwd)/skills/hexagonal-architecture" ~/.claude/skills/hexagonal-architecture
ln -s "$(pwd)/skills/given-when-then-tests"  ~/.claude/skills/given-when-then-tests
ln -s "$(pwd)/skills/tdd-feature"            ~/.claude/skills/tdd-feature
```

## Ajouter un skill

Créer `skills/<nom>/SKILL.md` avec un frontmatter `name` et `description`.
