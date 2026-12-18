# roteiros-de-video-curto

Skill Agent multi-arquivo da suíte Tiagoworks para criação, adaptação, decupagem e auditoria de roteiros de vídeo curto vertical 9:16 (Instagram Reels, TikTok e YouTube Shorts) em português do Brasil. Otimizada para economia de janela de contexto (carregamento progressivo).

**Tipo:** Skill Agent (opera em etapas obrigatórias com gates de validação e carregamento progressivo de referências para economizar janela de contexto).

**Idioma:** Português do Brasil (PT-BR).

## O que esta skill entrega

- **Decupagem em 3 camadas:** fala oralizada PT-BR, texto na tela (safe zone) e direção visual/B-roll com áudio/SFX.
- **Engenharia de Triple-Hook (1 a 3s):** alinhamento visual, verbal e texto na tela, payoff nas primeiras 8 palavras, 36 moldes PT-BR e matriz para Trial Reels.
- **Arquiteturas de 15s a 3 min:** beat sheets segundo a segundo (`15s` a `180s`), predefinições preferenciais de **`30s` e `60s`** (`--target-seconds`), 7 estruturas por funil e **7 formatos** (incluindo **Dark/Faceless** com tags `[CENA CITADA]`, `[SVG/MOTION]`, `[BLENDER 3D]`, `[POP-UP/MSG]`).
- **Oralidade, edição e loop infinito:** reescrita Escrito -> Falado PT-BR, pattern interrupts (`1.5 a 3s`, teto `4s`), cortes J/L, áudio/SFX e 5 técnicas de loop contínuo.
- **CTAs nativos e reaproveitamento:** modelos por objetivo, anti-spam de comentário-gatilho e método `1 para 3`.
- **Validação determinística + Gate 95/100:** `scripts/script_check.py` (Python 3 stdlib) valida palavras, duração (`130/150/170 WPM`, `--target-seconds` `30` ou `60`), hook, beats estáticos, abertura fraca, clichês de IA e a trava **Anti-Slide Corporativo / Fala de Pessoa Real** antes da rubrica de `95/100`.

## Estrutura de arquivos

Total: 16 arquivos (4 referências principais, 4 sub-referências em `references/sub/`, 3 templates, 1 script validador, `SKILL.md`, `README.md`, `LICENSE` e `.gitignore`).

```text
roteiros-de-video-curto/
  SKILL.md
  README.md
  LICENSE
  .gitignore
  references/
    algoritmos-e-metricas-2026.md
    engenharia-de-hooks-e-triple-hook.md
    estruturas-narrativas-e-duracao.md
    retencao-oralidade-edicao-e-safe-zones.md
    sub/
      biblioteca-de-hooks-e-reversoes-ptbr.md
      estruturas-por-duracao-e-beat-sheets.md
      oralidade-ritmo-de-edicao-e-loop-infinito.md
      ctas-nativos-trial-reels-e-reaproveitamento.md
  templates/
    roteiro-decupado-5-colunas.md
    matriz-de-hooks-e-trial-reels.md
    checklist-gate-95-pontos.md
  scripts/
    script_check.py
```

## Fronteiras de escopo

- **Use para:** roteiros filmáveis e Dark/Faceless de Reels, TikTok e Shorts, hooks de 3s, re-hooks, loops infinitos, decupagem em 3 camadas, adaptação de conteúdo longo e auditoria de retenção e fala.
- **Não use para:** prompts de vídeo por IA (`prompts-para-geradores-de-video`), vídeos MP4 por código (`criar-videos-por-codigo`) ou carrosséis/stories estáticos (`conteudo-instagram-carrosseis-stories`).

## Como usar

1. Informe tema, plataforma, duração (`15s` a `180s`; predefinições preferenciais: `30s` ou `60s`), objetivo de funil e formato (incluindo Dark/Faceless com tags `[CENA CITADA]`, `[SVG/MOTION]`, `[BLENDER 3D]`, `[POP-UP/MSG]`).
2. Para auditar um roteiro via CLI:

```bash
python3 scripts/script_check.py caminho/do/roteiro.md --wpm 150 --target-seconds 60
python3 scripts/script_check.py caminho/do/roteiro.md --wpm 150 --target-seconds 30
python3 scripts/script_check.py caminho/do/roteiro.json --format json
python3 scripts/script_check.py --help
```

## Licença

MIT. Consulte `LICENSE`.
