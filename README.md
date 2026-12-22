<p align="center">
  <img src="docs/assets/banner.svg" alt="Polyphony: architect, developer and QA auditor agents" width="100%">
</p>

<h1 align="center">Polyphony</h1>

<p align="center">
  <strong>A software "dark factory": hand it a spec, leave the room, let three agents argue it into shape.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Go-pure%20SQLite-00ADD8?style=flat-square&logo=go" alt="Go">
  <img src="https://img.shields.io/badge/Python-orchestrator-3776ab?style=flat-square&logo=python" alt="Python">
  <img src="https://img.shields.io/badge/Docker-zero%20egress-2496ed?style=flat-square&logo=docker" alt="Docker">
  <img src="https://img.shields.io/badge/Status-hackathon%20build%2C%20early-d9a441?style=flat-square" alt="Status">
</p>

---

## What is Polyphony?

Polyphony runs three AI agents as a small engineering team inside [BAND](https://app.band.ai). One designs, one builds, one tries to break what was built. After the first message, no human steers.

- **The architect** turns the spec into contracts and invariants, and writes no production code.
- **The developer** implements the brief and commits it.
- **The QA auditor** checks the exact commit and sends it back if it fails.

Built for the WeAreDevelopers x BAND Dark Factory hackathon, targeting the *pocketful* (wallet and payments) track.

---

## How it works

```
        Stage spec (the only human input)
                       │
                       ▼
             ┌───────────────────┐
             │     architect     │  contracts, invariants, task briefs
             └─────────┬─────────┘
                       ▼
             ┌───────────────────┐
      ┌────► │     developer     │  Go code, atomic commits
      │      └─────────┬─────────┘
      │                ▼
      │      ┌───────────────────┐
      └───── │    qa-auditor     │  no network, concurrency, fuzzing
    rejected └─────────┬─────────┘
                       ▼
                audit certificate
```

### The rules that make it a factory

| Rule | Why |
|---|---|
| Every handoff is self-contained | An agent only sees messages addressed to it |
| No questions to the human | Blockers are recorded, not escalated |
| Output must run with `--network none` | Nothing can quietly depend on the internet |
| QA never fixes its own findings | The auditor stays independent |

The full mandates are in [`mandates/`](mandates/) and the engineering report in [`FACTORY.md`](FACTORY.md).

---

## Where it stands

| Part | State |
|---|---|
| Three agent seats and launcher | Written |
| API contract and SQLite schema research | Written, in [`docs/recon/`](docs/recon/) |
| Stage 1 service | **Skeleton only:** a Go server with `/health` on pure-Go SQLite |
| Stages 2 to 4 | Not started |

### What broke, and what changed

The first autonomous run hit a sandbox fault. The second gave the developer one large brief, ran out of turn time and left code that did not compile, so it was removed. The answer was to split stage 1 into six small briefs, each ending in a commit and an explicit handoff. See [`evidence/`](evidence/).

---

## Run the stage 1 service

```bash
docker build -t polyphony-stage1 stage-1/
docker run --rm --network none polyphony-stage1
```

With `--network none` the port is not reachable from your host. Check it from inside the container:

```bash
docker exec <container-id> wget -qO- http://localhost:8080/health
```

Expected: `{"status":"ok","database":"connected"}`

## Run the agents

You need a BAND account, the `band-sdk` Python package with its Codex adapter, and your own keys in environment variables or the ignored local config files.

```bash
python launch_polyphony.py
```

The agents run with full filesystem access and auto-approval. Use a disposable machine or a sandbox.

---

## Project layout

```
band/       agent seat adapters
mandates/   the rules each seat follows
scripts/    provisioning and safety preflight
stage-1/    the service the factory builds
docs/       state and research notes
evidence/   what happened in each phase
```
