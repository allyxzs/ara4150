# Vaccination & Deworming Planner · ARA 4150

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4150/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4150/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Vaccination & Deworming Planner logo">

**Local planner for vaccination & deworming with routine, tasks, deadlines and on-device reminders.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Local planner for vaccination & deworming with routine, tasks, deadlines and on-device reminders. The demo is offline and deterministic: same input, same output, every time.

- A plan with a deadline becomes a weekly number: what remains divided by the weeks left. Adjust the pace, not the pet.
- Schedules depend on species, age and local rules: confirm every date and product with your veterinarian; this tool only organizes what you record.
- Progress is information, not pressure: a slower week is data for the plan, never a failure of care.
- Everything stays on this device: export a local JSON backup you control; nothing about your pet or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:41500> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Planned vaccine and deworming steps** = `12.0`
- **Already done** = `3.0`
- **Done per week** = `1.0`
- **Weeks in the plan** = `8.0`

Outputs:

- **Still to do**: `9.0`
- **Needed per week**: `1.12`
- **Projected by the deadline**: `11.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara4150 demo
Vaccination & Deworming Planner
{"agent": "ara4150", "name": "Vaccination & Deworming Planner", "inputs": [12.0, 3.0, 1.0, 8.0], "result": [9.0, 1.12, 11.0, 25.0]}
$ ./bin/ara4150 calculate 12.0 3.0 1.0 8.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4150","port":41500}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Data about your pet and about you never leaves this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: it does not replace a veterinarian and gives no diagnosis or treatment. Health decisions belong with your vet; in an emergency, seek veterinary care immediately. Schedules depend on species, age and local rules: confirm every date and product with your veterinarian; this tool only organizes what you record.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (41xx · Pets, Domestic Animals & Animal Care).
