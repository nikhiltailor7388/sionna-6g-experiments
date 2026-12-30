
# Sionna 6G Experiments

Physical-layer (PHY) wireless communication simulations built with **NVIDIA Sionna 2.2.1** (`sionna.phy`) and **PyTorch** on [Google Colab](https://colab.research.google.com/drive/1hkDuh8hU7VsrOK_zb6QFiK9AWtmik02E).

![Simulation Plot Preview](Screenshot%202026-12-30%20185015.png)

## Repository Contents

| File | Description |
| :--- | :--- |
| `Sionna_PHY_AWGN_Test.ipynb` | Environment verification, single-point QPSK AWGN check, BER vs. Eb/N0 curve, and QPSK vs. 16-QAM comparison |
| `Screenshot 2026-12-30 185015.png` | Plot preview captured from the Colab simulation runs |

## Key Experiments & Results

- **Runtime & Stack:** Verified `sionna 2.2.1` and `torch 2.14.1+cpu` on Google Colab (`GPU available: False`).
- **QPSK over AWGN (Baseline Check):** Evaluated on 1,000 bits at Eb/N0 = 5 dB, achieving **BER = `0.0060`**.
- **BER vs. Eb/N0 (0–12 dB):** Evaluated on 100,000 bits using log-scale plotting; error rate decreases monotonically with SNR (zero-error points at high SNR are omitted on the logarithmic axis).
- **Modulation Trade-off (QPSK vs. 16-QAM, 0–14 dB):** Demonstrated the spectral efficiency vs. noise-resilience trade-off—16-QAM carries more bits per symbol but requires higher Eb/N0 to match QPSK BER.

## Quickstart

1. Open `Sionna_PHY_AWGN_Test.ipynb` in [Google Colab](https://colab.research.google.com/drive/1hkDuh8hU7VsrOK_zb6QFiK9AWtmik02E).
2. Install Sionna and restart the runtime if prompted:
   ```bash
   pip install sionna
