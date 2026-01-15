# /checkin Command

**Load context and start your learning session.**

The `/checkin` command queries the framework for relevant knowledge before you begin work, complementing `/checkout` to implement **Golden Rule #6: "Record Learnings Before Ending Session"**.

---

## Quick Start

```bash
/checkin
```

Type `/checkin` at the start of every session to load context and golden rules.

---

## What It Does

The `/checkin` command orchestrates a multi-step workflow:

1. **Start Dashboard** - Launch visual monitoring at http://localhost:3001
2. **Query the Building** - Fetch relevant heuristics and learnings
3. **Load Golden Rules** - Display constitutional principles
4. **Show Domain Context** - Display domain-specific heuristics
5. **Display Recent Learnings** - Show what the building learned recently
6. **Load Session Notes** - Display continuity notes from your last `/checkout`
7. **Initialize Checkin State** - Prepare state for the session

---

## The Learning Cycle

`/checkin` starts the learning loop:

```
Session Start
    ↓
/checkin (load context & golden rules)
    ↓
[Do work]
    ↓
/checkout (record learnings & notes)
    ↓
Session End
```

---

## Interactive Flow

### Step 1: Dashboard Launch
The dashboard starts automatically at http://localhost:3001. Use Ctrl+click to open in your browser.

```
[=] Starting dashboard...
[OK] Dashboard ready at http://localhost:3001 (Ctrl+click to open)
```

### Step 2: Query Building
Fetches relevant heuristics and context from the knowledge base:

```
[*] Querying building for relevant knowledge...
[OK] Found 12 relevant heuristics
```

### Step 3: Golden Rules Display
Shows the framework's 30+ constitutional principles:

```
[=] Golden Rules (Constitutional Principles)
==================================================
 1. Query Before Acting
    Always check existing knowledge before starting a task

 2. Document Failures Immediately
    Record failures while context is fresh

 3. Extract Heuristics, Not Just Outcomes
    Don't just note what happened; extract the transferable principle
...
```

### Step 4: Domain Context
Displays heuristics relevant to the current project's domains:

```
[=] Domain Context

Domain: react
   H-102: useEffect with callback deps causes reconnect loops
           Confidence: 1.0
   H-85:  Always use refs for callbacks in useEffect
           Confidence: 0.9

Domain: workflow
   H-15:  Query Before Acting
           Confidence: 0.95
...
```

### Step 5: Recent Learnings
Shows what was learned in recent sessions:

```
[=] Recent Learnings (Last 7 Days)
   2026-01-15 - Backend: Always validate auth before DB queries
   2026-01-14 - Frontend: CSS variables simplify dark mode toggling
   2026-01-13 - Testing: Integration tests catch more edge cases
```

### Step 6: Session Notes
Displays continuity notes from your last `/checkout`:

```
[=] Notes from Last Session
   > Remember: Add rate limiting to login endpoint
   > Research: Redis cluster failover strategies
   > TODO: Move avatar colors to theme variables
```

### Step 7: Checkin Complete
Final confirmation:

```
[OK] Session loaded. Ready to work!
```

---

## Examples

### Example 1: Fresh Session

```bash
$ /checkin
[=] Starting dashboard...
[OK] Dashboard ready at http://localhost:3001

[*] Querying building for relevant knowledge...
[OK] Found 8 relevant heuristics

[=] Golden Rules (Constitutional Principles)
==================================================
[Golden rules 1-30 displayed...]

[=] Domain Context (emergent-learning project)
   meta-learning: 3 heuristics
   security: 2 heuristics
   infrastructure: 5 heuristics
   react: 2 heuristics

[=] Recent Learnings (Last 7 Days)
   2026-01-15 - workflow: Always checkout before ending session
   2026-01-14 - dashboard: D3 visualization improves discoverability

[=] Notes from Last Session
   > None (fresh start)

[OK] Session loaded. Ready to work!
```

### Example 2: Continuing Project with Notes

```bash
$ /checkin
[=] Starting dashboard...
[OK] Dashboard ready at http://localhost:3001

[*] Querying building for relevant knowledge...
[OK] Found 15 relevant heuristics

[=] Domain Context (emergent-learning project)
   workflow: 7 heuristics
   meta-learning: 4 heuristics
   dashboard: 3 heuristics

[=] Recent Learnings (Last 7 Days)
   2026-01-15 - workflow: /checkout completes learning cycle
   2026-01-15 - meta-learning: Auto-learning with [LEARNED:] markers
   2026-01-14 - dashboard: Plan-postmortem linking works well

[=] Notes from Last Session
   > Implement: Plan creation workflow UI
   > Research: Vector database options for semantic search
   > Fix: Dashboard refresh on plan update
   > Blockers: Need to spike database migration strategy

[OK] Session loaded. Ready to work!
```

---

## How It Integrates

### With Golden Rules
- Loads all 30+ constitutional principles
- Filters by project domain if in a project with `.elf/` config
- Rules with highest confidence displayed first

### With Heuristics
- Fetches domain-specific heuristics from database
- Shows confidence scores
- Ordered by recency and confidence

### With Recent Learnings
- Shows what was recorded in recent `/checkout` sessions
- Displays domain, rule/pattern, and date

### With Session Notes
- Loads notes from previous `/checkout` sessions
- Provides continuity across work sessions

### With Dashboard
- Launches visual monitoring interface
- Displays knowledge graph, hotspots, analytics
- Local only - no API tokens needed

---

## How to Use `/checkin`

### When to Use
- **Start of every session** - Load context before beginning work
- **After returning from break** - Reorient yourself
- **Before complex tasks** - Ensure you have relevant patterns
- **When stuck** - Review heuristics for similar problems

### Best Practices
1. **Read the Golden Rules** - They contain hard-won lessons
2. **Check domain context** - Your project's specific patterns
3. **Review recent learnings** - See what worked recently
4. **Respect session notes** - Previous you left guidance
5. **Use the dashboard** - Explore knowledge visually

---

## What Gets Loaded

### Golden Rules
All 30+ constitutional principles including Query Before Acting, Document Failures Immediately, Break It Before Shipping It, Record Learnings Before Ending Session, and more.

### Domain Heuristics
Patterns specific to your project's domains:
- React patterns
- Backend patterns
- Testing patterns
- Security patterns
- Infrastructure patterns

### Recent Learnings
Heuristics and patterns recorded in recent sessions with confidence scores.

### Session Notes
Continuity notes from your last `/checkout`, including TODO items, blockers, research findings, and reminders.

---

## Golden Rule #6: Record Learnings Before Ending Session

This command implements the framework's 6th golden rule's read side:

- `/checkin` loads context (read)
- `/checkout` saves learnings (write)
- Together they close the learning cycle

---

## Related Commands

- `/checkout` - Record learnings before ending your session
- `/search` - Find heuristics and learnings with natural language
- `/swarm` - Multi-agent coordination

See [CLI Reference](CLI-Reference) for all commands.

---

## See Also

- [Checkout](Checkout) - How to record learnings
- [Golden Rules](Golden-Rules) - The 30+ constitutional principles
- [Dashboard](Dashboard) - Visual knowledge exploration
- [CLI Reference](CLI-Reference) - All commands
