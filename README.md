# TMS-EEG ContextTree Data Acquisition

Experiment controller for TMS-EEG studies using context-tree or pseudo-random stimulus sequences.

Controls a **MagVenture** TMS stimulator at varying intensities (80 / 100 / 120 % rMT),
monitors coil position through **InVesalius** neuronavigation, and sends 4-bit binary
triggers to an **ESP32** microcontroller for EEG event marking.

## Quick start

```bash
# Install uv (if you haven't)
curl -LsSf https://astral.sh/uv/install.sh | sh

# Install dependencies
uv sync

# Run the experiment
uv run tms-eeg
```

## Project structure

```
src/tms_eeg/
├── main.py                  ← experiment entry point
├── config.py                ← all experiment settings (edit before each session)
├── sequence.py              ← context-tree and pseudo-random sequence generators
├── hardware/
│   ├── stimulator.py        ← MagVenture controller
│   └── trigger.py           ← ESP32 serial trigger sender
└── navigation/
    ├── remote_control.py    ← Socket.IO relay client
    └── tracker.py           ← coil-on-target tracker

firmware/
└── trigger.ino              ← ESP32 Arduino firmware

tests/
└── test_sequence.py         ← sequence generation tests
```

## Configuration

Review `src/tms_eeg/config.py` before each session.

- **Session and design** covers the volunteer code, mode, sequence, trial and
  block counts, ITI, sequence export, and current direction.
- **Motor threshold and intensities** defines the resting motor threshold
  (`RMT_INTENSITY` in % MSO), the derived levels, and the map for `intensity`.
- **Pulse profiles** defines the waveform and simple or paired profiles for
  `paired-pulse`.
- **Neuronavigation and targeting** covers the InVesalius connection, target
  checks, and message topics.
- **Equipment communication** covers the MagVenture and ESP32 serial settings.
- **Diagnostics** controls verbose logging.

### Current direction

Set `CURRENT_DIRECTION` to `"Normal"` (default) or `"Reverse"` for the session.
In `paired-pulse`, it applies to both Standard and Dual events alongside
`PULSE_WAVEFORM`. In `intensity`, it applies to Standard events with the
waveform selected on the stimulator. The startup output shows the requested
direction. MagicPy reports `"Reverse"` as `"Reversed"` in device responses.

### Sequence generation

Set `SEQUENCE_ALGORITHM` in **Session and design**:

```python
SEQUENCE_ALGORITHM = "pseudo-random"  # or "context tree" for the original behavior
```

Context tree uses `ALPHABET` to choose the first symbol. Tree transitions can
still produce any of the symbols `0`, `1`, and `2`.

Pseudo-random generation chooses the first symbol uniformly from `ALPHABET`,
then chooses uniformly among all symbols other than the previous one. For example,
`0, 2, 0, 1, 2, 1` is valid. Counts per stimulus type are **not guaranteed to be equal**.
The alphabet must be nonempty and contain distinct symbols; more than one trial
requires at least two symbols. Keep symbols mapped in `INTENSITY_MAP` (normally
`[0, 1, 2]`). An unknown algorithm is rejected before connecting equipment.

Intensity mapping, EEG triggers, timing, pause/resume and target tracking are
unchanged. The no-repeat rule applies to the generated symbols, not hardware
retries: only preparation failures before a fire attempt may be retried, after
confirmed disarm (at most three preparation attempts per event).
Different symbols imply different intensities only when their mapped values differ.

With `EXPORT_SEQUENCE_TXT = True`, context-tree filenames retain the existing
`tree_sequence_...` prefix; pseudo-random filenames use `pseudo_random_sequence_...`.

### Constant condition

Use `constant` to repeat one condition without randomization:

```python
MODE = "intensity"
SEQUENCE_ALGORITHM = "constant"
ALPHABET = [2]
NUMBER_OF_STIMULI = 100
NUMBER_OF_BLOCKS = 1
```

This produces exactly 100 occurrences of symbol `2`, requesting the existing
`INTENSITY_MAP[2]` (`int(1.2 * RMT_INTENSITY)` in integer % MSO) and EEG code `3`
for every event. `ALPHABET` must contain exactly one integer symbol in `0–14`,
with a valid intensity/profile mapping. Invalid settings fail before connections.
For `MODE = "paired-pulse"`, the same algorithm repeats the selected `PULSE_MAP`
profile: symbol `0` is the example simple profile, while `1`/`2` are paired profiles.

Blocks, manual pause, target waiting and safety handling are unchanged. The
sequence is generated once and optionally exported as `constant_sequence_...`.
The default algorithm remains `context tree`; the pseudo-random no-repeat rule
is unchanged and is intentionally not used for a constant condition.

Both modes draw the interval from `ITI` (default `(4, 6)` seconds) and
schedule each trial relative to the previous fire command, with preparation
inside that interval. An event fires when its deadline has arrived and both
preparation and target checks pass. Late events start a new interval from their
own fire command. Measure physical pulse-to-pulse timing in the acquisition.
`MAGVENTURE_RESPONSE_DELAY` controls the pause before MagicPy reads a reply
and defaults to 0.05 s. Validate serial timing on the connected equipment.
With `ENABLE_LOGGING = True`, the log reports each preparation attempt's
duration, the sampled ITI, the interval between fire commands and dispatch
lateness. MagicPy replies report elapsed time, expected and received bytes,
and the result.

## Experiment blocks

Set the trial and block counts in **Session and design**:

```python
NUMBER_OF_STIMULI = 400  # total trials, not trials per block
NUMBER_OF_BLOCKS = 2    # 2 equal blocks of 200; default 1 disables block pauses
```

Any positive number of equal, nonempty blocks is allowed. The total must be
divisible by the block count; invalid settings fail before equipment connections.
The full sequence is generated/exported once. Block boundaries do not reset
context-tree history, pseudo-random order or the global event index. Paired
events still count as one trial each.

At each internal boundary, after allowing the final pair to complete if
applicable, the stimulator is disarmed and the session waits for **G**. Release
G and press it again if already held. Resume requires reacquiring target history
and preparing the next event. There is no programmed rest duration and no pause
after the final block. The next block's first trial still observes its ITI
deadline. B/G manual pause and target-loss waiting remain available.

If block-boundary disarm is not confirmed, firing is blocked: **R** retries the
disarm; once confirmed, **G is still required** to start the next block. Ctrl+C
exits through normal cleanup. Rest periods emit no extra EEG codes. Continuity
is in memory only, not a restart/recovery mechanism after exiting Python.

## Simple and paired-pulse protocol

Use `MODE = "paired-pulse"` to configure the waveform and pulse profiles in
`config.py`.

```python
MODE = "paired-pulse"
PULSE_WAVEFORM = "Biphasic"
CURRENT_DIRECTION = "Normal"
```

Configure `PULSE_MAP` before enabling this protocol:

| Symbol / EEG code | Condition | Required fields |
|---|---|---|
| `0` / `1` | Simple | `type="single"`, `label`, `a_intensity` |
| `1` / `2` | `paired_1` | `type="paired"`, `label`, `a_intensity`, `b_intensity`, `ipi_ms` |
| `2` / `3` | `paired_2` | `type="paired"`, `label`, `a_intensity`, `b_intensity`, `ipi_ms` |

The shipped profiles are **examples, not a validated experimental prescription**.
Set A (conditioning) and B (test) independently for each pair in integer **% MSO**
(`0–100`), and set each condition's onset-to-onset IPI in **milliseconds**.
The example IPIs remain `8.0` and `2.5` ms. Labels are arbitrary and do not control
stimulation: both profiles may be inhibitory conditions, such as SICI and LICI.
Rename `label` and configure each profile's A/B intensities and IPI explicitly;
choosing a label never automatically selects parameters or guarantees an effect.

`SEQUENCE_ALGORITHM` still selects order independently. `NUMBER_OF_STIMULI` counts
**events/trials**, not physical pulses: each paired event contains two pulses.
Pseudo-random excludes the previous condition, not pulses inside a pair.

The paired protocol uses Standard for singles and Dual for pairs, explicit
non-burst waveform (`Monophasic`, `Biphasic` or `HalfSine`), the requested
direction, and B/A ratio `1`. The controller sends burst index `2` to satisfy
MagicPy's command format. A single `fire()` requests the hardware-timed pair.
Preparation verifies the mode, waveform and direction reported by the
stimulator, plus the IPI for Dual. If a prepared event waits for the ITI, the
controller checks the settings again when the event is due and checks the target
after the serial read. An unavailable or mismatched readback blocks that fire
attempt and enters the preparation recovery flow. This extra read can delay a
scheduled dispatch by the serial response time.

The local `PairedPulseMagVenture` subclass encodes explicit `1–200 ms` IPIs in
`0.1 ms` increments, reproducing the reference project's lower-bound patch
without modifying `.venv` or globally patching MagicPy. It rejects missing,
nonfinite or nonrepresentable IPIs instead of silently truncating. MagicPy is
pinned to `0.1.6`; the adapter is used **only** for this protocol.

Encoding resolution is not device resolution: MagicPy's Dual/Twin response
decoder represents `100–200 ms` in `10 ms` steps (e.g. `110`, `150`, `200`).
An encodable value such as `150.1 ms` is not guaranteed to be physically supported.
No silent rounding is performed: if device readback differs from the requested
IPI, preparation fails and firing is blocked. Validate long intervals in the lab.

**Before experimental use**, confirm model and firmware support for the requested
mode, waveform and direction. On the bench, inspect device readback and measure
waveform polarity, pulse count, A/B amplitudes, IPI, paired-to-single transitions,
and any delay introduced by the final settings read.

The ESP32 firmware is unchanged: one EEG code marks the condition/event, not
individually synchronized A/B onsets. Existing software-trigger jitter remains.
An exception during or after an attempted fire stops the sequence without
repeating that event: delivery may be uncertain. Requested profiles are printed at startup and per event; use actual device
records/measurements to confirm delivery. Both modes can reuse a repeated
profile after a fresh settings and status readback confirms the requested
parameters, amplitudes and Enabled state. A mismatch, unavailable readback,
profile change or disarm requires full preparation. In paired mode, full
preparation can avoid a repeated arm command when it confirms Enabled.

If `set_mode` or `set_waveform` returns a MagicPy error (including `Empty`),
the paired controller requests fresh command-09 settings. Preparation continues
only if the readback succeeds and matches the requested mode and current direction.
Dual also requires the requested IPI, and waveform changes require the requested
waveform. A failed or mismatched readback reports both the
original command error and the independent check failure, without arming/firing.
This distinguishes a missing set acknowledgement from settings the device did
not apply; it does not establish Dual support on a particular device.

In paired-pulse mode, an `arm` error also requires a fresh status query.
Only a successful response with `Status: Enabled` allows preparation to
continue. This handles a missing acknowledgement when enabling an already
enabled device, without assuming its state from the previous event. Failed
queries, error payloads and `Disabled` status still block firing. The existing
amplitude, mode and IPI checks remain in place. `Enabled` is not proof of
charge readiness or physical delivery. With `ENABLE_LOGGING = True`, recovery
prints `Arm confirmed by independent Enabled status readback.`

## Testing

### Minimal safety layers (both modes)

- Preparation failures allow at most **three total attempts per event**, with the
  existing two-second retry wait and confirmed disarm before retrying.
- Any error during/after a fire attempt (including EEG marking) stops the session;
  it does not resend the pulse or claim that delivery did not occur.
- Failed disarm after preparation/fire errors stops retries; warnings remain
  visible with logging disabled. Target-loss waiting has the recovery below.
- Entering pause and losing target immediately before firing attempt disarm.
  Resume clears target history and requires reacquiring the existing gate.
- Coil out of target is an operational wait, not a preparation failure: the
  original sequence/index remain in memory, without consuming retry attempts.
  Once stable on target again, the same pending event is prepared and delivered.
  If disarm after target loss is not confirmed, the session stays open but firing
  is blocked. Check the device and press **R** to retry disarm once; release and
  press again if needed. G or target recovery alone cannot bypass this block.
  MagicPy 0.1.6 can report a reply-length error on disable, or `Empty` when
  already disabled. On a command error, the controller issues a fresh status
  query and accepts recovery only with error code zero and `Status: Disabled`.
  Error payloads containing `Disabled` alone do not release the block.
  Confirmed disarm returns to the normal target gate at the same event. Ctrl+C
  still exits. This is in-process continuity, not recovery after restarting Python.
- Normal exit, Ctrl+C, startup failures and operator-wait interruptions attempt
  stimulator disarm/disconnect, trigger close and tracker stop independently.
  Closing a serial port is not proof of physical disarm; inspect the device if
  acknowledgement fails. Software cleanup cannot handle power loss or forced kill.
- Invalid trial count, target history size, ITI, actual symbols and legacy
  intensities fail before opening equipment connections.

Reported reference equipment: X100 + Option, C-B70; GUI 7.2.5, PIC1 5.5.2,
PIC2 4.0.0, Nimbus 2.0.4. This records operator-provided identification, not a
certification of firmware compatibility or physical safety. Normal preparation,
sequence algorithms and EEG codes are unchanged. No thermal
limits, automatic reconnection or session recovery are implemented here.

See [TESTING.md](TESTING.md) for details.

```bash
uv run pytest
```

## Keyboard controls during experiment

| Key | Action |
|-----|--------|
| `S` | Start the pulse sequence |
| `B` | Pause the sequence |
| `G` | Resume the sequence |
| `R` | Retry unconfirmed disarm after target loss; never fires or skips an event |
