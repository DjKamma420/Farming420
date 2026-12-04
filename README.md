# Farming420



# After all updates, this projekt is not up to date. I will not proceed with going further with it.







Farming420 is a profile-aware **Hypixel SkyBlock farming progression and profit planner**.

Live app: **https://djkamma420.github.io/Farming420/**

The goal is not to show a giant maxing checklist. The app should understand the player's current account, crops, physical farming tools, owned setups, unlocks and market conditions, then show the most useful next actions toward a maximized and profitable farming profile.

## Product direction

The application is designed around these layers:

**Account → Crop → Physical Tool → Loadout → Profit → Next Action**

The top-level UI is intentionally limited to: **Dashboard · Loadouts / Farming System · Garden · Effects · Tools · Shards / Accessories · Upgrades · QoL · Focus on Next · Info**. Vacuum configuration is part of Tools; Pest explanations and analysis are part of Info.

The main optimization target is long-term coin profit, while progression gates, unlock requirements, active grind time and passive/time-gated upgrades remain part of the recommendation path.

Read these files before changing progression or calculation logic:

- `AGENTS.md` — rules and source of truth for future development sessions
- `docs/PRODUCT_SPEC.md` — complete product goal and feature specification
- `docs/PROFILE_DATA_MATRIX.md` — what can be imported automatically from Hypixel and what still needs manual/external data
- `docs/PROFILE_MODEL.md` — normalized internal profile model, automatic item import and source provenance rules
- `docs/MATH_MODEL.md` — required calculation architecture and correctness rules
- `docs/VERIFIED_MECHANICS.md` — mechanics confirmed against a current source,
  with dates, plus the corrections and the gaps the verification pass found
- `docs/FARMING_HISTORY.md` — how farming has changed since 2021, which is what
  makes a verification date mean anything, plus the source's own caveats

## Current foundation

- all 13 current Garden crops are represented
- crop progress is stored separately per crop
- physical tool progress is stored separately per tool
- Sunflower and Moonflower correctly share one Eclipse Hoe state
- farming tool levels, Mk. II/Mk. III and Overclocker 3000 progression are represented
- account, crop, tool, gear, pets, Garden Chips, Attribute Shards, buffs and pests are separate layers
- local profile storage in the browser
- versioned data schema with ordered migrations
- full JSON backup and restore in Settings
- raw Hypixel Garden JSON import
- raw Hypixel profile/profiles JSON import
- Farming Skill XP detection and level derivation through Hypixel's current public skill resource table
- Garden crop-upgrade and unlocked-plot import
- live sync from your own API key, run automatically once it is entered
- synced values written straight onto the cards and marked as `synced`
- item-centric **Loadouts / Farming System**: pick the piece, its reforge,
  enchantments, recombobulator state and gemstones, per wearable configuration
- current `pets_data.pets` import with hidden-data semantics instead of treating missing data as no pets
- normalized profile snapshots with explicit provenance and unknown/hidden states
- profile and Garden imports merge into one stable internal model instead of exposing raw API field names to future calculators
- dependency-free Base64/gzip/NBT decoding of Hypixel inventory data
- automatic generic item import for inventory, armor, equipment, Ender Chest, Personal Vault, backpacks, talisman bag and saved armor/equipment loadouts when the API exposes them
- generic extraction of SkyBlock item IDs, UUIDs, reforges, all enchantment names/levels, gemstones, attributes, Farming for Dummies, recombobulation, Cultivating counters, Overclocker levels and item tiers
- UUID de-duplication of physical items while preserving all observed locations
- hidden inventory API data keeps last-known item data as stale instead of replacing it with an empty setup
- a single validated backup contract (`src/backup.js`) shared by all backup/restore surfaces
- Settings reachable at every viewport width, including the mobile layout where the sidebar is hidden
- installable PWA foundation; the legacy cache-first service worker is retired so it cannot pin stale builds
- each Pages deployment is stamped with its immutable Git commit SHA and exposed through `deploy-version.json`
- the browser checks that deployment marker on startup and when the app regains focus, then reloads a newer build when it is safe to do so
- deployment-time asset URLs are cache-busted from the commit SHA; ordinary code changes require no manual service-worker or app-version bump
- a dependency-free test suite covering migrations, backups, Hypixel adapters, NBT decoding, item/profile normalization, data-layer invariants and CSP-safe markup
- JavaScript validation plus service-worker retirement and update-delivery tests through GitHub Actions
- automatic GitHub Pages deployment on every push to `main`

## Getting your data in

Open **Settings** (top bar) and fill in two fields:

1. **Your Hypixel API key** — create one at
   [developer.hypixel.net](https://developer.hypixel.net/).
2. **Your Minecraft UUID** — the 32-character id of your account, with or
   without dashes.

That is all. The moment both are present Farming420 syncs on its own, and it
syncs again whenever you change either field or pick a different profile. It
reads your selected SkyBlock profile and its Garden and writes every value it
can derive onto the cards, where they show a `synced` badge. Editing such a
value by hand overrides it until the next sync.

The key is stored in your browser only, under a storage entry separate from the
app state, so it is **never** written into an exported backup, and it is sent
only to `api.hypixel.net`.

### Why a UUID and not a username

The app asks for a UUID because a static site cannot turn a username into one
reliably: Hypixel's `name` parameter is deprecated and not guaranteed correct,
`api.mojang.com` sends no CORS headers, and the `/key` endpoint that used to
return the key owner's UUID was disabled in August 2023. A UUID field needs no
third-party service and cannot silently resolve to the wrong account.

## Info

**Info** is the explanation-only hub for early- and midgame players. Reference
cards explain **what** a mechanic or upgrade is, **why** it matters, **when** it
becomes relevant, and **where/how** to find or obtain it. The page covers FF,
Crop Fortune, Overbloom, BPC, Pest pressure/spawning/loot, Vacuums,
Recombobulators, gemstones, reforges, important Garden locations and a
crop-specific strategy entry for every supported crop.

Every Info record has a stable anchor and search keywords. Global search routes
directly to the matching explanation instead of treating explanatory content as
an account setting. Current mechanic cards carry a source and verification date;
crop-specific cards reuse the source metadata already stored with the crop/tool
research.

The former **Guide 0-60** and the Pest explanation/analysis material live inside
Info instead of occupying separate top-level navigation pages. Account settings
and editable gear remain in their dedicated workspaces.

## Loadouts / Farming System

**Loadouts / Farming System** is the gear editor. A loadout is one complete
configuration you can actually wear. The current model exposes the FF and BPC physical sets, with Farming/Killing sharing FF armor and equipment and optionally using separate pets. These are alternatives, never additive sources.

Each loadout has slots for armour, equipment and the pet. Open a slot and you pick
the item, then its reforge, its enchantments and their levels, whether it is
recombobulated, and its gemstones. **Fill from sync** pre-fills the slots from
the gear your last profile sync found you wearing; a slot you filled in yourself
is never overwritten by it.

The item picker is filled from the official keyless
`/v2/resources/skyblock/items` resource, so no item list is hard-coded or
invented; reforge, enchantment and gem suggestions come from your own synced
items plus what `src/data.js` already names. Free text is accepted everywhere, so
a missing suggestion never blocks you.

Items sitting in storage are not assumed to be worn: only the armour, equipment
and active-pet data from your profile is used to pre-fill.

**Your active loadout drives the gear cards.** The set-wide bonuses -- Mossy on
full armour, Pesterminator on full armour, Rooted on full equipment and so on --
are worked out from the setup you have open, and they update the moment you
change it. Take one piece out of the set and the card clears again, because a
derived value should never outlive what supports it. A class you have not
touched falls back to the gear your last sync detected, so the cards still work
before you ever open the loadout workspace. Values you typed in by hand are never
recomputed away.

The farming tool is deliberately not a loadout slot. It is already crop-scoped and
filled automatically by the sync, and a second manual copy would give the same
value two competing sources.

### Where do I find a value?

Use **Info** for explanations and acquisition/location guidance. Search for the
mechanic, item, crop or place and open its direct Info result. Values that are
actual profile inputs keep their **Where do I find this?** detail in the
relevant card or drawer.

`src/help-locations.js` still distinguishes synced values from verified and
unverified lookup guidance, but the UI does not use a generic "Ingame location
not documented" placeholder. When an exact path is not verified, Farming420
gives category-level lookup guidance plus the source instead of inventing a
specific menu path. See [`docs/FINDING_VALUES.md`](docs/FINDING_VALUES.md).

### What gets filled in

Farming Skill level, Garden plots, per-crop Garden upgrades, and — from the
decoded item NBT of your farming tools — Farming for Dummies, Overclocker 3000,
Dedication, Cultivating, Harvesting, Turbo-Crop, the reforge, a Perfect Peridot
and the Recombobulator, plus set-wide armour and equipment reforges and
enchantments when every slot is visible.

Entries that would need an item-id table this repository has not verified — tool
Mk. II/III tiers, armour set identity, accessories, pets, chips and shards — are
deliberately left for you to enter, and reported rather than silently set to
zero. `docs/PROFILE_DATA_MATRIX.md` lists exactly what is mapped and what is not.

### Without a key

  any stored key.
- **Raw JSON import** needs no key at all and still works entirely offline.

## Hypixel API architecture

A production Hypixel API key must **not** be embedded in a public GitHub Pages frontend.

The target architecture is:

```text
Farming420 PWA / GitHub Pages
            |
            | player/profile request
            v
            |
            | private Hypixel API key
            v
Hypixel Public API
```

each visitor supplies their own key, which keeps Farming420 a pure static site
with nothing else to deploy. Raw JSON import remains available and needs no key
at all. Public resource endpoints are always called directly.

See `docs/PROFILE_DATA_MATRIX.md` for the exact automation plan and `docs/PROFILE_MODEL.md` for the internal normalized representation.

## Settings and data safety

The persistence/update model is intentionally similar to the proven patterns in `DjKamma420/StundenplanNothing`:

- user state is local-first
- backups contain format and schema versions
- newer/incompatible backups are not silently overwritten
- restore validates the backup before replacing local state
- deployment identity comes from the Git commit SHA generated by Pages CI, not from a manually edited cache/version constant
- legacy Farming420 service-worker registrations and Cache Storage entries are removed before switching to a newer deployment
- a failed update check leaves the currently loaded application untouched

### Data schema and migrations

`DATA_SCHEMA_VERSION` in `src/config.js` is the version of the locally stored state. `src/migrations.js` holds an ordered registry of migrations; each entry raises the stored state to one specific version and must be idempotent, because the same migration also runs when an older backup is restored.

Current schema: **3**.

- schema 1 → 2: move crop and physical-tool progress into their correct scoped buckets
- schema 2 → 3: add the persistent normalized profile snapshot boundary without fabricating imported data

Rules for changing the schema:

1. add a migration entry instead of editing an existing one — old backups still need to arrive at the old versions
2. raise `DATA_SCHEMA_VERSION`
3. add tests to `tests/migrations.test.js` covering the old shape, the migrated shape and idempotence

State written by a newer app version is never overwritten: it is loaded read-only and reported in the console, and a newer backup is refused with an explanatory message rather than partially imported.

## Project structure

```text
Farming420/
├─ AGENTS.md
├─ README.md
├─ index.html
├─ manifest.webmanifest
├─ sw.js
├─ assets/
│  └─ icon.svg
├─ docs/
│  ├─ PRODUCT_SPEC.md
│  ├─ PROFILE_DATA_MATRIX.md
│  ├─ PROFILE_MODEL.md
│  └─ MATH_MODEL.md
├─ src/
│  ├─ app.js
│  ├─ backup.js
│  ├─ config.js
│  ├─ data.js
│  ├─ enhancements.js
│  ├─ enhancements.css
│  ├─ foundation.js
│  ├─ foundation.css
│  ├─ hypixel-import.js
│  ├─ item-normalizer.js
│  ├─ migrations.js
│  ├─ nbt.js
│  ├─ profile-items.js
│  ├─ profile-normalizer.js
│  ├─ profile-sync.js
│  └─ styles.css
├─ scripts/
│  └─ check-sw-manifest.js
├─ tasks/
│  └─ todo.md
├─ tests/
│  ├─ backup.test.js
│  ├─ csp.test.js
│  ├─ data.test.js
│  ├─ hypixel-import.test.js
│  ├─ item-normalizer.test.js
│  ├─ migrations.test.js
│  ├─ nbt-fixture.js
│  ├─ nbt.test.js
│  ├─ profile-items.test.js
│  ├─ profile-normalizer.test.js
│  └─ profile-sync.test.js
└─ .github/workflows/
   ├─ validate.yml
   └─ pages.yml
```

## Run locally

No build step is required.

```bash
python3 -m http.server 4173
```

Open `http://localhost:4173`.

A local HTTP server is required for module loading and PWA testing. The commit-derived `deploy-version.json` marker is generated only by the GitHub Pages deployment workflow.

## Tests

The test suite uses the built-in Node test runner and has no dependencies:

```bash
npm test
```

It covers the migration registry, backup contract, raw Hypixel JSON adapters, Base64/gzip/NBT inventory decoding, generic item normalization, profile item extraction, the normalized profile model, data-layer invariants and the markup rules the shipped Content Security Policy imposes.

Because `index.html` ships `script-src 'self'; style-src 'self'`, generated markup must not contain `style="..."` attributes or inline `on*` handlers — the browser drops both silently. Set widths through the CSSOM (`element.style.width`) and attach listeners in JavaScript.

## Calculation policy

The current planner is still an early marginal-Fortune prototype. It is **not yet the final profit recommendation engine**.

The final engine must calculate the player's before/after setup as pure, testable states and derive:

- expected coins per hour
- marginal coins per hour
- acquisition cost
- recoverable/resale value
- recurring costs
- active grind time
- passive waiting time
- payback time
- prerequisite/unlock paths
- data confidence and freshness

Normal crop drops, RNG drops, pest expected value, downtime, contest rewards and market-sale routes must be modeled explicitly rather than approximated by a single Fortune score.

## Development order

1. ~~Finish English-only runtime, versioned persistence, Settings and PWA/update safety.~~ Done.
3. **Turn normalized items/pets into mutually exclusive farming setup candidates and verify every mechanic in `src/data.js`.** Next correctness block.
4. Add Bazaar and auction valuation services with timestamps and confidence.
5. Build and test the crop/profit calculation engine.
6. Build prerequisite-aware action recommendations and payback views.
7. Add advanced pest, contest, RNG-drop and setup-specific models.

## Deployment

GitHub Pages deploys automatically on every push to `main` and can also be triggered manually. The workflow stamps the deployed `index.html` and local asset URLs with `${{ github.sha }}`, then writes the same SHA to `deploy-version.json`. Runtime update checks compare those two values, so normal releases do not require a manual service-worker version bump.

Live app: **https://djkamma420.github.io/Farming420/**
