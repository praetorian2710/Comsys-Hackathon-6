# COMSYS Hackathon-6: VoiceHack — Hack the Fake, Save the Real

Official repository for the datasets and benchmark associated with the COMSYS Hackathon-6 organized under ICDEC 2025.

## Overview

Recent advances in speech synthesis and voice cloning technologies have made synthetic audio increasingly difficult to distinguish from authentic human speech. To promote research in robust deepfake audio detection, COMSYS Hackathon-6 introduces three challenging tasks spanning authenticity verification, gender-aware deepfake analysis, and speaker attribution.

The benchmark consists of three curated datasets:

| Dataset | Task | Description |
|----------|---------|-------------|
| SoundSniff | Task A | Real vs Fake Audio Detection |
| GenderGlitch | Task B | Gender-Aware Deepfake Classification |
| MimicMap | Task C | Deepfake Subject Identification |

---

## Tasks

### Task A: SoundSniff
**Objective:** Detect whether an audio sample is real or synthetic.

Classes:
- Real-Clean
- Real-Distorted
- Fake-Clean
- Fake-Distorted

### Dataset Download
🔗 **Dataset Link:** [A](https://www.kaggle.com/competitions/deep-fake-comsys-hackathon-6-task-a)

---

### Task B: GenderGlitch
**Objective:** Perform gender-aware deepfake classification.

Classes:
- Male Real
- Male Fake
- Female Real
- Female Fake

### Dataset Download
🔗 **Dataset Link:** [B](https://www.kaggle.com/competitions/comsys-hackathon-6-task-b-2-0)

---

### Task C-I: MimicMap (Semi-Supervised Track)

**Objective:** Identify the speaker being impersonated using only 10% labeled training data.

### Dataset Download
🔗 **Dataset Link:** [C1](https://www.kaggle.com/competitions/comsys-hackathon-6-task-C-3-0-semi-supervised-10)

---

### Task C-II: MimicMap (Supervised Low-Parameter Track)

**Objective:** Speaker identification under parameter constraints.

### Dataset Download
🔗 **Dataset Link:** [C2](https://www.kaggle.com/competitions/comsys-hackathon-6-task-b-3-0-supervised)

---



## Dataset Statistics

| Dataset | Train Samples | Test Samples | Classes |
|----------|--------------|-------------|----------|
| SoundSniff | 47,300 | 20,300 | 4 |
| GenderGlitch | 14,400 | 3,600 | 4 |
| MimicMap | 3,008 Real | 14,080 Fake | 32 |

---

## Evaluation Metric

All tasks are evaluated using the **F1 Score**.



---

## Citation

If you use this benchmark, please cite:

```bibtex
@inproceedings{aich2027voicehack,
  title={COMSYS Hackathon-6: VoiceHack Hack the Fake, Save the Real},
  author={Aich, Utathya and Gayen, Soumyajit and Banerjee, Jotiraditya and Mallick, Kushaj and Mollah, Ayatullah Faruk and Sarkar, Ram},
  booktitle={Proceedings of International Conference on Data, Electronics and Computing (ICDEC 2025)},
  year={2027},
  publisher={Springer}
}
```

---

## Organizers

- Utathya Aich
- Soumyajit Gayen
- Jotiraditya Banerjee
- Kushaj Mallick
- Ayatullah Faruk Mollah
- Ram Sarkar

---


## License

The datasets are provided solely for academic and research purposes. Commercial use is prohibited without prior permission from the organizers.
