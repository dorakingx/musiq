# musiq — fact sheet for the DEV article (2026-12-15)

Context: built for the qollab creative program (Tomoya, chat 2026-12-15: "ハッカソンではないです。qollab creative programです", submission done, OK to publish).
README acknowledgment line says "Supported by the **Quantum Creative Challenge**" (README.md, License & Acknowledgments).

| Claim | Value | Source |
|---|---|---|
| Live app | https://musiquantum.vercel.app/ (HTTP 200, /health → {"ok": true, "service": "musiq"} on 2026-12-15) | README.md; curl |
| Repo | https://github.com/dorakingx/musiq (public) | README.md; gh repo view |
| License | MIT | README.md |
| Stack: UI | Next.js 14, React 18, TypeScript | package.json |
| Stack: API | Vercel Python serverless; generate_audio maxDuration 300 s | vercel.json, api/ |
| Stack: quantum | Qiskit (venv: 2.4.0), qiskit-ionq; web uses `qiskit.quantum_info.Statevector`, no qiskit-aer | requirements.txt, musiq/web/simulator_light.py |
| Visual editor qubits | 2–10 (MIN_QUBITS=2, MAX_QUBITS=10) | lib/types.ts:84-85 |
| Gates | H X Y Z T S CNOT CZ M | lib/types.ts:1 |
| Duration | 0.5–60 s | lib/types.ts:86-87 |
| Sample rates | 22050 / 44100 / 48000 / 96000 Hz | lib/types.ts:83 |
| Shots | 128–8192 | lib/types.ts:88-89 |
| Backends | Local Ideal Simulator (default), IonQ Simulator, IonQ QPU ("qpu.forte-1"); falls back to local with a warning if IONQ_API_KEY missing | musiq/utils/backends.py, musiq/web/ionq_runner.py |
| Web template catalog | only templates with ≤10 qubits are shown; repo has QASM up to 56 qubits (iqp_56q) | lib/circuitTemplates.ts:42-48, circuits/ |
| Pitch palette | 22 notes 110.00–880.00 Hz; index → note = NOTE_FREQUENCIES[idx % 22], octave shift for idx ≥ 44 | musiq/modules/generator.py:26-31, 306-311 |
| Voice per basis state | 0.7·sin(f) + 0.2·sin(2f) + 0.1·sin(3f), phase from statevector, 5 Hz vibrato depth 0.015, states with amp < 1e-3 skipped, 6 kHz low-pass | generator.py:104-158 |
| Bell (2Q) audio | |00⟩, |11⟩ → index 0, 3 → 110.00 Hz + 146.83 Hz | computed with generator |
| GHZ (3Q) audio | index 0, 7 → 110.00 Hz + 220.00 Hz | computed with generator |
| Run on 2026-12-15, local pipeline, 2 s, 44.1 kHz, 1024 shots | Bell centroid 142.62 Hz, spectral entropy 0.2528; GHZ centroid 190.81 Hz, 0.2485; Example IQP 4Q centroid 282.13 Hz, 0.4320; each 0.03–0.05 s | scratchpad run of musiq/web/pipeline.py |
| Live API, same Bell request | identical: centroid 142.6156 Hz, MI 0.0, score 0.2528 | curl POST /api/generate_audio |

## Gaps (go in the article)
1. **Mutual information is always 0 in the web app.** pipeline.py converts the probability array with `.tolist()`; `_compute_mutual_information` accepts only ndarray or dict, so a list returns 0.0. With the ndarray, Bell → 1.0 bit, GHZ → 1.0. Consequence: "quantum likelihood score" = spectral entropy × (MI + 1) reduces to spectral entropy. (musiq/web/pipeline.py:132-135, musiq/web/spectral_analysis.py:158-186)
2. **Audio comes only from the ideal statevector.** `map_quantum_to_audio` uses the statevector when given; shots and measurement outcomes do not change the sound (WAV identical for 128 vs 8192 shots, checked). (generator.py:76-87)
3. **IonQ backends do not change the sound either.** The statevector is computed locally; IonQ counts feed only the probability distribution for analysis and the outcome count. (pipeline.py:100-107)
4. No IonQ run is recorded in the repo (no job ids, no results). Don't claim a QPU run.
5. "quantum likelihood score" and "non-classical" are the project's own heuristic labels, not a test of anything quantum.
6. No automated test suite in the repo.
7. Statevector simulation is exponential in qubits; the web shows a warning for large circuits (LARGE_CIRCUIT_QUBIT_WARNING = 24).
8. README says IonQ all-to-all connectivity entangles "Soprano on q[0], Bass on q[7]" — no code assigns voices to qubits; leave out.

## Found during fact check (rounds 1–4, 2026-12-15)
9. MI and quantum_likelihood_score are only in the API JSON, not in the UI report (spectral_analysis.py:29-54).
10. Phase is nearly inaudible: Bell + vs − centroid 142.6156 vs 142.6131 Hz.
11. Measurement gates are stripped before simulation; mid-circuit M changes nothing (simulator_light.py:12-19).
12. IonQ ERROR/CANCELLED fails the whole request (500); no fallback except missing key. Poll loop has no timeout; Vercel maxDuration 300 s.
13. UI min/max aren't clamped for typed values; API doesn't validate. duration 0.2 s → ValueError (400); 0.3 s OK.
14. Header image images/quantum_circuit.png is from the earlier desktop circuit builder (initial commit), not the web app.
15. Pitch palette repeats for indices 22–43; indices ≥ 44 shift up to ×4 (max 3,520 Hz).
Final fact-check result: ISSUES: 0 (4th pass).
