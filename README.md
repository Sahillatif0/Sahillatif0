<a href="https://sahillatif.vercel.app/">
  <img src="assets/profile.svg" width="100%" alt="Sahil Latif — Applied AI and full-stack engineering, Karachi, Pakistan">
</a>

I'm a computer science student at **FAST-NUCES Karachi (Class of 2027)**. I like making things I can test close to home, from a timetable for my campus to speech recognition for Sindhi.

[Portfolio](https://sahillatif.vercel.app/) &nbsp;·&nbsp; [Hugging Face](https://huggingface.co/sahillatif0) &nbsp;·&nbsp; [LinkedIn](https://linkedin.com/in/sahil-latif) &nbsp;·&nbsp; [Email](mailto:sahillatif072@gmail.com)

## Selected work

### Sindhi speech recognition
**19.97% normalized WER** on all 980 Sindhi FLEURS test clips (FP16). Fine-tuned Whisper Medium with LoRA for Perso-Arabic Sindhi, then released CTranslate2 FP16 and a **738 MB INT8** CPU-friendly export. The INT8 export is separate from that benchmark result.

<a href="https://github.com/Sahillatif0/sindhi-asr">
  <img src="assets/sindhi-asr.webp" alt="Original local Sindhi ASR inference interface using the published CPU INT8 model" width="100%">
</a>

[Interactive demo](https://sindhi-asr-studio.vercel.app/) · [Training & evaluation](https://github.com/Sahillatif0/sindhi-asr) · [FP16 weights](https://huggingface.co/sahillatif0/whisper-medium-sindhi) · [INT8 weights](https://huggingface.co/sahillatif0/faster-whisper-medium-sindhi-int8) · [CT2 FP16](https://huggingface.co/sahillatif0/faster-whisper-medium-sindhi)

### Understood
A local-first codebase exploration and onboarding tool. Indexes Git revisions, connects answers to line-level source citations, and tracks rules across changes. Built with Next.js, FastAPI and PostgreSQL; keyword search works locally without sending code to a model provider.

<a href="https://github.com/Sahillatif0/understood">
  <img src="assets/understood.webp" alt="Understood local Watched Behaviors demo comparing sample booking rule revisions" width="100%">
</a>

[Source](https://github.com/Sahillatif0/understood) · [Try the local demo](https://github.com/Sahillatif0/understood/blob/main/docs/DEVELOPER_BETA.md) · [Tracked rules walkthrough](https://github.com/Sahillatif0/understood/blob/main/docs/WATCHED_BEHAVIORS.md)

### FAST Timetable
**32,000+ views in one week.** A campus timetable that converts hard-to-read PDF schedules into structured data and makes classes searchable by course, section, instructor and room. Previously loaded schedule data remains available offline.

<a href="https://github.com/Sahillatif0/Fast-Timetable">
  <img src="assets/fast-timetable.webp" alt="FAST Timetable desktop application displaying the searchable weekly class schedule" width="100%">
</a>

[Source](https://github.com/Sahillatif0/Fast-Timetable) · [Project walkthrough](https://sahillatif.vercel.app/#fast-timetable)

### More engineering work

- **[GenZCode](https://github.com/Sahillatif0/GenZCode)** — academic compiler with lexical analysis, AST generation, semantic checks, Python code generation and a browser IDE.
- **[Fyndo](https://github.com/Sahillatif0/Fyndo)** — QR-based lost-and-found mobile app; contributed [local retry queuing](https://github.com/Sahillatif0/Fyndo/blob/cfc6ab162053ca8370a667a0c4d1f3551a99583/utils/offlineQueue.ts#L25-L67) for item-status updates.
- **[DevDay '26 Portal](https://github.com/abdullahazharkhan/devday26-portal/pull/1)** — contributed registration and payment-status management to the event portal.

## Technical focus

| Area | Tools I work with |
| :--- | :--- |
| Applied AI | Python, PyTorch, Hugging Face Transformers, Whisper, LoRA, CTranslate2, LangGraph |
| Web & mobile | TypeScript, JavaScript, React, Next.js, React Native, Expo |
| Backend & data | Node.js, Express, FastAPI, PostgreSQL, MySQL, MongoDB, Firebase |
| Engineering | Git, Docker, C++, SQL, REST APIs, Mocha, Supertest, Jest, GitHub Actions |

## Education & experience

- **FAST-NUCES Karachi** · BS Computer Science · 3.72/4.00 CGPA · Dean's Honor List, six semesters.
- **10Pearls Shine** · MERN intern; Express APIs and automated tests; React and PostgreSQL contributions under review.
- **Teaching assistant** · Data Structures & Algorithms; Design & Analysis of Algorithms.
- **4 hackathon and coding podiums** · DevDay and SKYBER (1st place); Coder's Cup and PROCOM Web Forces (runner-up).

I'm open to early-career AI engineering and full-stack opportunities, and collaborations on open-source developer tools and low-resource speech technology.

[Explore my portfolio](https://sahillatif.vercel.app/)
