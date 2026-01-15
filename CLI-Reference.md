# CLI Reference

## Slash Commands

### /checkin
Load context and start your learning session:

```bash
/checkin
```

Displays:
- Dashboard at http://localhost:3001
- Golden rules (constitutional principles)
- Domain-specific heuristics
- Recent learnings
- Session continuity notes from previous `/checkout`

**When to use:** Start of every session

### /checkout
Record session learnings and complete the learning cycle:

```bash
/checkout
```

Prompts for:
- Postmortems on active plans
- Reusable patterns discovered
- Failures and root causes
- Quick notes for next session

Stores learnings in database + markdown for future discovery.

**When to use:** Before ending your session

See [Checkout](Checkout) for detailed documentation.

### /search
Search your session history with natural language:

```bash
/search what was my last prompt?
/search what was I working on yesterday?
/search find prompts about git
/search when did I last check in?
```

Type `/search` followed by any question in plain English. Claude will search your session logs and answer based on your conversation history.

**Token Usage:** ~500 tokens for quick lookups, scales with how much history you request.

### /swarm
Coordinate multi-agent workflows (Pro/Max plans only):

```bash
/swarm investigate the authentication system
/swarm optimize database queries
```

Automatically selects specialized agents and coordinates their work.

---

## Query Commands

```bash
# Build full context (what agents see)
python -m query --context

# Query by domain
python -m query --domain testing

# Query by tags
python -m query --tags api,error

# Get recent learnings
python -m query --recent 10

# View statistics
python -m query --stats

# Validate database
python -m query --validate

# Health check (meta-observer)
python -m query --health-check

# Output formats
python -m query --stats --format json
python -m query --recent 20 --format csv
```

## Programmatic Usage (v0.2.0+)

QuerySystem uses async/await for non-blocking operations:

```python
import asyncio
from query import QuerySystem

async def main():
    qs = await QuerySystem.create()
    try:
        # Single query
        context = await qs.build_context("My task", domain="debugging")

        # Concurrent queries (2.9x faster for mixed workloads)
        context, stats, recent = await asyncio.gather(
            qs.build_context("task"),
            qs.get_statistics(),
            qs.query_recent(limit=5)
        )
    finally:
        await qs.cleanup()

asyncio.run(main())
```

### Available Methods

| Method | Description |
|--------|-------------|
| `await qs.build_context(task, domain, tags)` | Build full agent context |
| `await qs.get_golden_rules()` | Get constitutional rules |
| `await qs.query_by_domain(domain, limit)` | Query by domain |
| `await qs.query_by_tags(tags, limit)` | Query by tags |
| `await qs.query_recent(limit)` | Get recent learnings |
| `await qs.get_statistics()` | Get knowledge base stats |
| `await qs.get_decisions(domain)` | Get architecture decisions |
| `await qs.get_assumptions(domain)` | Get assumptions |
| `await qs.get_invariants(domain)` | Get invariants |
| `await qs.validate_database()` | Validate DB integrity |

---

## Recording Scripts

```bash
# Record a failure
~/.claude/emergent-learning/scripts/record-failure.sh

# Record a heuristic
~/.claude/emergent-learning/scripts/record-heuristic.sh

# Start an experiment
~/.claude/emergent-learning/scripts/start-experiment.sh
```

## Conductor Commands

```bash
# List workflow runs
python ~/.claude/emergent-learning/conductor/query_conductor.py --workflows

# Show specific run
python ~/.claude/emergent-learning/conductor/query_conductor.py --workflow 123

# Show failures
python ~/.claude/emergent-learning/conductor/query_conductor.py --failures

# Show hotspots
python ~/.claude/emergent-learning/conductor/query_conductor.py --hotspots

# Show trails by scent
python ~/.claude/emergent-learning/conductor/query_conductor.py --trails --scent blocker

# Statistics
python ~/.claude/emergent-learning/conductor/query_conductor.py --stats
```
