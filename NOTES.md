# Notes – Angel's fork of NeonPlan 3D

Working notes for this fork (`Redibcn/neonplan3d`, branch `angel/base`).
Upstream is `Mastershort/neonplan3d`; `main` tracks upstream, work happens on
`angel/*` branches.

## Repository map

| Path | What it is |
|---|---|
| `custom_components/neonplan3d/` | HA integration (Python). `packs.py` = pack format + publisher keys, `storage.py` = plan/packs in `.storage`, `websocket.py` = the `neonplan3d/*` WS API, `schema.py` = plan schema, `license.py` = shop connection. |
| `custom_components/neonplan3d/frontend/` | **Committed** JS bundles. CI fails when they are stale → always `npm run build` before committing. |
| `frontend/` | Source: Lit 3 + TypeScript, no decorators; three.js in a separate lazily loaded bundle. `src/viewer/` = the 3D view, `src/components/` = editor UI, `src/import/` = import page, `src/timetravel/` = time travel. |
| `docs/` | `manual.md` (§7.3 furniture packs, §7.6 furniture workshop / own models), `packs.md` (pack format), `plan-format.md`, `ai-import.md`, `release-*.md`. |
| `tools/fp3dpack.py` | `keygen` / `sign` / `verify` for pack signing. Needs the project venv. |
| `tests/`, `pyproject.toml` | pytest (186 tests) + ruff config. |
| `private/` | **git-ignored.** Pack sources, signing key, unpublished docs live here. |

## Environment (already set up)

```bash
cd ~/repos/neonplan3d
.venv/bin/python -m pytest -q      # 186 passed
.venv/bin/ruff check . && .venv/bin/ruff format --check .
cd frontend && npm ci
npm run typecheck                  # tsc --noEmit
npm test                           # 823 passed
npm run build                      # esbuild, enforces size budgets
```

`npm run build` is reproducible here: regenerated bundles are byte-identical
to the committed ones.

## Deploy to Home Assistant

`deploy.local.json` (git-ignored) holds the target: currently a local staging
folder, because the HA config is not mounted on this machine.

```bash
cd frontend && npm run deploy      # copies custom_components/neonplan3d → staging
rsync -avi --delete --exclude '__pycache__/' --exclude '*.pyc' \
  -e "ssh -i ~/.hermes/keys/ha_diag_ed25519 -o StrictHostKeyChecking=no" \
  .deploy-staging/neonplan3d/ root@192.168.1.77:/config/custom_components/neonplan3d/
```

Python changes (anything imported at start-up, e.g. `packs.py`) need
`ha core restart` — reloading the config entry does **not** re-import the
module. Frontend-only changes need a browser reload.

Backup before a deploy:
`tar czf /backup/neonplan3d-$(date +%Y%m%d-%H%M%S).tar.gz -C /config custom_components/neonplan3d .storage/neonplan3d.*`

## Own furniture and lamps (the point of this fork)

Packs are JSON signed with Ed25519; HA only imports packs whose public key is
in `PACK_PUBLIC_KEYS` (`custom_components/neonplan3d/packs.py`). This fork adds
the local key `60d8ed14f54f`; the **private key never enters the repository**
(`~/.hermes/keys/angel-fp3dpack.pem`, mode 600 — keep a backup).

```bash
.venv/bin/python tools/fp3dpack.py sign private/packs/mi-casa.json \
    --key ~/.hermes/keys/angel-fp3dpack.pem --licensee "Angel" \
    --out private/packs/mi-casa.fp3dpack
.venv/bin/python tools/fp3dpack.py verify private/packs/mi-casa.fp3dpack
```

Item basics (full spec in `docs/packs.md`): `size` in metres; every part
dimension is a **fraction** of it (`y` + `h` ≤ 1); `box`/`cyl`/`loft`, max 60
parts; `light: floor|pendant|wall|…` + `"glow": true` parts make it a lamp that
follows a HA light; `electric: true` links a switch/power sensor; `mount:
wall|ceiling` for wall and hanging pieces; `group`/`room`/`tags` place it in the
library. Sign → import in the editor under **Möbel → Pack importieren …** (WS
`neonplan3d/packs/import`).

## Keeping up with upstream

```bash
git fetch upstream
git rebase upstream/main angel/base     # or merge, whichever the change needs
cd frontend && npm ci && npm run build && npm test
# if bundles changed: deploy + ha core restart
```

General fixes that help everyone belong in a PR to `Mastershort/neonplan3d`
instead of only in this fork.

## State of the HA install

- HA 2026.12.2 at `192.168.1.77`, integration 4.3.0 (matches upstream release).
- Plan: one floor ("3"), 10 rooms, 11 openings, 99 furniture pieces,
  revision 2066, `.storage/neonplan3d.building`.
- The plan is reached from the sidebar panel `/neonplan3d` and a badge on the
  17 views of the "Resumen" dashboard; no NeonPlan card is embedded in a view yet.
