# info150 — Triage4 Monorepo: Medical Decision-Support Research Stack

**A 17-package medical decision-support research monorepo organized around the flagship DARPA Triage Challenge stack with 14 civilian/non-human domain adaptations, shared infrastructure layers, and cross-sibling coordination.**

## Overview

info150 is a **production-grade research platform** for decision-support systems across medical and non-medical domains. It addresses a core problem: *How do you build reusable perception-to-reasoning pipelines that adapt to wildly different domains (human triage, veterinary, wildlife, industrial safety, sports) without code duplication or forced abstraction?*

**Three-layer architecture:**

1. **Flagship + 14 Siblings** — Domain-specific perception, signatures, and reasoning (triage4 + triage4-{wildlife, aquaculture, fitness, etc.})
2. **Biocore** — Narrow shared utilities (CRC32, regex patterns, weight normalization — only patterns duplicated ≥12 times)
3. **Portal** — Cross-sibling coordination layer (discovers relationships no single sibling can see on its own)

This monorepo ships **research-grade decision-support**, not certified medical devices. Each sibling is documented with its boundaries, risk registers, and appropriate use cases.

## Quick Start

### Prerequisites

- **Python 3.11+** (all packages require `>=3.11`)
- **git** — for cloning
- **GNU make** — for developer targets
- *(Optional)* **Docker + docker-compose** — for flagship dashboard
- *(Optional)* **Node.js 18+** — for flagship web UI

### Installation (3 Minutes)

```bash
# 1. Clone
git clone https://github.com/svend4/info150.git
cd info150

# 2. Create virtual environment
python -m venv .venv
source .venv/bin/activate    # Linux/macOS
# .venv\Scripts\activate       # Windows PowerShell

# 3. Install + run flagship (DARPA Triage Challenge stack)
cd triage4
make install-dev              # pip install -e '.[dev]' + tooling
make qa                        # ruff + mypy + pytest (~3 seconds)
make benchmark                # 8-casualty end-to-end pipeline demo
```

### Run a Sibling

```bash
# Every sibling uses same pattern (no interdependencies)
cd triage4-rescue             # or any sibling
make install-dev
make qa
make demo                      # domain-specific demo
```

### Run All Packages (CI Sweep)

```bash
for pkg in biocore portal triage4 triage4-*; do
  ( cd "$pkg" && make install-dev && make qa ) || break
done
```

### Docker (Flagship Only)

```bash
cd triage4
make docker-compose-up
curl http://localhost:8000/health
make docker-compose-down
```

## Repository Map

```
info150/
├── README.md                           # This file (orientation + map)
├── INSTALL.md                          # Step-by-step installation
├── DEMOS.md                            # How to run demos for each package
├── DOMAIN_ADAPTATIONS.md               # 14-sibling strategy & philosophy
├── V13_REUSE_MAP.md                    # Archive reuse decision matrix
├── ARCHIVES.md                         # Historical artifacts (read-only)
│
├── [TIER 1: FLAGSHIP]
│
├── triage4/                            # ⭐ DARPA Triage Challenge Stack
│   ├── README.md                       # Flagship-specific guide
│   ├── docs/
│   │   ├── STATUS.md                   # Current implementation status
│   │   ├── REGULATORY.md               # SaMD/IEC-62304 compliance
│   │   ├── DEPLOYMENT.md               # Container + systemd + edge profiles
│   │   └── ...
│   ├── triage4/
│   │   ├── perception/                 # Frame sources (video, RTSP, synthetic)
│   │   ├── signatures/                 # Vital sign extraction (remote heart rate, breathing, etc.)
│   │   ├── state_graph/                # Skeletal graph + conflict resolution
│   │   ├── triage_reasoning/           # Score fusion, uncertainty modeling
│   │   ├── mission_coordination/       # Task queue, assignment engine
│   │   ├── world_replay/               # Timeline storage + replay
│   │   ├── integrations/               # Platform bridges (DJI, ROS2, etc.)
│   │   ├── medical_model/              # Larrey baseline, mortal thresholds
│   │   └── ...
│   ├── tests/                          # Pytest suite + simulation
│   ├── web_ui/                         # React dashboard (Node.js 18+)
│   ├── Dockerfile                      # Slim multi-stage container
│   ├── docker-compose.yml              # With TLS edge profile option
│   ├── Makefile                        # Developer targets
│   ├── pyproject.toml                  # Dependencies, version
│   └── CHANGELOG.md                    # Release history
│
├── [TIER 2: DOMAIN SIBLINGS — 14 PACKAGES]
│
├── triage4-wild/                       # 01: Wildlife terrestrial (mammals, big cats, etc.)
├── triage4-bird/                       # 02: Wildlife avian (birds, raptors)
├── triage4-fish/                       # 03: Wildlife aquatic + aquaculture
├── triage4-fit/                        # 04: Fitness / wellness
├── triage4-clinic/                     # 05: Telemedicine pre-screening
├── triage4-home/                       # 06: Elderly home care
├── triage4-site/                       # 07: Industrial safety
├── triage4-pet/                        # 08: Veterinary clinic
├── triage4-rescue/                     # 09: Disaster response (multiuser v13 pilot)
├── triage4-farm/                       # 10: Livestock / agtech
├── triage4-aqua/                       # 11: Pool / beach safety
├── triage4-sport/                      # 12: Sports performance monitoring
├── triage4-drive/                      # 13: Driver fatigue / distraction
├── triage4-crowd/                      # 14: Crowd safety / density
│
│   Each sibling has identical structure:
│   ├── triage4_[name]/
│   │   ├── perception/              # Domain-specific frame source
│   │   ├── signatures/              # Domain-specific vital signs / markers
│   │   ├── state_graph/             # Domain topology (not 13-joint humanoid)
│   │   ├── decision_support/        # Reasoning layer (domain thresholds)
│   │   ├── [optional] portal_adapter.py  # Hooks for cross-sibling portal
│   │   └── ...
│   ├── docs/
│   │   ├── PHILOSOPHY.md            # Boundaries, disclaimers, risk register
│   │   ├── REGULATORY.md            # Domain-specific compliance (vet law, sports, etc.)
│   │   └── SIGNATURES.md            # Detailed signature documentation
│   ├── tests/                       # Pytest + synthetic data
│   ├── web_ui/                      # (optional) Domain dashboard
│   ├── Makefile                     # Same pattern: install-dev, qa, demo
│   └── pyproject.toml
│
├── [TIER 3: SHARED UTILITIES]
│
├── biocore/                            # Narrow shared utilities (frozen)
│   ├── biocore/
│   │   ├── checksums.py               # crc32_seed, DECIMAL_PAIR_RE
│   │   ├── validators.py              # check_sms_cap, normalise_weights
│   │   ├── scoring.py                 # weighted_overall, apply_channel_floor
│   │   └── ...
│   ├── tests/
│   ├── Makefile
│   └── pyproject.toml
│   
│   Philosophy: Extract ONLY byte-level patterns duplicated across
│   ≥12 siblings. Frozen scope — no further extraction planned.
│
├── portal/                             # Cross-sibling coordination (read-only)
│   ├── portal/
│   │   ├── coordinator.py              # Read sibling Reports/Alerts
│   │   ├── adapter_registry.py         # Voluntary per-sibling adapters
│   │   ├── bridge.py                   # Typed relationships (co-occurrence, escalation, etc.)
│   │   └── ...
│   ├── tests/
│   ├── Makefile
│   └── pyproject.toml
│   
│   Philosophy: Inspired by github.com/svend4/nautilus
│   "Not merger, compatibility" — Portal reads sibling outputs,
│   discovers relationships no single sibling can detect.
│   Adapters voluntary; pilots ship for fish, bird, wild.
│
├── [HISTORICAL ARCHIVES — READ-ONLY]
│
├── Branch · Branch · Branch · Обзор проекта svend4_meta2.{md,txt,json}
│   # Original 2026-04-01 ChatGPT design log seeding this monorepo
│   # Frozen; never consumed by any build
│
├── triage4_repo_v13.zip
│   # Alternative SaaS variant (PHI/regulatory sensitive)
│   # Reference scaffolding for multi-user features (see V13_REUSE_MAP.md)
│   # First adopter: triage4-rescue (copy-fork, not import)
│
└── LICENSE (MIT)
```

## Three-Layer Philosophy

### Layer 1: Siblings (Deepening, Independent)

**Principle:** *Copy-fork from triage4, then grow your own depth. No imports between siblings.*

Each sibling is a **complete, independent package** that:
- Copies relevant perception/signatures from triage4 baseline
- Specializes domain-specific reasoning (new thresholds, formulas, risk registers)
- Can diverge freely (add proprietary plugins, custom dashboards, etc.)
- Never imports from other siblings (prevents entanglement)
- Ships as standalone library (can be used without other siblings)

**Why copy-fork instead of shared abstraction?**
- Avoids premature generalization (what works for humans may not work for fish)
- Each sibling's code is readable without understanding 13 other domains
- Domain specialists can modify without fear of breaking other siblings
- Regulatory compliance is per-sibling, not monolithic

**Example:** `triage4-fish/` and `triage4-bird/` both use `breathing_signature.py`, but tuned for different species. Rather than a super-generic breathing detector, each owns its own calibration. If aquaculture discovers a better algorithm, it spreads via copy-fork — not API changes.

### Layer 2: Biocore (Frozen, Shared)

**Principle:** *Mechanical duplications only. If ≥12 siblings re-implement the same 4-line helper, it goes here. Period.*

Biocore contains **byte-level utilities** extracted from multiple siblings:
- `crc32_seed` — CRC checksum calculation
- `DECIMAL_PAIR_RE` — Regex for numeric pairs
- `check_sms_cap` — SMS length validation
- `normalise_weights` — Weight unit conversion
- `weighted_overall` — Score fusion with weights
- `apply_channel_floor` — Channel-specific minimums

**Frozen scope:**
- No new patterns extracted unless present in ≥12 siblings
- No higher-level abstractions (use portal for that)
- Each function is minimal, documented, tested independently
- Siblings import directly: `from biocore import check_sms_cap`

Answers the question: *"What byte-level helper does every sibling re-implement?"*

### Layer 3: Portal (Coordination, Read-Only)

**Principle:** *Read sibling outputs. Discover relationships. Never modify siblings. Adapters optional.*

Inspired by [github.com/svend4/nautilus](https://github.com/svend4/nautilus) — *"Не слияние — совместимость"* ("Not merger, compatibility").

Portal **does not**:
- Extract or share sibling code
- Modify any sibling
- Create a super-abstraction

Portal **does**:
- Read each participating sibling's `Report` / `Alert` output
- Apply small per-sibling adapter (data formatting)
- Discover typed `Bridge` relationships (co-occurrence, domain neighbor, escalation, geographic, temporal)
- Output cross-sibling insights no single sibling can generate

**Example:** `triage4-fish` and `triage4-aqua` both report "water hazard detected" (via portal adapters). Portal discovers: *"These two alerts correlate 94% of the time in coastal regions during storms. Worth investigating jointly?"* Neither sibling knew about the other; portal connected the dots.

**Three-Layer Summary Table**

| Layer | Rule | Philosophy |
|-------|------|-----------|
| **Siblings** | Develop in depth. Copy-fork. **No imports.** | Independence → clarity |
| **Biocore** | Duplicated ≥12 times. **Frozen scope.** | Minimal sharing → no creep |
| **Portal** | Read-only. Voluntary adapters. **Never wraps.** | Coordination → visibility |

## Architecture Deep Dive

### Flagship Stack (triage4)

The original DARPA Triage Challenge implementation. Perception-to-reasoning pipeline:

```
Video Input (webcam, RTSP, synthetic)
        ↓
[perception/frame_source.py]
        ↓
Frame (RGB, thermal, acoustic, etc.)
        ↓
[signatures/*] ← Extract vital signs
  - remote_vitals.py (Eulerian video magnification → HR, BP)
  - breathing_signature.py (chest motion FFT)
  - acoustic_signature.py (bandpower detector → distress calls)
  - thermal_signature.py (hot-spot asymmetry → wounds)
  - posture_signature.py (skeletal collapse detection)
        ↓
Raw Signatures {hr: 140, br: 28, thermal_asymmetry: 0.6, ...}
        ↓
[state_graph/skeletal_graph.py]
  13-joint humanoid model, attach signatures to joints
        ↓
State Graph (articulated skeleton with measurements)
        ↓
[state_graph/conflict_resolver.py]
  Reconcile contradictions (can't be both "conscious" and "breathing stopped")
        ↓
Canonical State (consistent, verified)
        ↓
[triage_reasoning/score_fusion.py]
  Weighted fusion: W1*HR_score + W2*BR_score + ... + W_N*MORPHOLOGY_score
        ↓
Triage Scores (priority: immediate, delayed, minor, expectant)
        ↓
[medical_model/larrey_baseline.py]
  Napoleonic battlefield rules + modern adjustments
        ↓
Final Classification (triage_priority: 1=immediate, 4=expectant)
        ↓
[mission_coordination/task_queue.py]
  Assign to nearest available medic → tracking + handoff
        ↓
Alert + Report (UI, remote systems)
```

**Key Modules:**

- **perception**: Video/audio/thermal input handling
- **signatures**: Domain-specific measurement extraction
- **state_graph**: Entity topology (joints, organs, relationships)
- **conflict_resolver**: Contradiction detection & resolution
- **triage_reasoning**: Probabilistic scoring
- **medical_model**: Domain thresholds and rules
- **mission_coordination**: Task allocation
- **world_replay**: Timeline storage + historical queries
- **integrations**: External platform bridges (DJI drones, ROS2 robots)

### Sibling Structure

Each sibling (`triage4-{name}/`) mirrors the flagship but specializes:

**Example: triage4-fish (Aquaculture)**

```
Video Input (underwater tank)
        ↓
[triage4_fish/perception/]
  FishFrameSource (dewarp underwater distortion)
        ↓
[triage4_fish/signatures/]
  - gill_rate_signature.py (gill motion detection)
  - fin_posture_signature.py (fin angle + fatigue)
  - coloration_signature.py (color shift → disease)
  - behavior_signature.py (erratic movement detection)
        ↓
Raw Signatures {gill_rate: 120, fin_angle: -15, color_saturation: 0.8, ...}
        ↓
[triage4_fish/state_graph/]
  Fish topology (not humanoid — 10 body segments, gills, fins)
        ↓
Fish State Graph (specialized morphology)
        ↓
[triage4_fish/decision_support/]
  Fusion with aquaculture-specific thresholds
        ↓
Fish Triage Score (health: good/stressed/critical)
        ↓
Alert (farmer, automated feeder, oxygen system)
```

**Key Difference from Flagship:** Lines 2, 4, 7, and 11 are entirely domain-specific. Lines 1, 3, 5, 6, 8, 9, 10 are mostly copied but tuned. No shared abstraction between siblings — they're independently readable.

### Portal Coordination

Portal sits between siblings:

```
triage4-fish     triage4-bird     triage4-wild
  ↓                ↓                ↓
Report            Report           Report
  ↓                ↓                ↓
  └─→ portal/adapter_registry ←──┘
       Adapters: fish_adapter(), bird_adapter(), wild_adapter()
       ↓
     Normalize to Bridge format
       ↓
   Portal Coordinator
   - Detect co-occurrence patterns
   - Cross-silo escalations
   - Temporal correlations
   - Geographic clusters
       ↓
   Cross-Silo Insight
   "Fish stress + bird alarm + wildlife distress correlate
    in estuarine regions during tide shifts"
```

Each sibling remains the **source of truth** for its data. Portal only reads outputs and discovers relationships.

## Development Workflow

### For Each Package

```bash
cd triage4-{name}

# 1. Install development dependencies
make install-dev
# Runs: pip install -e '.[dev]'
# Installs: ruff, mypy, pytest, hypothesis, claims-lint

# 2. Run QA suite (3 seconds typical)
make qa
# Runs: ruff (lint) → mypy (types) → pytest (tests) → coverage

# 3. Run domain-specific demo
make demo
# Flagship: make benchmark (8-casualty pipeline)
# Siblings: make demo (1-incident example)

# 4. Clean build artifacts
make clean

# Check all targets
make help
```

### CI Pipeline

`.github/workflows/qa.yml` matrix:
- Runs all 17 packages on every push
- Tests on Python 3.11, 3.12, 3.13
- Checks: ruff, mypy, pytest, SBOM generation
- Parallel matrix for speed

## Domain Adaptations (14 Siblings)

| # | Domain | Perception | Key Signatures | Deployment | Status |
|---|--------|-----------|---|---|---|
| 01 | Wildlife Terrestrial | Thermal camera | Posture collapse, thermal signature | Field monitoring | ✅ Pilot |
| 02 | Wildlife Avian | RGB + audio | Wing-beat frequency, call analysis | Nest/perch cams | ✅ Pilot |
| 03 | Aquatic / Aquaculture | Underwater RGB | Gill rate, fin angle, behavior | Tank sensors | ✅ Pilot |
| 04 | Fitness / Wellness | RGB + wearable | HR, BR, pose, exertion | Home/gym | ✅ Alpha |
| 05 | Telemedicine | RGB + vitals device | HR, BP, SpO2, posture | Remote clinic | 🔄 Beta |
| 06 | Elderly Home Care | RGB + wearable | Fall detection, inactivity, posture | Smart home | 🔄 Beta |
| 07 | Industrial Safety | Thermal + RGB | Posture, thermal stress, PPE | Factory floor | 🔄 Beta |
| 08 | Veterinary Clinic | RGB + devices | Species-specific vitals | Clinic | 🔄 Alpha |
| 09 | Disaster Response | Multi-modal | Injury, buried detection, comms | Search & rescue | ✅ Pilot (multiuser v13) |
| 10 | Livestock / Agtech | RGB + wearable | Lameness, mastitis, estrus | Farm sensors | 🔄 Alpha |
| 11 | Pool / Beach Safety | RGB | Drowning detection, fatigue | Lifeguard assist | 🔄 Alpha |
| 12 | Sports Performance | Thermal + RGB | Exertion, fatigue, heart rate | Training | ✅ Pilot |
| 13 | Driver Monitoring | RGB + sensors | Fatigue, distraction, eye closure | Vehicle dashboard | 🔄 Alpha |
| 14 | Crowd Safety | Thermal + RGB | Density, posture, panic signs | Event security | 🔄 Alpha |

**Status Legend:**
- ✅ Pilot: Tested in real environment, lessons learned documented
- 🔄 Beta: Code complete, testing in progress
- 🧪 Alpha: Core algorithms ready, needs integration

## Key Features

### 1. Deterministic Perception
- Extractable vital signs from video without relying on facial recognition
- Works across human, animal, and other domains
- Validated against ground truth via synthetic data + clinical datasets

### 2. Bayesian Reasoning
- Particle filter over discrete state space (Bayesian Twin)
- Soft probabilities instead of hard rules
- Uncertainty quantification built-in

### 3. Conflict Resolution
- Detects contradictory measurements (e.g., "conscious" but "apneic")
- Automatically resolves using evidence weighting
- Transparent audit trail of decisions

### 4. Multi-Platform Integration
- Drones (DJI, PX4)
- Robots (ROS2, mobile bases)
- Wearables (smartwatch, chest strap)
- Stationary (IP cameras, thermal sensors)
- All via unified `PlatformBridge` interface

### 5. Event-Driven Timeline
- Persistent storage of measurements + decisions
- Queryable by time, attribute, entity ID
- Replay capability (rewind and re-analyze)

### 6. Web Dashboard
- Real-time React UI (Node.js 18+)
- Multi-entity view (triage priorities)
- Historical timeline browser
- Alert configuration
- Multi-user (via v13 multiuser subpackage in rescue)

### 7. Docker Deployment
- Slim multi-stage Dockerfile
- docker-compose with optional TLS edge profile
- Three deployment modes: container, systemd, edge

### 8. Regulatory Documentation
- Domain-specific philosophy documents
- Risk registers per sibling
- Compliance roadmaps (SaMD, IEC-62304, veterinary regulations, sports medicine, etc.)
- Disclaimers on appropriate use cases

## Installation Troubleshooting

| Problem | Solution |
|---------|----------|
| `ModuleNotFoundError: No module named 'triage4'` | Ensure you've run `make install-dev` in the sibling |
| `pytest: command not found` | Activate venv: `source .venv/bin/activate` |
| `make: command not found` (Windows) | Use PowerShell: `pip install -e '.[dev]'` then `pytest` directly |
| Docker fails | Ensure Docker daemon running; check `docker compose version` |
| Web UI won't connect | Ensure flagship backend running (`make demo` first) |

See `INSTALL.md` for detailed per-platform instructions.

## Documentation Map

| Document | Purpose |
|----------|---------|
| `README.md` | This file (orientation + map) |
| `INSTALL.md` | Step-by-step installation (all platforms) |
| `DEMOS.md` | Running demos + expected output |
| `DOMAIN_ADAPTATIONS.md` | 14-sibling philosophy & reusable core |
| `V13_REUSE_MAP.md` | Archive reuse decision matrix |
| `ARCHIVES.md` | Historical artifacts explanation |
| `triage4/README.md` | Flagship-specific guide |
| `triage4/docs/STATUS.md` | Implementation status per module |
| `triage4/docs/REGULATORY.md` | SaMD compliance roadmap |
| `triage4/docs/DEPLOYMENT.md` | Container & systemd profiles |
| `<sibling>/docs/PHILOSOPHY.md` | Per-sibling boundaries & disclaimers |
| `<sibling>/docs/SIGNATURES.md` | Detailed signature documentation |

## Contributing

**We welcome contributions!**

Areas of interest:
1. **New domains** — Propose a triage4-* sibling (see DOMAIN_ADAPTATIONS.md)
2. **Signatures** — Add new vital sign extractors
3. **Conflict resolution** — Improve hypothesis reconciliation
4. **Performance** — Optimize perception pipeline
5. **Testing** — Expand test coverage
6. **Deployment** — Add Kubernetes profiles, systemd enhancements
7. **Documentation** — Translate, clarify, add examples
8. **Regulatory** — Domain-specific compliance roadmaps

**Process:**
1. Fork the repository
2. Create feature branch: `git checkout -b feat/your-feature`
3. Install dev + run QA locally
4. Make changes, ensure `make qa` passes
5. Push and open pull request
6. Engage in review

## Technical Specifications

**Language:** Python 3.11+  
**Async Framework:** asyncio + httpx (flagship)  
**Testing:** pytest + hypothesis  
**Linting:** ruff  
**Type Checking:** mypy  
**CI/CD:** GitHub Actions  
**Containerization:** Docker + docker-compose  
**Web UI:** React 18+ (Node.js 18+)  
**Deployment:** Container / systemd / edge-proxy  

## Disclaimer & Regulatory

**info150 ships research-grade decision-support software, not certified medical/safety devices.**

triage4 and siblings:
- Are designed as **decision-support aids** for qualified human operators
- Must not be used as **standalone** sources of clinical, operational, or safety decisions
- Each sibling documents its specific regulatory boundaries in `docs/PHILOSOPHY.md`
- Include risk registers per domain
- Require domain-specific compliance review before deployment

**Humans make final decisions. Systems assist.**

## License

**MIT License** — See individual LICENSES/ directories per package for detailed terms.

## Author & Acknowledgments

**Creator:** svend4 (ongoing research)

**Inspiration:**
- DARPA Triage Challenge (scientific challenge framework)
- Bayesian filtering & state estimation (Thrun, et al.)
- Decision-support systems research (Ware, Nielsen)
- Cross-domain software architecture (Unix philosophy)

**Research Context:**
- Part of broader INFO-* research program
- Companion projects: info140 (semantic rings), meta0 (AI runtime)
- Multi-year development with domain experts

## Contact & Questions

- **GitHub:** https://github.com/svend4/info150
- **Issues:** Report bugs or request features
- **Discussions:** Philosophical/architectural questions
- **Email:** See GitHub profile

---

**Last Updated:** December 2026  
**Version:** 17-Package Monorepo  
**Status:** Active Research & Development  

**Core Philosophy:** *"Decision-support serves many domains when you copy-fork rather than over-abstract. Independence breeds clarity."*
