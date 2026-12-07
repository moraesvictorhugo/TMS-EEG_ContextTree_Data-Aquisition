# Testing Guide

This project uses [pytest](https://docs.pytest.org/) to run automated tests and [uv](https://docs.astral.sh/uv/) to manage the environment.

## What is tested?

The tests cover both sequence generators, text export and startup algorithm
selection. Startup tests mock all hardware, keyboard interaction and experiment
execution, so they do not connect equipment or fire pulses. They check:

| Test | What it verifies |
|---|---|
| Symbol transitions | After `2` → always `1`; after `(1,1)` → `0`; etc. |
| Constant condition | One-symbol repetition, invalid inputs, startup/export, 100 equal events and triggers, both modes and block pauses |
| Sequence length | Output has exactly the requested number of stimuli |
| Valid symbols | Every element is `0`, `1`, or `2` |
| Distribution | All three symbols appear in a large sequence |
| Pseudo-random transitions | No consecutive symbols are equal; two symbols alternate |
| Input validation | Empty/duplicate alphabets, insufficient symbols and negative counts fail |
| Text export | Both filename prefixes and numeric content; legacy calls remain valid |
| Startup selection | Both algorithms are selected correctly, with optional export |
| Invalid configuration | Unknown algorithms and invalid pseudo-random inputs fail before hardware |
| Paired-pulse adapter | Exact 1–200 ms encoding, rejection of invalid IPIs, original library unchanged |
| MagicPy compatibility | Adapter encoding matches 0.1.6 across 10–100 ms in 0.1 ms steps |
| Profile preparation | Both directions with Monophasic, Biphasic and HalfSine, Standard/Dual transitions, independent A/B intensities and Dual IPI readback |
| Current direction | Both modes pass the startup setting to the stimulator and reject invalid values before connecting. Real MagicPy decoding is tested with synthetic replies. |
| Generic paired conditions | Arbitrary SICI/LICI labels and preparation with 150/200 ms IPIs |
| Long-interval readback | Real MagicPy decoder with synthetic Dual replies; mismatched values block firing without rounding |
| Preparation failures | Communication/readback errors and stale preparation block firing |
| Missing settings acknowledgement | Mode/waveform errors require a fresh matching settings query; wrong mode, direction, IPI, waveform or failed readback block arming/firing |
| Missing arm acknowledgement | A fresh successful Enabled status is required; Disabled, malformed, failed or exceptional queries block preparation; repeated already-enabled events preserve fire/EEG counts without recovery disarms |
| Protocol integration | Opt-in controller, invalid profiles before connections, both sequence algorithms |
| Event loop | One fire/EEG code per event, legacy path preserved, preparation failure never fires |
| Verification after waiting | Direction changes and serial errors block fire/EEG for the pending event. The target is checked again after the settings read. |
| Bounded recovery | Up to three preparation attempts; confirmed disarm required; counter resets after success |
| Uncertain delivery | Fire/EEG errors stop without repeating an attempted event |
| Pause/target loss | Disarm before waiting; resume reacquires target history |
| Target continuity | Prolonged/repeated losses and losses between events preserve order/index in both modes |
| Blocks | One block preserves behavior; 400/2, 12/3 and one-trial blocks preserve event order in both modes |
| Block rest | No preparation/fire while waiting; failed disarm requires R followed by G; invalid divisions fail before connections |
| Target-loss disarm block | R retries once per press; holding R, G and target recovery cannot bypass block; Ctrl+C exits |
| Cleanup | Partial startup, operator wait, Ctrl+C and normal exit release resources independently |
| Cleanup failures | Warnings visible with logging disabled; original exception preserved |
| Basic settings | Trial count, history size, ITI and legacy intensity validation before connections |

Controller and loop tests simulate timing, keyboard input and serial access.
Before experimental use, verify mode, waveform, direction, waveform polarity,
pulse count, A/B amplitudes and IPI on the actual system. Include transitions
from paired to single and measure the timing impact of the settings read after
waiting for the ITI.

The hardware modules (stimulator, ESP32 trigger, neuronavigation) require the physical equipment and are verified manually in the lab.

---

## How to run

### 1. Install `uv` (if you haven't)

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### 2. Install the project

From the **project root** directory:

```bash
uv sync
```

This creates a `.venv/` virtual environment and installs all dependencies listed in `pyproject.toml`, including `pytest`.

### 3. Run the tests

```bash
uv run pytest
```

All tests should pass. The total includes the existing context-tree tests and
parameterized cases for pseudo-random generation, export and startup selection.

### 4. Run with more detail (optional)

If a test fails and you want to see exactly what went wrong:

```bash
uv run pytest -v
```

The `-v` flag shows each test name and its result individually.

---

## Running the experiment

After refactoring, the experiment is run with:

```bash
uv run tms-eeg
```

This calls `src/tms_eeg/main.py:main()` — the same logic as the old `python main_controler.py`, just properly packaged.

Alternatively, you can also run:

```bash
uv run python -m tms_eeg.main
```
