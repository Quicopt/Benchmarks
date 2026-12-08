# Gset — Maximum Cut

Max-Cut on the standard Gset graphs (Stanford). Objective = cut value. Solution certificates (the best bitstring per instance) are in [`../GSET/solutions/`](../GSET/solutions/); recompute and check them with [`../GSET/notebooks/verify_solutions.ipynb`](../GSET/notebooks/verify_solutions.ipynb).

**71/71 instances graded vs best-known** — median 100.0%, range 99.4–100.0% of best-known.

| instance | N | edges | w | cut | best-known | %_of_best | wall_time_s | hardware | solver |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| G1 | 800 | 19176 | +1 | 11624 | 11624 | 100.0 | 0.26 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G2 | 800 | 19176 | +1 | 11620 | 11620 | 100.0 | 0.23 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G3 | 800 | 19176 | +1 | 11622 | 11622 | 100.0 | 0.31 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G4 | 800 | 19176 | +1 | 11646 | 11646 | 100.0 | 0.24 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G5 | 800 | 19176 | +1 | 11631 | 11631 | 100.0 | 0.24 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G6 | 800 | 19176 | ±1 | 2178 | 2178 | 100.0 | 0.23 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G7 | 800 | 19176 | ±1 | 2006 | 2006 | 100.0 | 0.28 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G8 | 800 | 19176 | ±1 | 2005 | 2005 | 100.0 | 0.23 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G9 | 800 | 19176 | ±1 | 2054 | 2054 | 100.0 | 0.29 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G10 | 800 | 19176 | ±1 | 2000 | 2000 | 100.0 | 0.23 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G11 | 800 | 1600 | ±1 | 564 | 564 | 100.0 | 0.1 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G12 | 800 | 1600 | ±1 | 556 | 556 | 100.0 | 0.16 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G13 | 800 | 1600 | ±1 | 582 | 582 | 100.0 | 0.16 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G14 | 800 | 4694 | +1 | 3061 | 3064 | 99.9 | 0.29 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G15 | 800 | 4661 | +1 | 3050 | 3050 | 100.0 | 0.27 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G16 | 800 | 4672 | +1 | 3048 | 3052 | 99.87 | 0.37 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G17 | 800 | 4667 | +1 | 3041 | 3047 | 99.8 | 0.29 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G18 | 800 | 4694 | ±1 | 992 | 992 | 100.0 | 0.16 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G19 | 800 | 4661 | ±1 | 906 | 906 | 100.0 | 0.16 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G20 | 800 | 4672 | ±1 | 941 | 941 | 100.0 | 0.15 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G21 | 800 | 4667 | ±1 | 931 | 931 | 100.0 | 0.23 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G22 | 2000 | 19990 | +1 | 13358 | 13359 | 99.99 | 1.06 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G23 | 2000 | 19990 | +1 | 13341 | 13344 | 99.98 | 0.82 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G24 | 2000 | 19990 | +1 | 13336 | 13337 | 99.99 | 0.69 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G25 | 2000 | 19990 | +1 | 13338 | 13340 | 99.99 | 0.98 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G26 | 2000 | 19990 | +1 | 13328 | 13328 | 100.0 | 0.48 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G27 | 2000 | 19990 | ±1 | 3341 | 3341 | 100.0 | 0.43 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G28 | 2000 | 19990 | ±1 | 3297 | 3298 | 99.97 | 0.87 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G29 | 2000 | 19990 | ±1 | 3405 | 3405 | 100.0 | 0.87 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G30 | 2000 | 19990 | ±1 | 3412 | 3413 | 99.97 | 0.7 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G31 | 2000 | 19990 | ±1 | 3307 | 3310 | 99.91 | 1.34 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G32 | 2000 | 4000 | ±1 | 1410 | 1410 | 100.0 | 0.27 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G33 | 2000 | 4000 | ±1 | 1382 | 1382 | 100.0 | 0.27 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G34 | 2000 | 4000 | ±1 | 1384 | 1384 | 100.0 | 0.31 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G35 | 2000 | 11778 | +1 | 7666 | 7687 | 99.73 | 0.65 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G36 | 2000 | 11766 | +1 | 7657 | 7680 | 99.7 | 0.68 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G37 | 2000 | 11785 | +1 | 7669 | 7691 | 99.71 | 0.66 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G38 | 2000 | 11779 | +1 | 7663 | 7688 | 99.67 | 0.69 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G39 | 2000 | 11778 | ±1 | 2399 | 2408 | 99.63 | 0.57 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G40 | 2000 | 11766 | ±1 | 2395 | 2400 | 99.79 | 0.68 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G41 | 2000 | 11785 | ±1 | 2403 | 2405 | 99.92 | 0.73 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G42 | 2000 | 11779 | ±1 | 2473 | 2481 | 99.68 | 0.52 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G43 | 1000 | 9990 | +1 | 6660 | 6660 | 100.0 | 0.2 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G44 | 1000 | 9990 | +1 | 6650 | 6650 | 100.0 | 0.2 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G45 | 1000 | 9990 | +1 | 6654 | 6654 | 100.0 | 0.2 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G46 | 1000 | 9990 | +1 | 6649 | 6649 | 100.0 | 0.21 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G47 | 1000 | 9990 | +1 | 6657 | 6657 | 100.0 | 0.39 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G48 | 3000 | 6000 | +1 | 6000 | 6000 | 100.0 | 0.23 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G49 | 3000 | 6000 | +1 | 6000 | 6000 | 100.0 | 0.27 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G50 | 3000 | 6000 | +1 | 5880 | 5880 | 100.0 | 0.31 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G51 | 1000 | 5909 | +1 | 3845 | 3848 | 99.92 | 0.34 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G52 | 1000 | 5916 | +1 | 3845 | 3851 | 99.84 | 0.36 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G53 | 1000 | 5914 | +1 | 3844 | 3850 | 99.84 | 0.34 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G54 | 1000 | 5916 | +1 | 3847 | 3852 | 99.87 | 0.35 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G55 | 5000 | 12498 | +1 | 10282 | 10299 | 99.83 | 1.36 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G56 | 5000 | 12498 | ±1 | 4002 | 4017 | 99.63 | 1.26 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G57 | 5000 | 10000 | ±1 | 3492 | 3494 | 99.94 | 1.02 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G58 | 5000 | 29570 | +1 | 19216 | 19293 | 99.6 | 1.6 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G59 | 5000 | 29570 | ±1 | 6048 | 6087 | 99.36 | 1.55 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G60 | 7000 | 17148 | +1 | 14166 | 14190 | 99.83 | 1.68 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G61 | 7000 | 17148 | ±1 | 5769 | 5798 | 99.5 | 1.64 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G62 | 7000 | 14000 | ±1 | 4870 | 4872 | 99.96 | 1.56 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G63 | 7000 | 41459 | +1 | 26939 | 27047 | 99.6 | 2.08 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G64 | 7000 | 41459 | ±1 | 8699 | 8751 | 99.41 | 2.17 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G65 | 8000 | 16000 | ±1 | 5562 | 5562 | 100.0 | 1.37 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G66 | 9000 | 18000 | ±1 | 6364 | 6364 | 100.0 | 1.48 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G67 | 10000 | 20000 | ±1 | 6950 | 6950 | 100.0 | 1.75 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G70 | 10000 | 9999 | +1 | 9558 | 9595 | 99.61 | 2.34 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G72 | 10000 | 20000 | ±1 | 7008 | 7008 | 100.0 | 1.81 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G77 | 14000 | 28000 | ±1 | 9938 | 9940 | 99.98 | 2.81 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |
| G81 | 20000 | 40000 | ±1 | 14060 | 14060 | 100.0 | 3.74 | NVIDIA A100 80GB + AMD EPYC (CPU) | Quicopt v0.3 |

---

<sub>Generated from [`../data/`](../data/) by [`../render.py`](../render.py). Reference values are third-party attributions, not Quicopt output.</sub>
