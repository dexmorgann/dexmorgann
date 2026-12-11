# Hi, I'm Thiago 👋

🇧🇷 [Versão em português](https://github.com/dexmorgann/dexmorgann/blob/main/README.pt-BR.md)

**AI automation · code-driven video production · AI agent teams applied to content and business**

I build working systems by directing AI agents (Claude Code, Codex, Gemini):
I design the process, write the rules, test, fix and ship. Today that has become a video factory
and a set of automations that produce and publish content every day across 4 pages, with almost no manual work.

I own two cleaning companies in the Seattle area, whose websites I built, and I'm studying
**AI & Digital Automation Technology at UniFECAF** (Brazil).
Portuguese (native) and English. Open to remote work in AI and automation.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Thiago_Nascimento-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/thiago-nascimento-88608a443/)

![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat&logo=anthropic&logoColor=white)
![Codex](https://img.shields.io/badge/Codex-412991?style=flat&logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat&logo=googlegemini&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat&logo=ffmpeg&logoColor=white)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs-000000?style=flat&logo=elevenlabs&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![HubSpot](https://img.shields.io/badge/HubSpot-FF7A59?style=flat&logo=hubspot&logoColor=white)

---

## 🎬 AI narrated video factory

📂 **Code:** [dexmorgann/fabrica-de-videos-ia](https://github.com/dexmorgann/fabrica-de-videos-ia) · automatically tested on every push

[![Video factory demo](https://github.com/dexmorgann/fabrica-de-videos-ia/raw/main/docs/demo.gif)](https://github.com/dexmorgann/fabrica-de-videos-ia)

A kit that turns a script into a finished video (mp4), with no video editor. The agent reads a playbook (skill),
generates the narration with a timestamp for every word, builds the scenes as animated HTML and renders them.
Every element appears on screen on the exact word where it is spoken. The videos are made for the Brazilian market,
so the on-screen text is in Portuguese.

**10 formats**, for Reels, Shorts, TikTok (9:16) and YouTube (16:9):

| Format | What it does |
|---|---|
| `iceberg-narrado` | Long-form iceberg documentary: water background that darkens with each layer, layer cards, labels (fact, legend, unconfirmed), real archival footage |
| `dossie-narrado` | News explained as a dossier: stacked photos, name tags, giant date, documents, real quotes with the original audio |
| `mapa-narrado` | A camera that flies over the map without cuts, countries light up, pins, routes and counters |
| `ranking-narrado` | Countdown with a big highlight, a number that counts up and a photo |
| `linha-do-tempo` | A date that rolls year by year, a cursor on a track, a card for each milestone |
| `comparacao-narrada` | A versus B with a scoreboard, one round per criterion, the winner lights up |
| `desafio-narrado` | Quiz, riddle and "spot the odd one out" with a timer and a reveal |
| `colagem-narrada` | Photos dropping in as polaroids, cut-outs and stickers in sync with the narration |
| `personagem-narrado` | An original character that lip-syncs to the voice, blinks and reacts |
| `canal-youtube` | Topic picking from what went viral on other channels, title + thumbnail, description with chapters and sources, retention analysis |

**Technical highlights**
- ElevenLabs narration aligned word by word, with a free fallback voice when there is no API key.
- Editing rules are code: the engine rejects a script that exceeds the limit of creative transitions or static noise.
- Short test segments before the full render, so a 13-minute video is never rendered for nothing.
- CI on GitHub Actions: every push builds all 8 examples and renders a real mp4.

### 🧊 Iceberg / web documentary (in production: pilot episode)

18 to 35-minute documentaries about the Brazilian internet, with real archival media and narration in my own voice.
For it I built the "tape" layout engine (tilted polaroids, red strike-throughs, stamps, blurred background
for 4:3 footage), based on a study of 5 reference channels, plus my own voice chain in REAPER.
The pacing changes automatically by layer: light and fast at the top, slow and documentary-like at the bottom.

![Opening of layer 1 of the iceberg pilot](docs/iceberg-camada-1.gif)

*Opening of layer 1 in the pilot (the GIF has no sound): the screen switches off like a CRT TV, the layer card comes in with the name of the channel's original track, the topic title types itself over VHS static, and then the real footage from the era starts. Archival screens and footage belong to their respective owners.*

## 🏛️ Politicagem Real: a fully automated politics channel

[@politicagemreal](https://www.instagram.com/politicagemreal/) on Instagram, YouTube and TikTok.
Brazilian politics without taking sides: what was said versus what is fact, with real video and sources, every day at 1 PM.

- **End-to-end AI pipeline:** topic, script, source checking, scenes, render, thumbnail, caption and publishing.
- **Custom format** (`dossie-narrado`): opens with the real quote, tells the story in order and closes asking for the viewer's opinion.
- **Web app** (single HTML file) covering 9 major episodes of Brazilian politics, from 1822 to 2016.
- **Sources page** in the bio link, updated with every video, for anyone who wants to check.

## 🤖 AI agent team on OpenBot

The Politicagem Real operation runs on a team of agents on OpenBot, with a lead agent coordinating the others.
I deliver ready-made work packages for the team to execute on its own:

- the format skill (playbook + render engine) for the team to install and use;
- the operating brief: one video a day, format rules, what never to do, when to stop and alert me;
- the video of the day with thumbnail, caption, first comment and the list of sources;
- the channel profile (name, bio, link).

## 📱 Three more fully automated pages

Besides Politicagem Real, I run three more Instagram pages, each in a different niche, all produced
and published by AI automation: topic, script, video, caption and posting.

| Page | Niche | How it works |
|---|---|---|
| [**Manual de Mãe**](https://www.instagram.com/manualldemae/) | Practical parenting for first-time moms | Reels with checklists and guilt-free tips; free checklist in the bio link ([manualdemae.app](https://manualdemae.app)) |
| [**Palavra Viva TV**](https://www.instagram.com/palavraviva.tv/) | Little-known Bible stories | Reels telling lesser-known passages of the Bible |
| [**Código Astral**](https://www.instagram.com/codigoastrall/) | Astrology and zodiac signs, "no fluff" | Fixed schedule: posts every day at noon and 6 PM, the week's sky on Sundays; 2027 guide for each sign in the bio link |

## 🌐 My companies' websites

| Company | What it is | What I built |
|---|---|---|
| [**TrueCare Cleaning**](https://truecare-cleaning.com) | Residential cleaning in Seattle and nearby cities (WA, USA) | Website with local pages for 10 cities, blog, sitemap and `llms.txt` for AI search engines; virtual assistant training and an apartment-community outreach campaign organized in HubSpot |
| [**Lumen Facility Services**](https://lumenfacilityservices.com) | Commercial cleaning in Seattle and the Puget Sound region (WA, USA) | Company website presenting its processes (hiring, training and quality assurance), services, industries served and quote requests |

## 🎓 Education

- **AI & Digital Automation Technology**, UniFECAF (in progress).
- **AI Animation short course**: a pipeline of animated videos produced by agents.

## 🧰 Everyday tools

Claude Code · Codex · Gemini / Antigravity · OpenBot · ElevenLabs · HyperFrames · FFmpeg · Python · Node.js ·
HTML/CSS · HubSpot · Lovable · REAPER · CapCut

---

📫 **Contact:** [LinkedIn](https://www.linkedin.com/in/thiago-nascimento-88608a443/)
