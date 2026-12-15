---
title: "Musiq: what a quantum circuit sounds like, and what it doesn't (yet)"
description: "A browser studio that turns a quantum circuit's statevector into a WAV file, plus the gaps I found in my own code while writing this up."
tags: quantum, python, music, showdev
published: false
---

A Bell state is usually shown as a formula, (|00⟩ + |11⟩)/√2, or as a bar chart with two equal bars. I wanted to hear it. Musiq is a small studio for that: you draw a quantum circuit in the browser, press **Generate audio**, and get a WAV file built from the circuit's quantum state.

I built it for the qollab creative program. This post explains how the circuit-to-sound mapping works, shows real numbers from a run, and lists the gaps I found in my own code while fact-checking this article against the repo.

- Live app: https://musiquantum.vercel.app/
- Code: https://github.com/dorakingx/musiq

## What it does

![The Musiq web app with the Bell State (2Q) example rendered: gate palette on the left, the circuit on the visual lattice, and the waveform, spectrum and audio player below](https://raw.githubusercontent.com/dorakingx/musiq/main/images/app-bell-rendered.jpg)
*The live app after rendering the Bell State (2Q) example: build controls on the left, the circuit editor on the right, and the output (waveform, spectrum, player) below it.*

The web app has two editors over the same circuit:

- a **visual editor** for 2 to 10 qubits, with H, X, Y, Z, T, S, CNOT, CZ and measurement gates;
- a **code view** that takes OpenQASM 2.0, so you can paste a circuit from elsewhere.

A **Load example** menu loads ready-made circuits such as Bell (2 qubits), GHZ (3 qubits) and an example IQP circuit (4 qubits). You set the duration (0.5 to 60 s), the sample rate (22,050, 44,100, 48,000 or 96,000 Hz), the number of shots (128 to 8,192) and a backend, then generate. You get a playable, downloadable WAV, a waveform and spectrum preview, a text report of spectral measurements (centroid, bandwidth, rolloff, non-stationarity, modulation, spectral entropy), and a session log. The last two open from the **Analysis** button.

There are three backend choices: a local ideal simulator (the default), the IonQ simulator, and IonQ's QPU. The IonQ options need an `IONQ_API_KEY`; without one, the app falls back to the local simulator and writes a warning into the session log.

## How a state becomes sound

The core idea: each basis state of the circuit gets a pitch, and the size of that state's quantum amplitude decides how loud the pitch is. Its phase sets where the sine wave starts.

The pitch comes from a fixed palette of 22 notes between 110 Hz and 880 Hz, picked by the basis-state index:

```python
# musiq/modules/generator.py
def _index_to_musical_frequency(self, index: int) -> float:
    """Convert state index to musical frequency."""
    palette_len = len(self.NOTE_FREQUENCIES)
    note = self.NOTE_FREQUENCIES[index % palette_len]
    octave = min(index // palette_len, self.max_octave_spread)
    return note * (2 ** max(octave - 1, 0))
```

Indices 0 to 21 get the 22 palette notes. Indices 22 to 43 reuse the same pitches, so from 5 qubits up, different basis states can share a pitch: index 0 and index 22 are both 110 Hz. Index 44 and above are shifted up one or two octaves, so a 10-qubit circuit can reach 3,520 Hz.

Each basis state whose amplitude is at least 0.1% of the largest amplitude becomes one voice. A voice is a fundamental plus two quieter harmonics, phase-shifted by the complex phase of that amplitude, with a slight 5 Hz tremolo (a wobble in loudness):

```python
harmonic_mix = (
    0.7 * np.sin(2 * np.pi * freq * t + phase) +
    0.2 * np.sin(2 * np.pi * freq * 2 * t + phase * 1.5) +
    0.1 * np.sin(2 * np.pi * freq * 3 * t + phase * 2.0)
)
vib = 1 + 0.015 * np.sin(2 * np.pi * 5 * t + phase)
waveform += (amp * interference_factor) * harmonic_mix * vib
```

(`interference_factor` is 1.0 in the web app; an optional interference mode is off there.) The voices are summed, shaped by a smooth fade-in and fade-out, low-pass filtered at 6 kHz, and normalised. The web pipeline then applies an ADSR envelope (0.05 s attack, 0.1 s decay, 0.7 sustain, 0.3 s release) and normalises again.

What this means for familiar states:

- **Bell state.** Only |00⟩ and |11⟩ have amplitude, which are indices 0 and 3. You hear two equally loud tones, 110.00 Hz and 146.83 Hz.
- **GHZ state.** Only |000⟩ and |111⟩, indices 0 and 7: 110.00 Hz and 220.00 Hz, an octave.
- **Example IQP circuit.** All 16 basis states of the 4 qubits have amplitude, at two different levels, so you hear a dense chord.

![The Example IQP (4Q) circuit in the visual editor, with a dense spectrum of many peaks in the output panel](https://raw.githubusercontent.com/dorakingx/musiq/main/images/app-iqp-visual.jpg)
*Example IQP (4Q). Compare the spectrum with the Bell screenshot above: the Bell state shows six peaks (two tones, each with its 2nd and 3rd harmonic), while the IQP state fills the band with many more.*

Two caveats. First, the phase is almost inaudible. It only shifts where each steady sine wave starts, so (|00⟩ + |11⟩)/√2 and (|00⟩ − |11⟩)/√2 sound the same: their spectral centroids are 142.6156 Hz and 142.6131 Hz. Second, the sound reflects which basis states carry amplitude, and how much, in the computational basis. It is not a measure of entanglement, and the mapping is a design choice, not physics. A different palette would give different music from the same state.

## How it was built

- **Front end:** Next.js 14, React 18 and TypeScript. The visual editor, template catalog, player and charts live in `app/` and `lib/`.
- **API:** Python serverless functions on Vercel. `POST /api/generate_audio` takes either the visual circuit or QASM and returns the WAV as base64 plus the analysis.
- **Quantum:** Qiskit. The web API's requirements (`api/requirements.txt`) leave out Qiskit Aer. The API strips measurements, computes the ideal statevector with `qiskit.quantum_info.Statevector`, and samples shots from the probabilities. The IonQ path uses `qiskit-ionq` and polls the job until it finishes.
- **Also in the repo:** a Python CLI (`musiq_run.py`) and an older desktop GUI.

The web catalog only lists circuits the visual editor can draw (10 qubits or fewer). The `circuits/` folder also holds larger QASM files, up to 56 qubits. A full statevector grows as 2ⁿ, so those are not practical in the browser app.

## Results, with real numbers

On 15 Dec 2026 I ran three templates through the web pipeline: 2 seconds, 44.1 kHz, 1,024 shots, local ideal simulator.

| Template | Tones present | Spectral centroid | Spectral entropy (0–1) |
|---|---|---|---|
| Bell (2Q) | 110.00 + 146.83 Hz | 142.62 Hz | 0.2528 |
| GHZ (3Q) | 110.00 + 220.00 Hz | 190.81 Hz | 0.2485 |
| Example IQP (4Q) | all 16 basis states | 282.13 Hz | 0.4320 |

Each run took well under a tenth of a second on my laptop. Sending the same Bell request to the live app returned the same centroid (142.6156 Hz) and the same spectral entropy.

How to read these numbers: the centroid mostly tells you *which* indices carry amplitude, because higher indices map to higher notes in the palette. GHZ sits above Bell only because its second tone is index 7 (220 Hz) rather than index 3 (146.83 Hz). The spectral entropy is the more telling number: the IQP state spreads its amplitude over all 16 basis states, so its spectrum is flatter than those of the two-tone Bell and GHZ states.

## Limits I found while writing this

Fact-checking this post against the code turned up several things that are weaker than the app's labels suggest.

**1. Shots don't change anything you hear or see.** The audio is built from the exact statevector. The analysis is computed from the waveform. The sampled shots only set the "outcomes" count in the session log. I checked this: the WAV for a Bell state is byte-for-byte identical at 128 and at 8,192 shots.

**2. IonQ doesn't change the sound or the report, for now.** When you pick an IonQ backend, the statevector is still computed locally and drives the audio. The IonQ counts go into a probability distribution that is used only for one API metric (next point), so a successful IonQ run adds job status lines to the log and nothing else. If an IonQ job errors or is cancelled, the whole request fails; the local fallback only applies when the API key is missing. The audio generator already has code paths that build sound from measured outcomes or a probability distribution, but the web pipeline always passes the statevector, so they're never used. I haven't recorded an IonQ QPU run for this post.

**3. QPU jobs may not finish on the live app.** The IonQ poll loop has no timeout, and the Vercel function is capped at 300 seconds. A QPU job that waits in a queue longer than that would fail. I haven't tested this.

**4. Measurement gates don't affect the sound.** The simulator removes every measurement before computing the statevector, so an M gate, even in the middle of a circuit, changes nothing you hear.

**5. A mutual-information field is always 0.** The API response includes a `mutual_information` value between the first and second halves of the bitstrings, computed from the probability distribution, and a `quantum_likelihood_score` defined as spectral entropy × (mutual information + 1). Neither appears in the UI report. The pipeline passes the probabilities as a Python list, but the function only accepts a NumPy array or a dict, so it returns 0.0 for every circuit. Called with the array, it returns 1.0 for both Bell and GHZ. Until that's fixed, the score just equals the spectral entropy.

A few more points to be clear about:

- "Non-classical audio" and "quantum likelihood score" are the project's own names for heuristics. They describe the sound; they are not a test of quantumness.
- The note palette and harmonic mix are artistic choices.
- The duration, shots and qubit ranges above are the form's suggested limits (the spinner arrows stop there), but typed values aren't clamped and the API doesn't validate them, and the code view accepts QASM with any number of qubits. Very short durations (0.2 s in my test) fail with an error.
- The repo has no automated test suite yet.

## Try it

1. Open https://musiquantum.vercel.app/.
2. Pick **Bell State (2Q)** under **Load example**, press **Generate audio**, and listen for the two tones.
3. Load **GHZ State (3Q)** and compare: the second tone moves up to the octave.
4. Load **Example IQP (4Q)** for the denser sound.

To run it locally, `npm install && npm run dev` starts the UI, and `npx vercel dev` also runs the Python API. The README has the CLI instructions.

{% embed https://github.com/dorakingx/musiq %}

Next on my list are the mutual-information fix and wiring the measured-outcome paths into the web pipeline (probably with a redesign), so simulator and hardware runs can be compared by ear.

---

*AI disclosure: much of Musiq's code was written with an AI coding agent (Cursor). This article was drafted with Claude (Claude Code) and fact-checked against the repository by a separate AI reviewer before publishing.*
