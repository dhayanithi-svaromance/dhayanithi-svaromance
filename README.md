### Dhayanithi A · தயாநிதி ஆ

**SVAROMANCE — Where Sound Meets Emotion.**

AI Audio Engineer at **Pitch Innovations** (built AI plugin *Melody Masters*) · ISMIR 2026 Volunteer · ADCx India 2025 Speaker

[Portfolio](https://dhayanithi-svaromance.github.io/) · [CV](https://dhayanithi-svaromance.github.io/cv/) · [Swara Game](https://dhayanithi-svaromance.github.io/play/) · [LinkedIn](https://www.linkedin.com/in/dhayanithi-svaromance/) · [PyPI](https://pypi.org/user/dhayanithi-svaromance/) · [Hugging Face](https://huggingface.co/dhayanithi-svaromance) · [dhayanithi.music28@gmail.com](mailto:dhayanithi.music28@gmail.com)

---

Inspired by the book *Ikigai* and Valerio Velardo (*Musikalkemist*), **SVAROMANCE** brings together three things I care deeply about: **music**, **Tamil language & culture**, and **AI / agentic audio engineering**. Instead of taking a routine IT path after completing my B.Tech AIML coursework, I chose Indian music and speech tech—shipping the AI plugin **Melody Masters** over a year at Pitch Innovations, and leading research teams at Bannari Amman Institute of Technology's **Computational Epigraphy and Music Technology Lab** (under **Prof. Dr. V. T. Balamurugan**) across **Pann–Raga mapping**, **emotion relationships between songs**, and **Thiruppugazh – *Thathakaram* rhythmic alignment**.

### Focus & Skills

- **AI Audio** — Neural F0 failure analysis & correction (RMVPE / pYIN / CREPE), speaker diarization & bit-exact stem isolation, neural voice conversion (RVC / Seed-VC), Silero VAD, forced alignment, and vocoder DSP fixes.
- **Agentic Audio Product Development** — Architecting multi-stage, automated audio pipelines and agent-assisted evaluation workflows that turn DSP/ML research into reliable CLIs, web tools, and DAW/NLE exports.
- **Indian Music Tech** — Computational Tamil Pann & Carnatic *raga* similarity (Scale, Grammar, Ornament), 5-limit Just Intonation modeling, circular Shruti (*Sa*) & *gamaka* tracking, and corpus annotation tools.
- **Leadership & Team Management** — Coordinating engineers, musicologists, and distributed annotators; scoping research prototypes into reproducible benchmarks, dataset schemas, and open-source PRs.

**Stack:** `Python` `PyTorch` `Librosa` `Praat / Parselmouth` `Pyannote` `Whisper` `FFmpeg` `Flask` `Streamlit` `SQLite`

---

### Core Research & Engineering

| Repository | Focus & Evidence | Links |
|---|---|---|
| **Pann-Raga** | Three-layer Tamil Pann & Carnatic *raga* similarity engine (JI scale, swara transitions/n-grams, 2–12 Hz *gamaka*). LOSO benchmark on 98 tracks / 10 Panns: **45.92% Top-1** (up from 31.63%), **68.37% Top-3**, **+3.2x** similarity margin. | [Repo](https://github.com/dhayanithi-svaromance/Pann-Raga) |
| **RMVPE-Register-Research** | Empirical diagnosis of RMVPE's **1040 Hz** octave cliff (0% stock accuracy 1045–1998 Hz, 402x subharmonic salience inversion), multi-rate correction patches, `hybrid[rmvpe+pyin]`, and RefineGAN rest fix. | [Repo](https://github.com/dhayanithi-svaromance/RMVPE-Register-Research) · [Fork](https://github.com/dhayanithi-svaromance/Applio) |
| **Carnatic-Pitch-Tracking** | `pYIN` (`hop=256`) pitch tracker, circular Shruti estimation with *Pa* validation, and *gamaka* visualization (**-1.3c** tonic error, **10.8–11.8c** RMSE on synthetic *kampita* benchmark). | [Repo](https://github.com/dhayanithi-svaromance/Carnatic-Pitch-Tracking) |
| **Song-Metadata-Annotator-app** | Offline Flask + SQLite + WaveSurfer corpus workbench for distributed musicology teams (multi-range *alapana*/*niraval*/*kalpanaswaram*/*sangathi*, motifs, emotions, MD5 inter-annotator merging). | [Repo](https://github.com/dhayanithi-svaromance/Song-Metadata-Annotator-app) |
| **VoxSolo** | Verbatim bit-identical speaker isolation CLI + NLE/DAW exports (EDL/SRT/Audacity) + interactive HTML review player. | [Repo](https://github.com/dhayanithi-svaromance/voxsolo) · [PyPI](https://pypi.org/project/voxsolo/) · [Demo](https://dhayanithi-svaromance.github.io/voxsolo/) |
| **Tamil-Lyrics-Sync-Player** | Silero VAD + Montreal Forced Aligner pipeline (+1.59 dB SNR, -31.2% phone-duration deviation) + synchronized lyric player. | [Repo](https://github.com/dhayanithi-svaromance/Tamil-Lyrics-Sync-Player) |

### Talks & Community

- **ISMIR 2026 (Abu Dhabi, UAE)** — Conference Volunteer ([Official Volunteers Directory](https://ismir2026.ismir.net/about/ismir-2026-volunteers))
- **ADCx India 2025** — Speaker, *Source Separation for Indian Art Music*
- **HST Indian Music Workshop 2025** — Presenter, *Gamaka Tracker Model for Carnatic Music*
