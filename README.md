# Terminal Velocity Amplifier (TVA)

> Your second brain that never forgets.

**TVA** is a simple [pi](https://github.com/earendil-works/pi-coding-agent) extension that keeps context across sessions. It automatically loads your memory, tracks projects, and reminds you what you were working on.

## Install

```bash
pi extension install @rishi-ie/tva
```

That's it. TVA will auto-start on every session.

## Setup Your Memory

TVA looks for your memory at `~/Documents/TVA/`. Create it:

```bash
./scripts/setup-tva.sh
# or manually:
mkdir -p ~/Documents/TVA/{projects,skills,extensions,sessions,notes}
```

### Required Files

| File | Purpose |
|------|---------|
| `last-session.md` | What you worked on last |
| `soul.md` | Your operating principles |
| `identity.md` | Who you are to the AI |
| `memory.md` | System documentation |
| `pending.md` | Current tasks |
| `blockers.md` | What's blocking you |

## Commands

Once installed, you have these tools:

- `tva_status` - Check TVA state
- `tva_query [topic]` - Query memory
- `tva_refresh` - Reload memory
- `/tva` - Quick status
- `/tva-last` - Last session summary

## How It Works

TVA automatically injects context at the start of every session:

```
═══════════════════════════════════════════
TVA MEMORY ACTIVE — 2024-01-15
═══════════════════════════════════════════

LAST SESSION:
Worked on the auth module. JWT tokens working...

PENDING:
- Add refresh token logic
- Write integration tests

BLOCKERS:
None

ACTIVE PROJECTS:
• digital-employees
• reasoning-engine

═══════════════════════════════════════════
Full context in ~/Documents/TVA/
═══════════════════════════════════════════
```

## Uninstall

```bash
pi extension uninstall @rishi-ie/tva
```

## License

MIT