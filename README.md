# Olá, eu sou o Thiago 👋

**Automação com IA · produção de vídeo por código · times de agentes de IA aplicados a conteúdo e negócios**

Eu construo sistemas que funcionam dirigindo agentes de IA (Claude Code, Codex, Gemini):
desenho o processo, escrevo as regras, testo, corrijo e coloco pra rodar. Hoje isso virou uma fábrica de vídeos
e automações que produzem e publicam conteúdo todos os dias em 4 páginas, quase sem trabalho manual.

Sou dono de duas empresas de limpeza nos EUA, com sites feitos por mim, e estou cursando
**Tecnologia em Inteligência Artificial e Automação Digital na UniFECAF**.
Busco trabalho remoto em IA e automação, para empresas do Brasil ou de fora.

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

## 🎬 Fábrica de vídeos narrados com IA

📂 **Código:** [dexmorgann/fabrica-de-videos-ia](https://github.com/dexmorgann/fabrica-de-videos-ia) · testado automaticamente a cada envio

[![Demonstração da fábrica de vídeos](https://github.com/dexmorgann/fabrica-de-videos-ia/raw/main/docs/demo.gif)](https://github.com/dexmorgann/fabrica-de-videos-ia)

Um kit que transforma um roteiro em vídeo pronto (mp4), sem editor de vídeo. O agente lê um manual (skill),
gera a narração com o tempo de cada palavra, monta as cenas em HTML animado e renderiza. Cada peça entra
na tela na palavra exata em que é falada.

**10 formatos**, para Reels, Shorts, TikTok (9:16) e YouTube (16:9):

| Formato | O que faz |
|---|---|
| `iceberg-narrado` | Documentário longo de iceberg: fundo de água que escurece a cada camada, cartões de camada, selos (fato, lenda, não confirmado), mídia real de época |
| `dossie-narrado` | Notícia explicada como dossiê: fotos empilhadas, etiquetas, data gigante, documento, fala real com o som original |
| `mapa-narrado` | Câmera que voa pelo mapa sem cortar, países acendem, alfinetes, rotas e contadores |
| `ranking-narrado` | Contagem regressiva com destaque, número que sobe e foto |
| `linha-do-tempo` | Data que rola de ano em ano, cursor num trilho, cartão por marco |
| `comparacao-narrada` | A contra B com placar, rodada por critério, vencedor acende |
| `desafio-narrado` | Quiz, enigma e "ache o intruso" com cronômetro e revelação |
| `colagem-narrada` | Fotos caindo como polaroides, recortes e adesivos no ritmo da fala |
| `personagem-narrado` | Personagem original que mexe a boca com a voz, pisca e reage |
| `canal-youtube` | Escolha de tema pelo que estourou em outros canais, título + capa, descrição com capítulos e fontes, leitura de retenção |

**Destaques técnicos**
- Narração com ElevenLabs alinhada palavra por palavra, com alternativa grátis quando não há chave.
- Regras de edição viram código: o motor recusa um roteiro que passe do limite de transições, chiado ou repetição de clipe.
- Teste em trecho curto antes do render completo, para não renderizar um vídeo de 13 minutos à toa.

### 🧊 Iceberg / webdoc (em produção: vídeo piloto)

Documentários de 18 a 35 minutos sobre a internet brasileira, com mídia real de época e narração com a minha voz.
Para ele criei o motor de layout "fita" (polaroides tortas, textos riscados em vermelho, carimbos, fundo desfocado
para vídeo 4:3), a partir de um estudo de 5 canais de referência, e uma cadeia de voz própria no REAPER.
O ritmo muda sozinho por camada: leve e rápido no topo, lento e documental no fundo.

## 🏛️ Politicagem Real: canal de política 100% automatizado

[@politicagemreal](https://www.instagram.com/politicagemreal/) no Instagram, YouTube e TikTok.
Política brasileira sem torcida: o que disseram contra o que é fato, com vídeo real e fonte, todo dia às 13h.

- **Pipeline completo com IA:** pauta, roteiro, checagem das fontes, cenas, render, capa, legenda e publicação.
- **Formato próprio** (`dossie-narrado`): abre com a fala real, conta a história em ordem e fecha pedindo opinião.
- **App web** (HTML único) com 9 grandes episódios da política do Brasil, de 1822 a 2016.
- **Página de fontes** no link da bio, atualizada a cada vídeo, para quem quer conferir.

## 🤖 Time de bots no OpenBot

A operação do Politicagem Real roda num time de agentes no OpenBot, com um agente-chefe coordenando os outros.
Eu entrego pacotes de trabalho prontos para o time executar sozinho:

- a skill do formato (manual + motor de render) para o time instalar e usar;
- o briefing da operação: agenda de um vídeo por dia, regras de formato, o que nunca fazer, quando parar e me avisar;
- o vídeo do dia com capa, legenda, primeiro comentário e a lista de fontes;
- o perfil do canal (nome, bio, link).

## 📱 Outras páginas 100% automatizadas

Além do Politicagem Real, tenho mais três páginas no Instagram, cada uma num nicho diferente, todas produzidas
e publicadas por automação com IA: tema, roteiro, vídeo, legenda e postagem.

| Página | Nicho | Como funciona |
|---|---|---|
| [**Manual de Mãe**](https://www.instagram.com/manualldemae/) | Maternidade prática para mães de primeira viagem | Reels com checklists e dicas sem culpa; checklist grátis no link da bio ([manualdemae.app](https://manualdemae.app)) |
| [**Palavra Viva TV**](https://www.instagram.com/palavraviva.tv/) | Histórias da Bíblia que quase ninguém conta | Reels contando passagens menos conhecidas da Bíblia |
| [**Código Astral**](https://www.instagram.com/codigoastrall/) | Astrologia e signos, "sem enrolação" | Agenda fixa: posts todo dia às 12h e às 18h e o céu da semana aos domingos; guia 2027 de cada signo no link da bio |

## 🌐 Sites das minhas empresas

| Empresa | O que é | O que eu fiz |
|---|---|---|
| [**TrueCare Cleaning**](https://truecare-cleaning.com) | Limpeza residencial em Seattle e região (EUA) | Site com páginas locais para 10 cidades, blog, sitemap e `llms.txt` para buscadores com IA; treinamento de assistente virtual e campanha de prospecção com condomínios organizada no HubSpot |
| [**Lumen Facility Services**](https://lumenfacilityservices.com) | Limpeza comercial em Seattle e Puget Sound (EUA) | Site institucional que apresenta os processos da empresa (contratação, treinamento e controle de qualidade), serviços, setores atendidos e pedido de orçamento |

## 🎓 Formação

- **Tecnologia em Inteligência Artificial e Automação Digital**, UniFECAF (em andamento).
- **Minicurso Animação com IA**: esteira de vídeos animados por agentes.

## 🧰 Ferramentas do dia a dia

Claude Code · Codex · Gemini / Antigravity · OpenBot · ElevenLabs · HyperFrames · FFmpeg · Python · Node.js ·
HTML/CSS · HubSpot · Lovable · REAPER · CapCut

---

### 🇺🇸 In English

I build working systems by directing AI agents (Claude Code, Codex, Gemini). My main project is an AI video factory
with 10 narrated formats (iceberg documentaries, news dossiers, animated maps, rankings, timelines, quizzes and more)
that turns a script into a finished mp4, with word-level voice timing and editing rules enforced in code.
It powers **Politicagem Real**, a fully automated, fact-checked Brazilian politics channel run by a team of AI agents
on OpenBot, which publishes one video a day, plus three more fully automated Instagram pages (parenting, Bible
stories and astrology). I also own two cleaning companies in the Seattle area and built
their websites. Currently studying AI & Digital Automation at UniFECAF and open to remote work in AI and automation.

📫 **Contato:** [LinkedIn](https://www.linkedin.com/in/thiago-nascimento-88608a443/)
