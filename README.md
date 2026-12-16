<p align="center">
  <img src="./banner.svg" alt="Fernando Cortes — AI Systems Engineer & Technical Founder" width="100%" />
</p>

<p align="center">
  <a href="https://bloomverse.io"><img src="https://img.shields.io/badge/Bloomverse-0F172A?style=for-the-badge&logo=vercel&logoColor=38BDF8" alt="Bloomverse" /></a>
  <a href="https://studio.glytchenergy.com"><img src="https://img.shields.io/badge/GLYTCH%20Studio-0F172A?style=for-the-badge&logo=ffmpeg&logoColor=818CF8" alt="GLYTCH Studio" /></a>
  <a href="https://x.com/BloomOne"><img src="https://img.shields.io/badge/@BloomOne-0F172A?style=for-the-badge&logo=x&logoColor=white" alt="X @BloomOne" /></a>
  <a href="mailto:bloom1@bloomverse.io"><img src="https://img.shields.io/badge/bloom1@bloomverse.io-0F172A?style=for-the-badge&logo=gmail&logoColor=34D399" alt="Email" /></a>
</p>

### What I Build

I work terminal-first in **Python, TypeScript, C# (Unity 6), GLSL, and SQL** building autonomous AI systems, formal verification harnesses, calibrated LLM-as-a-Judge suites, and local ML/DSP/3D engines.

### Public Standalone Repositories (Open Review & Active Development)

| Repository | Stack | Highlights | Verification |
| :--- | :--- | :--- | :--- |
| [**`shaar`**](https://github.com/BloomOne/shaar) | TypeScript · React · WebGPU ONNX · DSP | 100% offline browser speech-recognition (`wav2vec2` 1.2 GB local WebGPU), YIN+DTW key-invariant singing pitch judge, on-the-fly TD-PSOLA singing synthesis across ~80K words, FSRS-6 spaced repetition | `65+` logic assertions + ~300 synthetic audio clips + headless Chrome E2E |
| [**`venom-scanner`**](https://github.com/BloomOne/venom-scanner) | Python · FastAPI · asyncio · React | 5-signal predictive Solana address-poisoning risk engine (robust cadence CV, async BFS graph crawler, pre-attack timestamped backtester) across `565` mainnet wallets | **`95/95`** `pytest` suite passing |
| [**`pocket-v3-compression-lab`**](https://github.com/BloomOne/pocket-v3-compression-lab) | Python · NumPy · GLSL · WebGL2 | Perceptual 3D compression & shader research harness: salience-weighted rate-distortion (`14–21%` byte savings), 14-op/px GLSL glint shader, anti-blur metric beating PSNR `46/54` vs `1/54`, honestly falsified SH9 ground hypothesis | **`17/17`** standalone `pytest` suite passing |

### Proprietary Commercial Platforms (Private Repositories)

- **Akasha / BR Autonomous 3D Game Factory** (`x.bloomverse.io` · `akasha.bloomverse.io`) — `8,492` solo commits (`~1.26M` first-party LOC across Unity C#, Python, JS/TS; `4,757` pytests + `786` JS tests); deterministic Node V8 multi-policy + diagonal CMA-ES fun/agency verifier, algebraic bidirectional edit lenses (`GetPut`/`PutGet`/`PutPut` + `<5 ms` AST sandbox) preventing agent reward-hacking, and a `19`-guard cross-runtime agent safety hook bridge.
- **GLYTCH Studio & Browser NLE** (`studio.glytchenergy.com`) — Solo-architected 32-engine live AI video/audio studio + multi-track browser editor (`20 MB` chunked binary uploads up to `500 MB`, `<1s` lossless FFmpeg trims, local `faster-whisper` captions, `100/100` HTTP 200 burst in `920 ms` at `58 MB` RAM), `4` human-calibrated LLM judge harnesses with synthetic negative controls, and a `936`-test CI pipeline with automatic Cloudflare Pages rollback.
- **USPTO Utility Patent Pending `19/458,137`** *(Filed Jan 23, 2026; priority to Provisional `63/748,581`)* — 20 claims covering real-time in-context multi-agent reweighting, QRNG entropy integration, and persistent synthetic identity.
