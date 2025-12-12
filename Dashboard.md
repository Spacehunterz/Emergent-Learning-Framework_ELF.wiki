# Dashboard Guide

## Starting the Dashboard

**Auto-Start:** Dashboard starts automatically via startup hook when you say "check in".

**Manual Start:**
```bash
cd ~/.claude/emergent-learning/dashboard-app
./run-dashboard.ps1  # Windows
./run-dashboard.sh   # Mac/Linux
```

Open http://localhost:3001

## Dashboard Tabs

| Tab | What It Shows |
|-----|---------------|
| **Overview** | Hotspot treemap (D3.js), anomalies, golden rules |
| **Heuristics** | All patterns with confidence, promote/demote |
| **Graph** | Interactive knowledge graph visualization |
| **Runs** | Agent execution history, retry failed runs |
| **Timeline** | Event-by-event history with playback |
| **Analytics** | Learning velocity, trends, and ROI metrics |
| **Query** | Natural language search |

## Stats Bar

The top bar shows real-time metrics:

- **Total Runs** - Click to see history
- **Success Rate** - Percentage of successful runs
- **Successful/Failed** - Run outcome breakdown
- **Heuristics** - Total patterns learned
- **Golden Rules** - Constitutional principles
- **Hotspots** - High-activity code locations
- **Queries** - Building queries made

---

## Graph View

The Knowledge Graph provides an interactive force-directed visualization of how heuristics relate to each other.

### What It Shows

- **Nodes:** Each node represents a heuristic or golden rule
  - **Pink/Large nodes:** Golden Rules (constitutional principles)
  - **Blue nodes:** Regular heuristics
  - **Node size:** Reflects confidence level
- **Edges:** Connections between related concepts
  - **Same Domain:** Heuristics in the same domain are connected
  - **Related Concepts:** Semantic relationships between patterns

### Key Metrics (Graph Header)

| Metric | Description |
|--------|-------------|
| Nodes | Total heuristics in the graph |
| Edges | Number of relationships |
| Golden | Count of promoted golden rules |
| Domains | Unique knowledge domains |

### Interactions

- **Drag nodes** to reposition and explore clusters
- **Scroll** to zoom in/out
- **Hover** over a node to see its full description
- **Click** a node to pin its info panel
- **Filter:** Use "Golden Only" to show just golden rules
- **Domain dropdown:** Filter by specific knowledge domain

### Legend

| Symbol | Meaning |
|--------|---------|
| Pink circle | Golden Rule |
| Blue circle | Regular Heuristic |
| Thin gray line | Same domain connection |
| Light line | Related concepts |

---

## Analytics View

Analytics tracks your AI's learning velocity over time with visual charts and key metrics.

### Learning Velocity Section

Time-based metrics showing how fast knowledge is accumulating:

| Metric | Description |
|--------|-------------|
| **New Heuristics** | Patterns learned in selected period (vs previous period %) |
| **Total Learnings** | Combined successes + failures recorded |
| **Golden Rules** | Rules promoted to constitutional status in period |
| **Learning Streak** | Consecutive days with new learnings |

**Time Range Selector:** 7d, 14d, 30d, 60d, 90d

### Learning ROI Banner

Shows a summary like: "Your AI learned **90 new patterns** this month. On a **10-day learning streak**!"

### Charts

#### Heuristics Over Time
- **Type:** Line chart
- **Shows:** Daily count of new heuristics created
- **Use:** Identify learning spikes and patterns

#### Learnings: Success vs Failure
- **Type:** Stacked bar chart
- **Shows:** Success (green) vs Failure (red) learnings per day
- **Use:** Track whether you're learning more from successes or failures

#### Average Confidence Improvement
- **Type:** Line chart (0.0 to 1.0 scale)
- **Shows:** Mean confidence of heuristics updated each day
- **Use:** See if pattern quality is improving over time

---

## Tech Stack

- **Frontend:** React 18 + TypeScript + Vite + Tailwind CSS
- **Backend:** FastAPI (Python) with WebSocket real-time updates
- **Visualization:** D3.js for force graphs and treemaps, Recharts for analytics
- **Database:** Reads from `~/.claude/emergent-learning/memory/index.db`
- **Themes:** 10 cosmic themes (black-hole, nebula, aurora, etc.)

The dashboard operates **without consuming API tokens** - it reads directly from your local SQLite database.

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Dashboard won't start | Check ports 8888 (backend) and 3001 (frontend) aren't in use |
| No data showing | Ensure you've run sessions that created heuristics/learnings |
| Graph empty | Check that heuristics exist in the Heuristics tab first |
| WebSocket disconnects | Refresh the page; backend may have restarted |
