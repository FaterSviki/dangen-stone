# Dungeon & Stone — Code & Optimization Review Instructions

You are reviewing code for **Dungeon & Stone (v2.1.0)**, a browser-based 2.5D Action RPG built with **TypeScript (strict mode)**, `.ts` engine/simulation modules, `.tsx` UI components, **Node.js / npm**, **Vitest**, and local LAN/Radmin VPN co-op hosting on **TCP port 3000**.

## Verification Commands
- `npm run typecheck` — Strict TypeScript check
- `npm test` — Vitest suite
- `npm run build` — Production client build to `dist/`

## Review Priorities

### 1. Multiplayer & Radmin VPN Stability (1–5 Players, Port 3000)
- Never assume localhost latency: Radmin VPN connections can have 30–150ms+ jitter and packet loss.
- Flag hardcoded `localhost` or `127.0.0.1` URLs in client-facing networking code (hosts use Radmin VPN IPs such as `26.x.x.x:3000`).
- Check state synchronization (`CityNpcState` ↔ combat, player inputs, entity deltas) for race conditions, unbounded message queues, missing disconnect cleanup, or leaked timers/sockets.

### 2. 240×240 Chunked 2.5D Grid Performance & Memory
- Flag per-frame heap allocations (arrays, objects, closures, canvas/sprite lookups) inside render or tick hot paths (`DungeonViewport.tsx`, `game-engine.ts`, `floor-dispatcher.ts`).
- Verify chunking, 2.5D Y-depth sorting, and sleep-culling (`stepRoamingCityAllyAi` across 160 NPCs and Labyrinth floors `1F–5F`) actually skip inactive/off-screen entities and bound memory growth.
- Check node-based BFS pathfinding across Rafdonia's 14 districts and 9 portals for visited-set reuse and bounded search work per tick.

### 3. Combat, Combo, Parry & I-Frame Edge Cases
- Verify combo windows, parry timing, i-frame dashes, and active skill cooldowns are tick/delta-time safe and cannot get stuck in locked states.
- Check `32×32` / `48×48` boss hitboxes, multi-hit frames, and bidirectional `CityNpcState` / `ESSENCE_REGISTRY` (`installedEssenceIds`, `NpcTraitId`) stat updates against NaN, negative HP, or desync.

### 4. TypeScript Strictness & Code Quality
- Reject `any` escapes, unsafe non-null assertions on nullable entity lookups, and unhandled promise rejections.
- Keep simulation logic in pure, testable `.ts` modules separated from `.tsx` UI components (`DungeonHudOverlay.tsx`, `Npc*Modal.tsx`), and require Vitest coverage for new engine behavior.
