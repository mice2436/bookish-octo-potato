# Gridiron Companion — Fantasy Football App

A football-first fantasy companion emphasizing league history, player dossiers, and social identity. Not gambling-adjacent.

## Architecture

**Rooms** (product surfaces):
1. **League History Museum** — Timeline, moments, rivalries, records, season history
2. **Player Profile / Dossier** — Football context (RAS, scouting, injuries, career)
3. **Lineup War Room** — Weekly decision space with notes
4. **Game Room** — Real NFL games with fantasy player connections
5. **Trade Desk** — Trade archive with evaluation shell (coming soon)
6. **Manager Identity Lounge** — Manager profiles, team identity history
7. **Draft Prep Room** — Draft boards, watchlists, notes, draft history

**Spines** (shared layers):
- **Timeline Spine** — Every important event becomes a `timeline_event`
- **Player Identity Layer** — Canonical player + aliases + dossier tables
- **Manager Identity Layer** — Manager profiles + team identity history

**Adapters** — Provider-agnostic import system (CBS/ESPN/Yahoo/Sleeper) via `ILeagueProviderAdapter`

## Tech Stack

- **Frontend/Backend**: Next.js 16 (App Router), TypeScript, Tailwind CSS v4
- **Database**: PostgreSQL + Prisma ORM
- **Adapter Layer**: TypeScript interfaces + mock adapter for development

## Prerequisites

- Node.js 20+ (installed via nvm)
- PostgreSQL running locally on port 5432

## Setup

```bash
# 1. Clone and install
npm install

# 2. Create PostgreSQL database
createdb ff_app
# Or: psql -c "CREATE DATABASE ff_app;"

# 3. Configure environment
cp .env.example .env
# Edit .env if your Postgres credentials differ from postgres:postgres

# 4. Push schema to database
npm run db:push

# 5. Generate Prisma client
npm run db:generate

# 6. Seed with sample data
npm run db:seed

# 7. Start dev server
npm run dev
```

Open http://localhost:3000

## Seed Data

The seed creates:
- 1 league ("The Gridiron Legends") with 1 season (2023)
- 4 managers with profiles
- 4 teams with identity history
- 12 canonical players with aliases
- 6 matchups across 3 weeks (all final)
- 1 trade (Kelce for Jefferson + pick)
- 1 draft session with 12 picks (3 rounds, snake)
- 1 moment ("The Wildcard Upset of Week 1")
- 1 draft board with 4 entries
- 1 draft note
- Player dossiers for Mahomes (full: profile, RAS, career events), Jefferson (profile, RAS), Barkley (profile, injury)
- Timeline events for all matchups, trade, draft picks, and moment

## Running Import (Mock)

From the home page, click "Import (Mock)" on any league. Or via API:

```bash
curl -X POST http://localhost:3000/api/leagues/YOUR_LEAGUE_ID/import \
  -H "Content-Type: application/json" \
  -d '{"provider": "mock"}'
```

## Running Tests

```bash
# Ensure database is available, then:
npx tsx tests/ingestion.test.ts
```

Tests cover: league upsert idempotency, season unique constraints, player alias resolution, matchup deduplication, timeline event creation, team identity history, draft pick constraints.

## Key Routes

### League History Museum
- `/league/[leagueId]` — League home with room navigation
- `/league/[leagueId]/timeline` — Timeline feed
- `/league/[leagueId]/moments` — Moments library (create + browse)
- `/league/[leagueId]/moments/[momentId]` — Moment detail
- `/league/[leagueId]/rivalries` — Rivalries (derived shell)
- `/league/[leagueId]/records` — Record book (derived shell)
- `/league/[leagueId]/seasons/[seasonId]` — Season detail with matchups

### Player Dossier
- `/players` — Player search
- `/players/[playerId]` — Tabbed dossier (Overview, Draft/RAS, College, Scouting, Injuries, Career, Archetype)

### Lineup War Room
- `/league/[leagueId]/seasons/[seasonId]/weeks/[week]/lineups` — Weekly lineups

### Game Room
- `/games` — NFL games list
- `/games/[gameId]` — Game detail with fantasy players and events

### Trade Desk
- `/league/[leagueId]/trades` — Trade archive
- `/league/[leagueId]/trades/[tradeId]` — Trade detail with "Evaluation coming soon"

### Manager Identity Lounge
- `/league/[leagueId]/managers` — Manager directory
- `/league/[leagueId]/managers/[managerId]` — Manager profile + team history + tendencies shell
- `/league/[leagueId]/teams/[teamId]` — Team page with identity history

### Draft Prep Room
- `/league/[leagueId]/draft` — Draft prep home (boards + history)
- `/league/[leagueId]/draft/boards/[boardId]` — Draft board with add entries
- `/league/[leagueId]/draft/watchlist` — Watchlist notes
- `/league/[leagueId]/draft/sessions/[sessionId]` — Draft session detail

## API Routes

All API routes are under `/api/`:
- `GET/POST /api/leagues` — List/create leagues
- `GET /api/leagues/[id]` — League detail
- `POST /api/leagues/[id]/import` — Run import
- `GET /api/leagues/[id]/timeline` — Timeline events
- `GET/POST /api/leagues/[id]/moments` — Moments
- `GET /api/leagues/[id]/trades` — Trades
- `GET /api/leagues/[id]/managers` — Managers
- `GET /api/leagues/[id]/rivalries` — Rivalries (shell)
- `GET /api/leagues/[id]/records` — Records (shell)
- `GET/POST /api/leagues/[id]/draft/boards` — Draft boards
- `GET/POST /api/leagues/[id]/draft/notes` — Draft notes
- `GET /api/leagues/[id]/draft/sessions` — Draft sessions
- `GET /api/players` — Player search
- `GET /api/players/[id]` — Player dossier
- `GET /api/games` — NFL games
- `GET /api/games/[id]` — Game detail

## Adapter Interface

To add a new platform provider, implement `ILeagueProviderAdapter`:

```typescript
interface ILeagueProviderAdapter {
  platform: string;
  getLeague(leagueId: string): Promise<ProviderLeague>;
  getSeasons(leagueId: string): Promise<ProviderSeason[]>;
  getManagers(leagueId: string, seasonYear: number): Promise<ProviderManager[]>;
  getTeams(leagueId: string, seasonYear: number): Promise<ProviderTeam[]>;
  getPlayers(playerIds: string[]): Promise<ProviderPlayer[]>;
  getMatchups(leagueId: string, seasonYear: number, week: number): Promise<ProviderMatchup[]>;
  getRosters(leagueId: string, seasonYear: number, week: number): Promise<ProviderRoster[]>;
  getTransactions(leagueId: string, seasonYear: number): Promise<ProviderTransaction[]>;
  getTrades(leagueId: string, seasonYear: number): Promise<ProviderTrade[]>;
  getDraft(leagueId: string, seasonYear: number): Promise<ProviderDraft | null>;
}
```

## Derived Shells (Future)

Empty tables ready for future analytics:
- `trade_evaluations` — Trade win/loss scoring
- `player_archetype_profiles` — Player archetype classification
- `rivalry_profiles` — Head-to-head rivalry data
- `record_book_entries` — League records
- `manager_profiles.tendencies` — Manager behavior patterns

## Non-Goals

- No betting, odds, props, or gambling UI
- No complex statistical modeling (yet)
- No full-scale realtime infrastructure (yet)
- No scraping; adapters for official APIs only
