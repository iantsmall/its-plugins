# its-plugins

Personal Claude Code plugins, distributed as a [plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces.md) so they're usable across any project or organization, not just one company's tooling.

## Install

In any Claude Code session:

```
/plugin marketplace add iantsmall/its-plugins
/plugin install playbook@its-plugins
```

The marketplace add is a one-time step per machine. After that, install any plugin from the catalog by name.

To pick up new plugins or updated versions later:

```
/plugin marketplace update
```

## Available plugins

| Name | What it does |
| ---- | ------------ |
| `playbook` | Shared Claude working-practice guidance, mostly based on the Marquet leadership-language framework (*Turn the Ship Around*, *Leadership Is Language*) — one skill per play: `control-the-clock`, `collaborate-not-coerce`, `commit-not-comply`, `complete-not-continue`, `improve-not-prove`, `connect-not-conform`, `intent-language`, plus `use-the-playbook` as a self-triggering index. Type `/playbook:install-playbook` once per machine to also write the plays into `~/.claude/CLAUDE.md`, which loads in every session, since play skills rarely self-invoke. Also carries `speak-plainly`, a separate personal practice (not from Marquet) for plain, accessible output. Each play self-invokes on its own trigger conditions, so it works ambiently across whatever else Claude is doing — no explicit setup per project. |
| `speak-plainly` | A separate personal practice about output register, not from Marquet's leadership-language framework: drop jargon and slow down when tired, overloaded, or asked directly — plain words, active voice, one idea per sentence, load-bearing paths and commands kept exact. Standalone version of the skill also bundled inside `playbook`, for anyone who wants just this practice on its own. |
| `car-hunt` | Used-car buying as small, single-purpose skills that hand off to each other, in flow order: `setup-car-hunt` (a buyer profile: where the car gets registered, parts habits, brands to avoid, rust and theft rules), `grill-car-needs` (one question at a time until the search is clear), `find-cars` (listings, low-salt states first, CarGurus connector when available), `vet-listing` (buy-track, maybe or skip, with title, seller, rust, flood, theft and engine checks), `read-carfax` (where it lived, title brands, odometer), `plan-inspection` (a local or mobile pre-purchase inspection with a model-specific checklist), `price-it-out` (the out-the-door total and a walk-away number), `negotiate-car` (offers anchored on documented defects), and `bring-it-home` (shipping or driving it home, plus registration, with New York specifics), plus `ask-car-skills` as a self-triggering index. Skills share a `car-hunt/` working folder, so nothing gets asked twice. |
| `full-hearts-board` | Board meetings for a small nonprofit as small, single-purpose skills that hand off to each other, in flow order: `setup-board` (people, offices, bylaw rules, rhythm, and the line between what the board decides and what operators decide), `plan-board-year` (meeting dates, the January election, the Form 990 review, conflict-of-interest review), `prep-board-meeting` (a decisions-first 45-minute agenda and a one-page packet from the task tracker), `run-board-meeting` (a chair's script with motion wording, quorum check and read-back of actions), `write-minutes` (decisions, votes and actions with an owner and date, safe to publish), and `follow-up-board` (actions into the tracker, recap email, mid-cycle check, email approvals), plus `ask-board-skills` as a self-triggering index. Skills share a `board/` working folder, so nothing gets asked twice. |

## Repository layout

```
its-plugins/
├── .claude-plugin/
│   └── marketplace.json          # Catalog of all plugins in this repo
├── plugins/
│   └── playbook/
│       ├── .claude-plugin/
│       │   └── plugin.json       # Per-plugin manifest
│       └── skills/
│           └── control-the-clock/
│               └── SKILL.md      # One skill per play
└── README.md
```

## Adding a new plugin

1. Create `plugins/<plugin-name>/` with its own `.claude-plugin/plugin.json` manifest.
2. Put the actual content (`skills/`, `commands/`, `agents/`, `hooks/`, etc.) underneath.
3. Add an entry to the `plugins` array in `.claude-plugin/marketplace.json`.
4. Bump `version` in the plugin's manifest if it's an update to an existing plugin.
5. Add a row to the "Available plugins" table above.
6. Push to `main`. Anyone with this marketplace added picks it up with `/plugin marketplace update`.

Plugin names should be lowercase-kebab-case and descriptive. The marketplace, plugin, and skill names can all be the same when a plugin contains a single skill.

## Keeping plugin descriptions in sync (house rule)

Every plugin's `plugin.json` description must match its `marketplace.json` entry, word for word — pick whichever is more complete, copy it into the other, don't author two independent restatements. A longer SKILL.md frontmatter description can carry more (trigger phrases, scope boundaries) without needing to match verbatim, but it shouldn't contradict the short one either.

## Versioning

Follow semver-ish:
- `0.x.y` while a plugin is new and the behavior may change
- `1.0.0` once it's stable and relied on
- Bump minor for new features, patch for fixes

There's no enforcement — the version field is informational. Updates flow through `/plugin marketplace update` regardless.

## Provenance

`playbook` started life as `vinemeds-playbook`, built and used inside [VineMeds](https://github.com/VineMeds)'s internal `claude-plugins` marketplace, and was renamed from the interim `marquet-playbook` once `speak-plainly` joined it — it's a personal working-practice playbook *based on* Marquet, not a packaging of his framework alone. Nothing in it is company-specific, so it belongs somewhere usable across any project.

`speak-plainly` started life as a standalone personal skill (`eli5`), folded into `playbook` because it's the same kind of guidance (how to communicate) even though it isn't sourced from Marquet's framework. It's now also packaged as its own `speak-plainly` plugin, unchanged in substance, so it can be installed on its own without the rest of the playbook coming along.

`car-hunt` grew out of a 2026 search for an older, maintainable daily driver bought from a low-salt state. Its shape (small single-purpose skills with verb-first names, a setup skill whose output the others read, and an index skill) follows Matt Pocock's [skills](https://github.com/mattpocock/skills). The listing-triage ideas (verdict tiers, curbstoner and scam checks) were inspired by [pjdoland/used-car-finder](https://github.com/pjdoland/used-car-finder) (MIT), though none of its text is copied. `setup-car-hunt` carries Ian's own defaults (Rochester, NY registration, RockAuto, no GM brands); anyone else just answers the setup questions instead.
