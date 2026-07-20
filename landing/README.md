# Salão do Encontro — landing "scroll-world"

Landing page imersiva onde o scroll controla uma câmera que sobrevoa um mundo em
miniatura (diorama de argila) do Salão do Encontro: o campus em Betim, a educação
infantil, os ateliês de artesanato e a equoterapia — um voo contínuo, sem cortes.

Gerada com a skill [scroll-world](https://github.com/oso95/scroll-world):

- **Cenas (stills):** fal.ai `flux/dev`, 1536×1024, preâmbulo de estilo idêntico nas
  4 cenas para coesão de mundo.
- **Vídeo:** fal.ai `bytedance/seedance/v1/lite/image-to-video`, 1080p, 5 s por perna,
  arquitetura "voo contínuo para a frente": cada perna parte do **último frame real**
  da anterior (extraído com ffmpeg), então as emendas são frame-idênticas — sem
  conectores e sem "pop".
- **Engine:** `scrub-engine.js` (vanilla JS, sem dependências) — carrega cada clipe
  como Blob (sempre seekable), mapeia scroll → `currentTime`, crossfade curto nas
  emendas, copy fixada por seção, rail de navegação, `prefers-reduced-motion` e
  hardening mobile automático.

## Rodar localmente

Qualquer servidor estático serve (o engine não depende de byte-range):

```bash
cd landing
python3 -m http.server 8000
# abra http://localhost:8000
```

## Estrutura

```
landing/
  index.html        # config das seções (copy PT-BR, paleta, CTAs)
  scrub-engine.js   # engine de scroll-scrub (não editar; vem da skill)
  assets/
    *.webp          # posters = primeiro frame real de cada perna
    vid/leg_*.mp4   # pernas do voo (h264, crf 20, GOP 8, faststart, sem áudio)
```

Encoding de referência: `crf 20`, `-g 8 -keyint_min 8 -sc_threshold 0`,
`-movflags +faststart`, `unsharp` leve, áudio removido.
