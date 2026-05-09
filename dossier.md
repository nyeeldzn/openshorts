# Dossiê Técnico e de Arquitetura de Negócios: OpenShorts

Este documento apresenta uma auditoria técnica rigorosa e engenharia reversa do repositório OpenShorts, uma aplicação desenvolvida para automação de cortes de vídeo e criação de "shorts" virais baseada em IA generativa, visão computacional e processamento assíncrono.

---

### 1. Regras de Negócios e Pipeline Analítico (O "Cérebro" da Aplicação)

**Mapeamento do Pipeline**
A aplicação funciona dividida em dois grandes "geradores" de conteúdo: `Clip Generator` e `AI Shorts (SaaShorts)`.
1. **Ingest/Download (`main.py`):** Vídeos são transferidos via upload ou URL usando o `yt-dlp` (`download_youtube_video`).
2. **Separação/Transcrição (`subtitles.py` e `main.py`):** O áudio é extraído e transcrito offline usando `faster-whisper` (`base` model, device `cpu`, compute_type `int8` para balancear velocidade e uso de hardware), que mapeia a fala em timestamps precisos por palavra.
3. **Chunking e Scene Detection:** O vídeo é avaliado com PySceneDetect (`detect_scenes`) para não cortar no meio de transições brutas, garantindo fluidez, e fallback automático caso o vídeo seja muito curto.
4. **Avaliação do LLM (Gemini 2.5 Flash):** A API do Google Gemini atua na heurística de viralidade (`get_viral_clips`). O sistema envia a transcrição inteira associada aos timestamps exatos (word-level) e recebe um payload JSON demarcando pontos de interesse (3 a 15 cortes virais, de 15s a 60s).
5. **Geração de Scripts e B-Roll (Para SaaS Shorts):** O `saasshorts.py` scrapeia sites, usa Gemini para "web research" e formata os hooks. Em seguida, interage com fal.ai para Actor Generation e ElevenLabs para TTS.
6. **Renderização e Publicação:** O `ffmpeg` aplica recortes precisos e reenquadramento vertical (via FaceTracking/YOLOv8/MediaPipe). Arquivos são armazenados no Amazon S3 e publicados nas redes através da API do Upload-Post.

**Engenharia de Prompts e Lógica de Virality**
O código fundamenta a escolha de momentos virais por meio de prompts explícitos, instruídos de maneira restrita. O prompt no arquivo `main.py` define as seguintes regras (heurística):
- Janela de atenção estrita de 15s a 60s.
- Orientação a ganchos de engajamento (identificar "hooks" e "payoffs", incluindo uma folga de 0.2-0.4s).
- Chamada para ação (CTA) intrínseca nos metadados, orientando que na descrição e no corte seja aplicada instrução clara ("Follow me and comment X and I'll send you the workflow").
- Extração dos textos do hook direto do idioma da transcrição (máximo de 10 palavras).

*Exemplo extraído do `main.py`:*
```python
GEMINI_PROMPT_TEMPLATE = """
You are a senior short-form video editor. Read the ENTIRE transcript and word-level timestamps to choose the 3–15 MOST VIRAL moments for TikTok/IG Reels/YouTube Shorts. Each clip must be between 15 and 60 seconds long.

⚠️ FFMPEG TIME CONTRACT — STRICT REQUIREMENTS:
- Return timestamps in ABSOLUTE SECONDS from the start of the video (usable in: ffmpeg -ss <start> -to <end> -i <input> ...).
- Only NUMBERS with decimal point, up to 3 decimals (examples: 0, 1.250, 17.350).
...
STRICT EXCLUSIONS:
- No generic intros/outros or purely sponsorship segments unless they contain the hook.
- No clips < 15 s or > 60 s.
...
"""
```

**Tratamento de Timestamps**
O `faster-whisper` processa a `word_timestamps=True`. Na transcrição, as palavras são correlacionadas temporalmente com `start` e `end` absolutos (segundos). O LLM recebe essa transcrição já atrelada ao json de tempos e responde devolvendo os limites (`start` e `end`) do corte, convertendo texto de volta para tempo. A precisão do ffmpeg em segundos (com até 3 casas decimais) orquestra a separação perfeita do áudio/vídeo.

---

### 2. Orquestração de Ferramentas Multimídia e Processamento

**Domínio do FFmpeg**
O `ffmpeg` atua como o principal motor de engenharia de imagens do backend. Suas ações incluem:
- **Corte de precisão:** `ffmpeg -ss <start> -to <end> ...` re-encodificando via libx264 para assegurar o corte (`main.py`).
- **Face Tracking e Re-enquadramento:** A função `process_video_to_vertical` usa YOLOv8 e MediaPipe (BlazeFace). Ele utiliza um algoritmo inteligente `SmoothedCameraman` para rastrear dinamicamente o rosto. Isso simula um comportamento de uma "heavy tripod", focado e suavizando movimentos para seguir quem está falando (Active Tracking) no formato `9:16`.
- **Efeitos Dinâmicos com IA:** Utiliza Gemini em `editor.py` (`get_effects_config`) para criar zooms progressivos nos recortes.
- **Queima de Legendas (Burn-in) e Hooks:** `subtitles.py` manipula a aplicação das legendas, usando a syntax `.ass` (Advanced SubStation Alpha). Permite caixas ou contornos transparentes usando colorimetria ass (`hex_to_ass_color`). Os hooks textuais usam ffmpeg e PIL via `hooks.py`.

*Exemplo de sanitização de filtros FFmpeg gerados pelo LLM (`editor.py`):*
```python
def _sanitize_filter_string(filter_string: str) -> str:
    # Converts comparison operators (t<3, on>=75, etc.) into FFmpeg expr functions (lt(), gte(), ...)
    # which are far more reliably parsed across FFmpeg builds.
```

**Transcrição e Sincronização**
O sistema transforma o output do `faster-whisper` em um formato padronizado `.srt` (no método `generate_srt` em `subtitles.py`). A sincronização se dá mantendo blocos pequenos (máximo 20 caracteres / 2.0 segundos), respeitando a velocidade acelerada dos Shorts, em seguida, os insere no vídeo pelo comando `ffmpeg -vf subtitles=...`.

---

### 3. Arquitetura de Software e Orquestração de Fluxos

**Design Patterns e Estrutura**
A arquitetura baseia-se em um modelo Orientado a Filas Assíncronas via `FastAPI` em `app.py`.
O sistema gerencia requisições de renderização, análise de IA e de publicação através do loop de eventos asyncio de Python.
- Fila de Jobs via `asyncio.Queue()`.
- Controle rigoroso de paralelismo com um "Semaforo" assíncrono (`concurrency_semaphore = asyncio.Semaphore(MAX_CONCURRENT_JOBS)`), evitando esgotamento de recursos do hardware local ou limites de API (exaustão da memória da GPU/CPU).

**Integração de APIs Externas**
A API FastAPI serve de wrapper e orquestradora:
1. **Google Gemini:** Responsável pelos "Brains" e prompts de análise (`genai.Client` usado em chamadas `generate_content`). Modelos mais usados: `gemini-2.5-flash` para clipes e `gemini-3-flash-preview`.
2. **fal.ai e ElevenLabs (`saasshorts.py`):** Fal gerencia as etapas de síntese visual de ponta (Flux Pro, Kling, Veed/Lipsync). O ElevenLabs executa o Voiceover/Dubbing.
3. **Upload-Post API (`post_to_socials`):** Faz a ponte para publicações automáticas no YouTube, TikTok e Instagram, usando payload de metadados como título, descrição (SEO) e o binário do vídeo no S3.
4. **Armazenamento S3:** O módulo `s3_uploader.py` injeta de volta os binários no ambiente cloud, oferecendo backups e link direto para renderização na WebGallery.

**Resiliência e Fallbacks**
- Se a análise estrutural da cena pelo PySceneDetect falhar, a aplicação faz Fallback para utilizar a duração total do vídeo como "Cena única" no MediaPipe Tracking.
- Se o processamento do LLM falhar ou der timeout ao tentar segmentar os cortes em `get_viral_clips`, o sistema previne a perca total e processa o arquivo na íntegra de forma vertical (`process_video_to_vertical(input_video, output_file)`).
- Os blocos de execução dos subprocessos em ffmpeg adotam encoding robusto e verificam explicitamente os inputs (`C.UTF-8` em `editor.py` para não dar crash ao transitar variáveis unicode/caracteres especiais via CLI).

---

### 4. Estratégias de Otimização e Gestão de Recursos (LLMOps)

**Otimização de Tokens e Contexto**
Notou-se que não existe técnica explícita de "Sliding Window" implementada no repositório. Em `main.py` (método `get_viral_clips`), o `GEMINI_PROMPT_TEMPLATE` recebe todo o dicionário JSON de palavras e timestamps (`words_json=json.dumps(words)`). Em podcasts de altíssima duração, isso pode facilmente saturar a janela de contexto ou falhar. Entretanto, usam o modelo `gemini-2.5-flash`, o qual possui janelas de milhões de tokens, transferindo esse gargalo para o preço/capacidade do provedor Google em lidar com grandes buffers JSON.

**Caching e Rate Limiting**
A aplicação tenta gerenciar cache implicitamente pelas pastas do sistema. Arquivos parciais como `temp_video.mp4` ou os payloads do JSON Metadata (`{video_title}_metadata.json`) são salvos localmente. Assim, se o Job quebrar e o usuário for reiniciar a leitura, a transcrição/dados podem já estar injetados se não for limpos.
A nível de requisição, o limitador de chamadas de API está travado no semáforo asyncio de backend (`MAX_CONCURRENT_JOBS`), que retarda a execução massiva em fal.ai e Gemini, controlando a contenção de concorrência local para não provocar bans nas plataformas de terceiros.
