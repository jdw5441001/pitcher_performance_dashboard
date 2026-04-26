# ⚾ Pitcher Performance Dashboard

A single-notebook pipeline that turns Statcast pitch-level data into a coach-and-player-ready performance dashboard for a single pitcher start. Includes percentile grades against the roster, a Stuff+ proxy, AI-generated summaries via Claude, an agentic training regimen builder grounded on a Vector Search corpus of pitcher-development materials, an interactive 8-tab HTML dashboard, a print-ready PDF export, and an in-notebook chat widget for ad-hoc questions.

The demo subject is Cole Ragans's 2025-05-10 start vs the Boston Red Sox, but the notebook is parameterized — change `PITCHER_NAME` and `GAME_DATE` to point at any pitcher / game in your source table.

## 🧩 Pipeline

```
   Statcast pitches (UC table)            Coach + player outputs
            │                                       ▲
            ▼                                       │
  ┌─────────────────────────────────────────────────────────┐
  │ Pitcher_Performance_Dashboard.ipynb                     │
  │   1. Load + filter to one pitcher / one game            │
  │   2. Roster percentile grades + Stuff+ proxy            │
  │   3. Claude → coach + player AI summaries               │
  │   4. Agentic RAG → personalized training regimen        │
  │   5. 8-tab interactive HTML dashboard                   │
  │   6. PDF export (offline review)                        │
  │   7. (Optional) in-notebook chat widget                 │
  └─────────────────────────────────────────────────────────┘
```

## 🧱 Stack

- **Databricks** notebook compute
- **PySpark** to read the source table; **pandas / numpy** for the analysis pipeline
- **Anthropic Claude** API for the AI summaries, regimen builder, and chat
- **Databricks Vector Search** for the training corpus retrieval (separately built — see "Training corpus prerequisite" below)
- **WeasyPrint** for PDF export
- **ipywidgets** for the in-notebook chat panel

## 📋 Unity Catalog layout

The notebook uses `baseball_analytics.<schema>.<table>` as a placeholder namespace. Swap to your own catalog when adapting.

### Source table

**`baseball_analytics.statcast.pitches`** — one row per pitch, Statcast schema (the full set of columns Baseball Savant exports). Required columns include `player_name`, `game_date`, `pitch_type`, `pitch_name`, `release_speed`, `release_spin_rate`, `pfx_x`, `pfx_z`, `release_pos_x`, `release_pos_z`, `release_extension`, `vx0`, `vy0`, `vz0`, `ax`, `ay`, `az`, `spin_axis`, `plate_x`, `plate_z`, `zone`, `description`, `events`, `type`, `balls`, `strikes`, `home_team`, `away_team`, `stand`, `p_throws`, `age_pit`, `at_bat_number`, `pitch_number`, `inning`.

The shipped Statcast CSV from Baseball Savant maps cleanly onto these column names — load it once, write to Delta, and you're done.

### Training corpus prerequisite

The agentic regimen builder (Cell 4b) queries a Databricks Vector Search index at:

- Index: **`baseball_analytics.training.corpus_index`**
- Endpoint: **`baseball_rag_endpoint`**

Build this index before running the regimen cell. The minimum viable corpus is a folder of Markdown documents covering the drills, mechanical cues, and pitch-design notes your staff already uses. If the index isn't available, the regimen tab degrades gracefully and shows a "Setup Required" panel listing the inferred weaknesses; the rest of the dashboard still renders.

### Volume

```
/Volumes/baseball_analytics/reports/pitcher_reports/
    Ragans_Cole_2025-05-10_vs_BOS.pdf
    ...
```

## 🚀 Quick start

1. **Create the Unity Catalog scaffolding**:
   ```sql
   CREATE CATALOG IF NOT EXISTS baseball_analytics;
   CREATE SCHEMA  IF NOT EXISTS baseball_analytics.statcast;
   CREATE SCHEMA  IF NOT EXISTS baseball_analytics.reports;
   CREATE VOLUME  IF NOT EXISTS baseball_analytics.reports.pitcher_reports;
   ```

2. **Load Statcast pitch data** into `baseball_analytics.statcast.pitches`. The simplest path is to download a Baseball Savant CSV export and write it to Delta:
   ```python
   df = (
       spark.read.option("header", True).option("inferSchema", True)
       .csv("/Volumes/baseball_analytics/raw/savant_export.csv")
   )
   df.write.mode("overwrite").saveAsTable("baseball_analytics.statcast.pitches")
   ```

3. **Set your Claude API key** in Cell 5 — preferably via Databricks Secrets:
   ```python
   CLAUDE_API_KEY = dbutils.secrets.get(scope="baseball_analytics", key="claude_api_key")
   ```
   Leaving it blank is safe; the AI panels print a setup message instead.

4. **(Optional) Build the training corpus index** if you want the regimen tab to populate. See the index/endpoint names above. The index needs `chunk_id`, `content`, and any metadata you'd like to filter on (drill type, mechanical focus, level).

5. **Run the notebook** top to bottom. The interactive dashboard renders inline; the PDF lands in the Volume.

## 🎛️ Configuration knobs

| where | knob | what it does |
|---|---|---|
| Cell 5 | `PITCHER_NAME`, `GAME_DATE` | The single game being analyzed |
| Cell 5 | `SELECTED_AB` | Which at-bat the At-Bat tab opens to by default |
| Cell 5 | `CLAUDE_API_KEY` | Plain string or `dbutils.secrets.get(...)` |
| Cell 5 | `PDF_OUTPUT_DIR` | Volume path for the PDF |
| Cell 4b widgets | `coach_notes`, `session_type`, `coach_weaknesses`, `weakness_mode` | Coach overrides on top of auto-inferred weaknesses |
| Cell 4b | `CORPUS_INDEX_NAME`, `CORPUS_ENDPOINT` | Where the regimen retrieval runs |
| Cell 11 | `compute_pitcher_game_metrics` | Per-game metric definitions (Stuff/Loc/Overall components) |

## 🧠 What's in the dashboard

1. **Summary** — one-line slash line, IP/K/BB/H/Whiffs/CSW%, four letter grades (Start, Stuff, Locations, Overall) plus the four primary fastball metrics.
2. **Profile** — pitch-mix usage table (vs LHB / vs RHB), per-pitch velocity / IVB / HB / spin / strike% / Stuff+.
3. **At-Bat** — drill into a specific at-bat. Pitch-by-pitch table, AI breakdown of the sequencing, location vs the batter, release point, and movement.
4. **Sequencing** — first-pitch strike rate, two-strike putaway, count-by-count usage.
5. **Batted Ball** — exit velocity / launch angle on contact, by pitch and by batter handedness.
6. **Trends** — the season-to-date arc — IP, CSW%, K/BB rate, fastball velocity by start.
7. **AI Analysis** — Claude's two-summary output: one for the pitching coach (tactical, command, sequencing) and one for the player (encouraging, action-oriented).
8. **Training Regimen** — agentic RAG output. Auto-infers weaknesses from the start, optionally accepts coach overrides, retrieves drills from the corpus, and assembles a personalized regimen grounded in the team's playbook rather than generic advice.

The PDF flattens all eight tabs into a single 11×17 tabloid document with section breaks, suitable for printing or emailing before the next start.

## 🔒 Privacy by design

The in-notebook chat widget (Cell 7) deliberately strips every other pitcher's individual line out of its context before sending. The model sees roster aggregates (median, p25, p75, p90) and the selected pitcher's own values — never another pitcher's name with their numbers. This is a pattern worth keeping when extending to multi-tenant rollups: a person should see their own line and their rank against the aggregate, not their peers' identifiable numbers.

## ⚠️ Honest limits

- **Stuff+ is a proxy.** The published Stuff+ models from Driveline, MLB, and others are trained against actual results and are proprietary. The proxy here is built from percentile ranks of velocity, spin, IVB, and HB against the same roster. Useful for ranking within a team; not directly comparable to the published numbers.
- **Roster grades are roster-relative.** A C+ on this roster could be an A on another. The grading is comparative, not absolute.
- **Citations from the regimen are best-effort.** The agentic loop retrieves chunks from the training corpus and cites them, but the final regimen text is generated. Verify before handing to a player.
- **The system is a multiplier on execution, not a substitute.** A pitcher who can't repeat their delivery doesn't get there because of a dashboard. The dashboard is for the pitcher who already knows how to execute and needs visibility into where to point the work.

## 📁 Repo layout

```
pitcher_performance_dashboard/
├── README.md
└── Pitcher_Performance_Dashboard.ipynb
```

## 📜 License

MIT.
