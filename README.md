<p align="center">
  <a href="https://dhayanithi-svaromance.github.io/">
    <img src="assets/banner.svg" alt="Dhayanithi A · தயாநிதி ஆ — Audio AI & Indian Music Technology" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://dhayanithi-svaromance.github.io/"><strong>Portfolio</strong></a> &nbsp;·&nbsp;
  <a href="https://dhayanithi-svaromance.github.io/cv/"><strong>CV</strong></a> &nbsp;·&nbsp;
  <a href="https://dhayanithi-svaromance.github.io/voxsolo/"><strong>Hear VoxSolo Demo</strong></a> &nbsp;·&nbsp;
  <a href="https://dhayanithi-svaromance.github.io/play/"><strong>Play Swara Fretboard</strong></a> &nbsp;·&nbsp;
  <a href="https://pypi.org/project/voxsolo/"><strong>PyPI</strong></a> &nbsp;·&nbsp;
  <a href="https://huggingface.co/dhayanithi-svaromance"><strong>Hugging Face</strong></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/dhayanithi-svaromance/"><strong>LinkedIn</strong></a>
</p>

---

Trained in Artificial Intelligence and Machine Learning (`B.Tech AIML`, Bannari Amman Institute of Technology, `2022–2026`), I work at the intersection of **Audio AI** and **Indian Music Technology**.

- **By day:** AI Audio Engineer on the **Core AI Team** behind [*Melody Masters*](https://dhayanithi-svaromance.github.io/projects/) at **Pitch Innovations** (`2026–Present`), working on pitch-aware audio modeling and expressive instrumental transformations.
- **In research:** Formerly Junior Research Assistant at BIT's **Computational Epigraphy and Music Technology Lab** (`2023–2026`, Advisor: Prof. Dr. V. T. Balamurugan), building computational tools for **24-shruti Tamil Pann–Carnatic Raga analysis**, **Music Emotion Recognition (MER)**, and **Thiruppugazh – *Thathakaram* rhythmic alignment**.
- **Outside code:** Practicing **Carnatic vocal** and **Thanjavur Veena**, exploring microtonal comparisons between Tamil *Pann* systems and world music traditions.

---

### Visual Research & Signal Diagnostics

<table>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/dhayanithi-svaromance/RMVPE-Register-Research">
        <img src="assets/methods_dt3_tail_overlay.png" alt="RMVPE high-register flute F0 fix vs stock RMVPE" />
      </a>
      <br />
      <strong><a href="https://github.com/dhayanithi-svaromance/RMVPE-Register-Research">RMVPE 1040 Hz Cliff Fix</a></strong>
      <br />
      <sub>Multi-rate resampling + 48 kHz <code>hybrid[rmvpe+pyin]</code> fixing octave drops above C6</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/dhayanithi-svaromance/Pann-Raga">
        <img src="assets/benchmark_v3_0.png" alt="Pann-Raga v3.0 10-Pann LOSO confusion matrix" />
      </a>
      <br />
      <strong><a href="https://github.com/dhayanithi-svaromance/Pann-Raga">Pann–Raga Similarity Engine</a></strong>
      <br />
      <sub>LOSO benchmark (98 tracks / 10 Panns): <strong>45.92% Top-1</strong>, <strong>68.37% Top-3</strong>, 3.2× margin</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/dhayanithi-svaromance/Carnatic-Pitch-Tracking">
        <img src="assets/Raga_MMG_Aroh_Avaroh_Gamaka_analysis.png" alt="Carnatic Pitch and Gamaka F0 tracking curve" />
      </a>
      <br />
      <strong><a href="https://github.com/dhayanithi-svaromance/Carnatic-Pitch-Tracking">Shruti &amp; Gamaka Tracking</a></strong>
      <br />
      <sub>Circular <em>Sa</em>/<em>Pa</em> density + <code>pYIN</code> (<code>hop=256</code>): 99.2% RPA (&le;50c) on synthetic benchmark</sub>
    </td>
  </tr>
</table>

> **Interactive Demos:** Listen to bit-identical overlap-muted speaker stems rendered directly by [**VoxSolo**](https://dhayanithi-svaromance.github.io/voxsolo/) (*His Girl Friday*, 1940), or test your ear on the [**Thanjavur Swara Fretboard & Ear Puzzle**](https://dhayanithi-svaromance.github.io/play/).

---

### Open-Source Repositories

| Repository | What It Does | Links |
|---|---|---|
| [**voxsolo**](https://github.com/dhayanithi-svaromance/voxsolo) | Diarizes speech (`pyannote`) and copies one target speaker **bit-identically** while silencing overlaps via exact sweep-line intervals; exports EDL/SRT/Audacity markers and an interactive HTML review player. | [GitHub](https://github.com/dhayanithi-svaromance/voxsolo) · [PyPI](https://pypi.org/project/voxsolo/) · [Live Demo](https://dhayanithi-svaromance.github.io/voxsolo/) |
| [**Pann-Raga**](https://github.com/dhayanithi-svaromance/Pann-Raga) | Three-layer Tamil Pann &amp; Carnatic Raga engine (`Scale` + `Grammar` + `Ornament`) using 5-limit Just Intonation, steadiness-weighted tonic scoring, and 2–12 Hz *gamaka* features. | [GitHub](https://github.com/dhayanithi-svaromance/Pann-Raga) |
| [**RMVPE-Register-Research**](https://github.com/dhayanithi-svaromance/RMVPE-Register-Research) | Diagnosed RMVPE's 0% high-register cliff (1045–1998 Hz) and octave 1–2 drops; shipped `soxr_vhq` multi-rate patches, 48 kHz `hybrid[rmvpe+pyin]`, and a RefineGAN rest fix. | [GitHub](https://github.com/dhayanithi-svaromance/RMVPE-Register-Research) · [Fork](https://github.com/dhayanithi-svaromance/Applio) |
| [**Carnatic-Pitch-Tracking**](https://github.com/dhayanithi-svaromance/Carnatic-Pitch-Tracking) | Tonic-aware <i>f</i><sub>0</sub> extraction (`librosa.pyin`), circular Shruti estimation, and swarasthanam mapping that leaves continuous *gamakas* intact (−1.3c tonic error on synthetic *kampita*). | [GitHub](https://github.com/dhayanithi-svaromance/Carnatic-Pitch-Tracking) |
| [**Song-Metadata-Annotator-app**](https://github.com/dhayanithi-svaromance/Song-Metadata-Annotator-app) | Offline Flask + SQLite + WaveSurfer workbench built for non-technical music students &amp; researchers to tag ragam, thalam, pann, structural sections, motifs, and emotions with MD5-matched DB merging. | [GitHub](https://github.com/dhayanithi-svaromance/Song-Metadata-Annotator-app) |
| [**Tamil-Lyrics-Sync-Player**](https://github.com/dhayanithi-svaromance/Tamil-Lyrics-Sync-Player) | Pre-gates classical vocal tracks with `silero-vad` before Montreal Forced Aligner (+1.59 dB SNR, −31.2% phone-duration deviation on 25 s excerpt) for real-time lyric sync. | [GitHub](https://github.com/dhayanithi-svaromance/Tamil-Lyrics-Sync-Player) |

---

<details>
  <summary><strong>Talks, Skills, Music Practice &amp; Experimental Builds</strong> (click to expand)</summary>

#### Talks & Academic Service
- **ISMIR 2026 (Abu Dhabi, UAE)** — Conference Volunteer ([Official Volunteers Directory](https://ismir2026.ismir.net/about/ismir-2026-volunteers))
- **ADCx India 2025 (Bengaluru, India)** — Speaker, *Source Separation for Indian Art Music*
- **HST Indian Music Workshop 2025 (Hyderabad, India)** — Presenter, *Gamaka Tracker Model for Carnatic Music*
- **IEEE / WIMAGA (ICASSP 2025 Context, Hyderabad, India)** — Participation &amp; presentation in Indian Art Music &amp; MIR

#### Research Domains & Stack
- **Pitch & Microtonal MIR:** Pitch tracking & musical relations mapping, **24-shruti *Pann*** microtonal comparisons with world music, **Thiruppugazh – *Thathakaram*** rhythmic &amp; beat alignment.
- **Audio AI & Speech:** Music Emotion Recognition (MER), spectrogram pattern analysis, ML / Deep Learning + foundational DSP, machine translation for Indian &amp; world languages, AI dubbing (`Orial-Labs-Dubbing` WIP: Demucs + Whisper + NLLB + XTTS-v2), and zero-shot voice conversion (`Seed-VC` wrapper / `Applio`).
- **Tools:** `Python` · `PyTorch` · `Librosa` · `Praat / Parselmouth` · `Pyannote` · `Whisper / Faster-Whisper` · `Silero VAD` · `MFA` · `FFmpeg` · `Flask` · `Streamlit` · `SQLite`

</details>
