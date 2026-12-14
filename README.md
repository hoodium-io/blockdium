# blockdium

The block explorer for **Hoodium** (`rune_6592-1`), built from scratch.

Blockdium is **explicitly Hoodium-only**. It is not a general EVM explorer and not
an Etherscan/Blockscout alternative — it exists to show things those cannot.

## Why a dedicated explorer

Hoodium pays block rewards through **PoNA (Proof of Network Activity)**: a block's
reward depends on how many *regular* transactions it contains, on a five-band
ladder inside a three-tier emission schedule.

```
tx >= 10 → max   5..9 → mid   2..4 → low   1 → single   0 → zero
```

`zero` is a real, paid band (the floor) — not "no reward". General explorers show a
flat block reward and therefore cannot explain why one block paid 50 RUNE and the
next paid 0.5. Blockdium answers that per block.

It also settles a persistent confusion: an **idle** Hoodium chain still reports
`num_txs = 1`, because vote extensions inject an app-level pseudo-transaction into
every block. PoNA excludes that entry, so `tx_count = 0` (the `zero` band) is the
correct reading. Blockdium shows both counts side by side, labelled.

## Planned surface

- Blocks, transactions, addresses, validators
- **PoNA panel per block** — band, `tx_count` vs raw block entries, emission tier,
  RUNE reward paid, the tier's full rate ladder, and blocks/time until the next tier
- Deployed contracts indexed and visible (creator, creation tx, block, code
  size/hash, balance, history) — without source verification
- Active validator set and the validator reward pool balance
- An admin panel for managing the node endpoint pool (RPC/WSS/gRPC) with health

Navigation and panels are driven by an `/api/v1/capabilities` module registry, so
features that are not ready — oracle prices, a Yieldchain POX view, an ad server —
appear as disabled roadmap entries rather than invented data.

## Roadmap

See **[ROADMAP.md](ROADMAP.md)** for what is done (with dates), what is next, and the
known risks. New work is appended there.

At a glance: indexer, API, and the block/transaction/address UI are working against live
chain data. Balances, `evm_from`, contract-creation addresses and validator pages are not
built yet.

## Documentation

Full documentation lives in [`docs/`](docs/README.md):

| Document | Covers |
|---|---|
| [What is PoNA](docs/what-is-pona.md) | Why this explorer exists — the reward ladder and the `num_txs` trap |
| [Architecture](docs/architecture.md) | Indexer, API, frontend and the watermark invariant |
| [Data model](docs/data-model.md) | Tables, the pseudo-transaction rule, address encoding |
| [API](docs/api.md) | The `/api/v1` contract |
| [Running](docs/running.md) | Full-stack setup and troubleshooting |
| [Adding a network](docs/adding-a-network.md) | The MetaMask button and its pitfalls |
| [Limitations](docs/limitations.md) | What is not built, and what is unverified |

## Status

**Beta.** The explorer works end to end against the Hoodium Devnet — blocks,
transactions and addresses render from a live index, and PoNA is shown per block. It is
still under heavy development: see [ROADMAP.md](ROADMAP.md) for remaining work and
[docs/limitations.md](docs/limitations.md) for what is unverified.
## Stack

- **Vite + React 19 + TypeScript**
- **TanStack Query** for data fetching (one hook per endpoint, 6s refetch)
- **React Router** for routing
- Backend: Go indexer + REST API over Postgres (separate repository)

No component library: the UI is a handful of tables and definition lists, and a
dependency would cost more than it saves.

## Development

Requires Node.js 20+.

```bash
cd blockdium
cp .env.example .env
npm install
npm run dev          # http://localhost:5173
```

Point at a different API with `VITE_API_BASE_URL=http://host:8080 npm run dev`.

Running against a backend on this machine means starting it with this origin allowed,
otherwise the browser blocks every request:

```bash
BLOCKDIUM_CORS_ORIGINS=http://localhost:5173 make serve
```

That line is for local development only. Production does not use it — see
[Deployment](#deployment).

### Environment

Every value is optional — see [`.env.example`](.env.example). The two that matter:

| Variable | Default | Purpose |
|---|---|---|
| `VITE_API_BASE_URL` | `http://127.0.0.1:8080` | Blockdium API base |
| `VITE_EVM_RPC_URL` | `https://rpc.hoodium.dev` | EVM JSON-RPC written into MetaMask |

`VITE_EVM_RPC_URL` is stored **permanently in the visitor's wallet** by the "Add
Mainchain Devnet" button, so it must be publicly reachable. Overriding it with a
loopback address gives every visitor a chain they cannot use.

### Adding Devnet to MetaMask

The header button calls `wallet_addEthereumChain` with the official Devnet parameters:

```
chainId       0x19c0   (6592)
chainName     Hoodium Devnet
symbol        RUNE     (18 decimals)
rpcUrls       https://rpc.hoodium.dev
```

Every outcome is reported in the UI — added, already present, cancelled, no wallet
detected, or an error — because a wallet button that silently does nothing is
indistinguishable from a broken one.


| Script | Purpose |
|---|---|
| `npm run dev` | Vite dev server on :5173 |
| `npm run build` | typecheck (`tsc -b`) + production bundle |
| `npm run typecheck` | `tsc -b --force` |
| `npm run lint` | oxlint |

> **Note on typechecking:** the root `tsconfig.json` uses `"files": []` with project
> references, so `tsc --noEmit` checks **nothing** and exits 0. Use `tsc -b`.

## Deployment

The frontend calls the Blockdium API remotely. Two ways, and they differ in one
setting — **CORS**.

| | How the browser reaches the API | CORS setting |
|---|---|---|
| **A. Proxy** (preferred) | The frontend host rewrites `/api/*` to the API | **None.** Same origin, so CORS never applies. |
| **B. Direct** | Browser calls `https://api.blockdium.io` | `BLOCKDIUM_CORS_ORIGINS='https://blockdium.io'` on the API |

### A — proxy (recommended)

Leave `VITE_API_BASE_URL` **unset**; the build then calls its own origin. On the frontend host
(Vercel, Netlify, etc.) add a rewrite:

```
/api/*  →  https://api.blockdium.io/api/*
```

Nothing on the API side needs configuring.

### B — direct

```bash
VITE_API_BASE_URL=https://api.blockdium.io
```

and start the API with the production origin allowed:

```bash
BLOCKDIUM_CORS_ORIGINS='https://blockdium.io' blockdiumd serve
```

The value must be the **exact origin** — scheme and host, no trailing slash. `http` instead of
`https`, or a trailing `/`, means the browser still blocks every request.

Full setup — VPS, TLS, nginx, systemd, frontend host — is in
[`docs/deployment.md`](docs/deployment.md).

## Structure

```
src/
  api/         typed client + wire types for /api/v1
  components/  PoNA panel, state gate, shared tables
  hooks/       TanStack Query hooks (one per endpoint)
  lib/         formatting: amounts, times, band labels
  pages/       overview, blocks, transactions
```

Two conventions from the API are load-bearing and are encoded in the types:

- **Amounts are `{arune, rune}`** — `rune` is a display string; `arune` is the exact
  base-unit integer as a string. Never do arithmetic on `rune`; 18 decimals do not
  survive a float.
- **Unknown is `null`, never `0`.** A missing value renders as `—`, because a zero
  would be a claim rather than an absence.

## Licence

**MIT** — see [LICENSE](LICENSE).

Copyright (c) 2026 Hoodium Network
