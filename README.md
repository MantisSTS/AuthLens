# AuthLens (Burp Extension)

AuthLens is a Burp Suite extension for focused, low-noise access-control testing: IDOR/BOLA, RBAC/BFLA, and privilege escalation checks. It centers on a single workflow (Baseline → Variants → Findings) with Burp‑native editors, highlighting, and an access matrix to make authorization drift obvious.

## What it does

- **Capture and baseline** a request as an authorization “scenario.”
- **Generate conservative variants** (cross‑user replay + object‑key mutation).
- **Compare responses** with watch rules and diffs.
- **Surface evidence** (baseline vs variant values) and summarize in a **matrix view**.

## Why it’s different (and better)

Most access‑control tools either require heavy configuration or produce noisy results. This extension focuses on fast, defensible signals with minimal setup.

Improvements over typical plugins:

- **Single workflow** instead of multiple modes: Baseline → Variants → Findings.
- **Low-noise defaults**: conservative mutations, rate limiting, scope guardrails.
- **Evidence‑first UI**: request/response viewers, diffs, and watch‑rule evidence side‑by‑side.
- **Burp‑native feel**: Montoya editors, Burp theme/fonts, no custom rendering quirks.
- **Access matrix**: shows allow/deny differences across profiles at a glance.

How it achieves that:

- Uses **Montoya editors** (request/response/raw) for native rendering and highlighting.
- **Anchored watch rules** extract the same field across responses even if content shifts.
- **Evidence scoring** flags interesting runs when values change or appear/disappear.
- **Persistence** of profiles, scenarios, and watch rules per project.

## Build (JDK 21)

```bash
./gradlew clean jar
```

The output JAR is at `build/libs/authlens-0.1.0.jar`.

## Load in Burp

1. Burp → Extensions → Installed → Add.
2. Extension type: **Java**.
3. Select the generated JAR.

## Quick Start (Baseline → Variants)

1. In Proxy/Repeater/Logger/Target, right‑click a request → **Send to AuthLens**.
2. Confirm detected **Object Keys** (IDs to mutate).
3. In the **AuthLens** tab, select a profile in the toolbar (or click **Import Profile**).
4. Click **Run Baseline**.
5. In the baseline response view, highlight a field and click **Watch Selection**.
6. Click **Run Variants** to execute cross‑user replay and object‑key mutations.
7. Review **Runs**, **Diff**, **Evidence**, and the **Matrix** for allow/deny differences.

## Core Concepts

### Scenarios
A Scenario is a captured request with:
- A **base request** (template).
- A **baseline response**.
- **Watch rules** for evidence extraction.
- **Object keys** used for mutation.

### Profiles
Profiles represent authorization contexts. A profile is just a header set:
- `Cookie`
- `Authorization: Bearer ...`
- Custom headers (API keys, tokens)

Use **Import Profile** to extract headers from the current request.

### Variants
Variants are generated from a scenario:
- **Cross‑user replay**: same request under other profiles.
- **Object‑key mutation**: increment/decrement numeric IDs, replace UUIDs.

### Watch Rules
Watch rules power evidence extraction and highlighting:
- **Selection** (anchored by context)
- **Regex**
- **JSONPath**
- **XPath**
- **Header**

Evidence is shown as **baseline → variant**, and the response viewer highlights matching text.

## Access Matrix
The matrix summarizes authorization outcomes across profiles:
- Rows = scenarios
- Columns = profiles
- Cells = Allowed / Denied / Redirected / Error / Unknown

Click a cell to jump straight to the evidence for that run.

## How it works (architecture)

Packages:

- `core/` – scenario control and run execution
- `http/` – request/response helpers, object‑key mutation
- `extract/` – identifier detection + watch rules
- `ui/` – Burp‑native UI components
- `model/` – scenarios, profiles, runs, evidence
- `diff/` – lightweight diff view
- `persistence/` – Montoya persistence integration

## Guardrails

- **Scope guard**: out‑of‑scope requests are skipped.
- **Rate limiting**: a small minimum delay between requests to reduce noise.
- **Concurrency**: bounded thread pool to keep UI responsive.

## Limitations (current)

- Object‑key mutations are basic (numeric +/-1, UUID random).
- No wordlist or harvest‑ID variants yet.
- Method swapping and endpoint sibling probes are not enabled yet.
- No profile refresh macro UI (stubbed via profile model).

## Tests

```bash
./gradlew test
```

## Notes

- Profiles, scenarios, and watch rules persist per Burp project.
- UI uses Burp theme + Montoya editors to stay native.

## Roadmap Ideas

- Wordlist & harvested ID sources
- Method swap / endpoint sibling probes (opt‑in)
- Profile refresh macro execution + logging
- Exportable finding bundles (request/response/evidence)
