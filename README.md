# Manus AI — Orchestrated Agentic Digital Adoption

A C++ prototype exploring a multi-agent approach to digital banking
adoption for tier-2/3 users: repairing broken KYC uploads instead of
hard-failing them, sizing confirmation-screen text for low-end devices,
and scoring adoption using an Agentic Efficiency Score (AES) model.

Built for [Hackathon Name] · [Team Name]

> **Honesty note:** this is a hackathon prototype, not a production
> banking system. The scoring model and UI-scaling logic are real,
> working code. The OCR image-capture step is mocked with fixture data
> so the demo is deterministic — see [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)
> for exactly what's implemented vs. conceptual, and why.

## What it does

Runs a scripted walk-through of the "Onboard Pro" flow from our pitch:

1. **Parses a clean PAN scan** and extracts Name / DOB / PAN fields.
2. **Parses a blurred Aadhaar scan** and, instead of rejecting it, flags
   it for a "rotate/brighten your camera" retry — the behavior described
   in the deck.
3. **Computes confirmation-screen font sizing** across four device
   widths using a real auto-scale algorithm.
4. **Computes the Agentic Efficiency Score (AES)** from sample
   branch-level metrics, using the exact weighted formula from the deck.

## Architecture

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for the full data-flow
diagram and a table of what's real vs. mocked vs. not-yet-built.

```
src/main.cpp              CLI entry point, ties the three modules together
src/OCREngine.cpp         Post-OCR field extraction + confidence gating
src/UIController.cpp      Text auto-scaling for confirmation screens
src/OptimizationEngine.cpp AES formula
include/*.h               Public headers, each documents real vs. mocked scope
data/config.json          Tunable weights/thresholds
data/mock_inputs/         Fixture OCR text + voice transcript, for deterministic demos
tests/                    Unit tests for OptimizationEngine
```

## Dependencies

- CMake ≥ 3.16
- A C++17 compiler (g++, clang++, or MSVC)

No external libraries required — deliberately dependency-free so judges
can build it in one step.

## Build & run

```bash
mkdir build && cd build
cmake ..
make
./manus_adoption_demo
```

Run from the repo root (or copy `data/` next to the binary) so the
relative paths to `data/config.json` and `data/mock_inputs/` resolve.

## Run tests

```bash
cd build
ctest
# or directly:
./unit_tests
```

## Sample output

```
Manus AI - Orchestrated Agentic Digital Adoption (CLI demo)
Loaded config: w_kyc=0.45 w_vern=0.35 w_drop=0.2 conf_threshold=0.75

=== Step 1: Onboard Pro - PAN upload ===
Confidence: 0.91
[Onboard Pro] Scan accepted. Extracted fields:
  Name: RAVI KUMAR SHARMA
  DOB: 14/03/1988
  PAN: ABCPR1234K

=== Step 2: Onboard Pro - Aadhaar upload (blurred) ===
Confidence: 0.52
[Onboard Pro] Scan quality is low. Instead of rejecting the session,
prompting user: "Please rotate or brighten your camera and try again."

=== Step 3: UIController - confirmation screen sizing ===
  Screen width 320px -> font 14pt, ~41 chars/line
  Screen width 360px -> font 16pt, ~40 chars/line
  Screen width 420px -> font 19pt, ~40 chars/line
  Screen width 480px -> font 21pt, ~41 chars/line

=== Step 4: OptimizationEngine - Agentic Efficiency Score ===
  Sample branch metrics -> AES = 57.25 / 100
  3-period trend (illustrative) -> AES change = +26.85
```

## The Agentic Efficiency Score

```
AES = (0.45 * KYC_completion_rate)
    + (0.35 * vernacular_engagement_rate)
    - (0.20 * onboarding_dropout_rate)
```

reported on a 0–100 scale. Weights live in `data/config.json` and are a
reasonable starting point for this prototype, not values fit to real
production data.

## Roadmap / not yet built

- Real OCR (Tesseract or cloud) in place of the fixture-file stub
- Voice capture + vernacular NLU for the "Vernacular Coach" persona
- Core-banking API integration (govt ID verification, transfers, WhatsApp outreach)
- Orchestration across all four personas (currently only Onboard Pro's
  pipeline is demonstrated end-to-end)

Full detail in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Demo

- 🎥 3-minute pitch video: `[add your link here]`
- Terminal recording: `media/demo.gif` `[add before submitting]`

## License

MIT — see `LICENSE`.
