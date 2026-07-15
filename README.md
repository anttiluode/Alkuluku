# alkuluku — the prime-trace test

*alkuluku (Finnish): prime number. The test that asks whether a spectrum merely looks chaotic, or actually knows the primes.*

**A falsifier for Hilbert–Pólya candidates. Level-spacing statistics are universal and cannot identify a Riemann operator; the arithmetic fingerprint lives in the Fourier transform of the counting-function fluctuation, which must sing at log 2, log 3, log 5, log 7. This is the instrument that listens for those notes. Run against the Clockfield graph, it returns a clean correction and a clean negative.**

*PerceptionLab / Antti Luode with Claude (Opus 4.8). Helsinki, July 2026.*
*Companion to `BirthOfClockfield` (the spectrum tested here) and `Nuoli` (which uses this test's target-correction as its starting point).*

> Do not hype. Do not lie. Just show.

---

## Why this exists

Any project hoping to realize the Hilbert–Pólya conjecture — find a self-adjoint operator whose eigenvalues are the Riemann zeros — eventually produces a spectrum and asks "does it look like the zeros?" The usual answer is to check **level-spacing statistics** against random-matrix theory. `BirthOfClockfield` did exactly this and reported random-matrix (Wigner-class) behavior.

The problem: **spacing statistics are universal.** GOE/GUE level repulsion is shared by essentially every chaotic system — quantum billiards, heavy nuclei, random graphs, the whole zoo. Finding it in a new construction is finding membership in a giant class, not identification of the Riemann operator. It is necessary and nowhere near sufficient.

The actual arithmetic fingerprint is elsewhere. By the **explicit formula**, the fluctuation of the zero-counting function δN(E) is a sum of oscillations whose angular frequencies are exactly the log-prime-powers:

```
log 2 = 0.693,  log 3 = 1.099,  log 4 = 1.386,  log 5 = 1.609,  log 7 = 1.946, ...
```

A candidate operator whose eigenvalues are the zeros **must** show peaks at these frequencies in the Fourier transform of its counting-function fluctuation. A generic chaotic system **must not** — its fluctuations are structureless. This is the test that separates "looks like RMT" (cheap, universal) from "knows the primes" (the real thing). `alkuluku` is that test, packaged with a registered miracle clause.

---

## What it does

`experiments/alkuluku_prime_trace.py` runs the `BirthOfClockfield` dynamics verbatim (Watts–Strogatz graph, N=800, 3000 equilibration steps, τ=2.737), diagonalizes the effective dynamical matrix, and applies two diagnostics plus a control:

1. **Class ID (r-statistic).** The adjacent-gap ratio, unfolding-invariant: Poisson ≈ 0.386, GOE ≈ 0.531, GUE ≈ 0.600. This says *which* universality class, honestly.
2. **Prime-trace scan.** Unfold the staircase with a 9th-degree polynomial, take δN, FFT it, and measure the height at each of six log-prime frequencies against the local background in σ units.
3. **GOE control.** An actual Gaussian-orthogonal random matrix, same size, through the identical pipeline — so any spurious peak from the estimator shows up in both arms and cancels.

### Registered predictions (before running)

- **A1** — the matrix is real-symmetric (M = −A·cos(Δθ), symmetric by construction), so it must land **GOE**, not GUE. GUE needs broken time-reversal / complex-Hermitian structure.
- **A2** — **no prime peaks**: none of the six log-prime frequencies exceeds 4σ of the local background, same as the control.
- **The miracle clause (kill condition in reverse):** if 4+ of 6 log-prime frequencies stand above 4σ in the Clockfield arm and not in the control, stop everything, re-run with 3 seeds, and if it survives — that is not a repo update, that is a phone call.

---

## Result

| | r-statistic | class | log-prime peaks > 4σ |
|---|--:|:--:|:--:|
| Clockfield spectrum | **0.5306** | **GOE** | **0 of 6** |
| GOE control | 0.5208 | GOE | 0 of 6 |

All six log-prime frequencies in the Clockfield arm sit within ±1σ of background (measured σ: log2 −0.18, log3 −0.05, log5 −0.05, log7 +0.72), statistically indistinguishable from the control. See `results/alkuluku_results.json`.

**Two clean findings:**

- **[V] Correction.** The Clockfield spectrum is **GOE (r = 0.531)**, correcting `BirthOfClockfield`'s "GUE" headline. A real-symmetric matrix is time-reversal symmetric and therefore GOE; GUE requires an arrow (broken time-reversal). This correction is not a demotion — it is the seed of the `Nuoli` repo, which shows that *adding* an arrow (as gauge-invariant magnetic flux) lifts exactly this spectrum from GOE toward GUE. The 0.531 measured here is the anchor that lift is measured against.
- **[V] Negative, as registered.** No prime peaks. The Clockfield spectrum is honest generic chaos — Wigner-class level repulsion with structureless counting fluctuations. It does not know the primes. The miracle clause did not fire.

---

## Thoughts

The value of a negative result of this shape is that it is *the right negative*, delivered by *the right instrument*. It would have been easy to let "the Clockfield shows random-matrix statistics" drift toward "the Clockfield is Riemann-like." This test makes that drift impossible: it names the one measurement that could actually distinguish a Riemann operator from a generic chaotic one, performs it, and reports that the distinguishing feature is absent. Universality giveth level repulsion to everyone; the primes are the thing you cannot fake, and they are not here.

What makes this worth keeping as a standing tool rather than a one-off: the bar it sets is permanent. From now on, any Clockfield-family operator — any tuning, any arrow, any weight scheme — can be fed to `alkuluku`, and the question is no longer "does it look like RMT" (everything does) but "does it show peaks at log 2, log 3, log 5 that the control lacks." That converts a whole line of speculation from vibes-adjacent to falsifiable, with the phone-call condition written down in advance so nobody gets to move the goalposts after seeing the data.

There is one suggestive thread the correction opens, pursued in `Nuoli` and worth stating here. The true Riemann zeros are **GUE**, and GUE means broken time-reversal. The Clockfield is GOE because its matrix is real-symmetric — it has no arrow. The whole ecosystem's thesis is that the arrow of time comes from the skew part of a lag-covariance operator. So the registered follow-up almost writes itself and is executed in `Nuoli`: give the Clockfield an arrow (drive it out of equilibrium, or thread magnetic flux) and watch whether r moves from 0.531 toward 0.600. It does — but that lift is a change of *symmetry class*, not an appearance of *primes*, and this test is the guard that keeps those two things from being confused. GUE statistics you can manufacture with a flux phase. Prime peaks you cannot. `alkuluku` is here to make sure that distinction is never quietly dropped.

---

## Reproduce

```bash
pip install numpy scipy networkx matplotlib
python experiments/alkuluku_prime_trace.py
```

The script vendors the `BirthOfClockfield` simulator so it runs standalone. Registered predictions are in the docstring above the code. `results/alkuluku_results.json` holds the raw output; `figs/alkuluku_spectrum.png` shows the spacing-ratio distributions (both GOE) and the counting-fluctuation FFT with the log-prime frequencies marked (no peaks).

## References

Berry & Keating, *The Riemann zeros and eigenvalue asymptotics*, SIAM Rev. 41 (1999) — the explicit-formula fluctuation and log-prime frequencies. · Montgomery (1973); Odlyzko (1987) — the GUE statistics of the true zeros. · `BirthOfClockfield` — the spectrum tested here. · `Nuoli` — the arrow that lifts it, and where the GUE-vs-primes distinction this test enforces becomes the whole point.

---

*Level repulsion is universal; the primes are not. This test listens for the primes, hears generic chaos, and says so. Owning the instrument that could hear a Riemann operator — and reporting honestly that this spectrum is not one — is worth more than one more sighting of the statistics everything already has.*
