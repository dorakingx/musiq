<p align="center">
  <img src="public/musiq_logo_v2.png" alt="Musiq" width="200">
</p>

<h3 align="center">Quantum Sonic Studio</h3>

<p align="center">
  Compose a quantum circuit in the browser, render it as audio, and inspect the waveform and spectrum.
</p>

<p align="center">
  <a href="https://musiquantum.vercel.app/"><b>Live app</b></a> ·
  <a href="https://dev.to/doraking/musiq-what-a-quantum-circuit-sounds-like-and-what-it-doesnt-yet-4b24">Write-up on DEV</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#known-limitations">Known limitations</a>
</p>

![Musiq with the Bell State (2Q) example rendered: gate palette, circuit editor, waveform, spectrum and player](images/app-bell-rendered.jpg)

## What it does

- **Build a circuit** on a visual lattice (2–10 qubits; H, X, Y, Z, T, S, CNOT, CZ, M) or paste OpenQASM 2.0 in the code view.
- **Start from an example** with the **Load example** menu: Bell, GHZ, IQP, Ring Entangle, Mixed Gates and more.
- **Render audio** on the local ideal simulator, or request the IonQ simulator / QPU.
- **Listen and inspect**: play or download the WAV, see the waveform and spectrum, and open **Analysis** for the spectral report and session log.

## Try it in 30 seconds

1. Open **https://musiquantum.vercel.app/**.
2. Pick **Bell State (2Q)** under **Load example** and press **Generate audio**. You hear two tones, 110 Hz and 146.83 Hz.
3. Switch to **GHZ State (3Q)**: the second tone becomes 220 Hz, an octave above the first.
4. Try **Example IQP (4Q)**: all 16 basis states sound at once, so the spectrum gets dense.

| Visual editor (Example IQP, 4Q) | Code (QASM) view | Analysis panel (Bell run) |
| --- | --- | --- |
| ![Example IQP circuit on the visual lattice with its waveform and spectrum](images/app-iqp-visual.jpg) | ![The same circuit in the OpenQASM 2.0 code view](images/app-iqp-qasm.jpg) | ![Analysis panel with the spectral report and session log](images/app-analysis-drawer.jpg) |

## How a circuit becomes sound

1. The circuit (visual or QASM) goes to `POST /api/generate_audio`.
2. Measurements are removed and the **ideal statevector** is computed with Qiskit.
3. Each basis state with a non-negligible amplitude becomes **one voice**:
   - **pitch** from the basis-state index, using a 22-note palette (110–880 Hz; indices 22–43 repeat it, higher indices go up one or two octaves);
   - **loudness** from the amplitude;
   - **start phase** from the complex phase.
4. The voices are summed, given an envelope and a 6 kHz low-pass filter, and returned as a WAV with waveform, spectrum and analysis data.

```python
# musiq/modules/generator.py — one voice per basis state
harmonic_mix = (
    0.7 * np.sin(2 * np.pi * freq * t + phase) +
    0.2 * np.sin(2 * np.pi * freq * 2 * t + phase * 1.5) +
    0.1 * np.sin(2 * np.pi * freq * 3 * t + phase * 2.0)
)
```

| Example | Basis states with amplitude | What you hear |
| --- | --- | --- |
| Bell (2Q) | \|00⟩, \|11⟩ | 110.00 Hz + 146.83 Hz |
| GHZ (3Q) | \|000⟩, \|111⟩ | 110.00 Hz + 220.00 Hz (an octave) |
| Example IQP (4Q) | all 16 | a dense chord |

The mapping is an artistic design choice. It reflects which basis states carry amplitude, not a measure of entanglement.

<details>
<summary><b>End-to-end workflow diagram</b></summary>

```mermaid
flowchart TB
    subgraph Build["① Build Circuit"]
        V[Visual editor<br/>H · CNOT · CZ · …]
        Q[Code view<br/>OpenQASM 2.0]
        T[Example menu<br/>Bell · GHZ · IQP · …]
    end

    subgraph API["② API Layer"]
        R["POST /api/generate_audio"]
    end

    subgraph Quantum["③ Quantum Backend"]
        direction LR
        L[Local ideal<br/>simulator]
        I[IonQ simulator<br/>or QPU]
    end

    subgraph Pipeline["④ Audio Pipeline"]
        direction LR
        M[Simulate &<br/>measure shots]
        P[Probabilities &<br/>statevector]
        A[Map to pitch,<br/>phase, amplitude]
    end

    subgraph Output["⑤ Browser Output"]
        direction LR
        W[Play / download<br/>WAV]
        S[Waveform &<br/>spectrum]
        N[Analysis &<br/>session log]
    end

    T --> V
    T --> Q
    V --> R
    Q --> R
    R --> L
    R --> I
    L --> M
    I --> M
    M --> P --> A --> W
    A --> S
    A --> N
```

</details>

## Settings

| Setting | Range |
| --- | --- |
| Visual editor qubits | 2–10 (larger circuits: use the code view) |
| Duration | 0.5–60 s |
| Sample rate | 22,050 / 44,100 / 48,000 / 96,000 Hz |
| Shots | 128–8,192 |
| Backend | Local Ideal Simulator (default) · IonQ Simulator · IonQ QPU |

IonQ backends need `IONQ_API_KEY`. Without it, the app falls back to the local simulator and logs a warning.

## Quick start

```bash
npm install && npm run dev          # UI only, http://localhost:3000
npx vercel dev                      # UI + Python API (needed to generate audio)
```

Command-line rendering:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt && pip install -e .
python musiq_run.py -c circuits/example_iqp_4q.qasm -o output.wav
```

Set `IONQ_API_KEY` in `.env` (local) or in the Vercel project settings (production).

## Known limitations

- The audio comes from the ideal statevector, so **shots** and **IonQ runs** don't change the sound yet; IonQ counts only feed the analysis data.
- **Measurement gates** are removed before simulation and don't affect the sound.
- The relative **phase** between basis states is barely audible (it only shifts where each sine wave starts).
- The input ranges above are form limits; the API doesn't validate them, and durations shorter than 0.3 s fail.
- There is no automated test suite yet.

Details and measurements are in the [write-up on DEV](https://dev.to/doraking/musiq-what-a-quantum-circuit-sounds-like-and-what-it-doesnt-yet-4b24).

## Project layout

```text
app/          Next.js UI                    api/          Vercel Python serverless functions
lib/          UI types and template helpers  musiq/        Quantum + audio core (Python)
circuits/     Reference QASM templates       public/       Bundled web templates, logo
musiq_run.py  CLI                            musiq_gui.py  Desktop GUI
```

## API

| Endpoint | Purpose |
| --- | --- |
| `POST /api/templates` | List / read QASM templates |
| `POST /api/circuit` | Import / export visual circuits as QASM |
| `POST /api/generate_audio` | Simulate → audio + analysis (base64 WAV) |
| `GET /health` | Health check |

Reference circuits live in `circuits/`; `npm run build` copies them to `public/circuit-templates/` (or run `node scripts/sync-circuit-templates.mjs`). The web menu lists the circuits the visual editor can draw (10 qubits or fewer; Quantum Walk circuits are code-view only).

<details>
<summary><b>Troubleshooting</b></summary>

| Issue | Fix |
| --- | --- |
| Template 404 | `node scripts/sync-circuit-templates.mjs && npm run dev` |
| IonQ falls back to local | Set `IONQ_API_KEY` in `.env` or Vercel |
| Visual editor disabled | The editor supports ≤10 qubits; use the code view for larger circuits |
| Audio fails in `npm run dev` | Use `npx vercel dev` or the Python CLI |

</details>

## License & Acknowledgments

MIT License.

Supported by the **Quantum Creative Challenge**. Thanks to [Beerantum](https://github.com/Beerantum), especially [Emmanuella Adams](https://github.com/Emmanuella-Adams), for creative support and feedback.
