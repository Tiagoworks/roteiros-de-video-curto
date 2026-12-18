# Estruturas por Duração e Beat Sheets (15s a 180s)

**Quando acionar:** ao encaixar o roteiro numa duração fechada de `15s` a `180s`, montar o esqueleto segundo a segundo, calcular o orçamento exato de palavras em `130`, `150` ou `170 WPM` ou cortar blocos quando estourar o tempo.
**Referência principal:** `references/estruturas-narrativas-e-duracao.md`

Fórmula de WPM, contagem real (pausas mudas, números/siglas, `[rubricas]`) e regra anti-correria conforme `references/retencao-oralidade-edicao-e-safe-zones.md`.

> **Nota:** os blocos `30s`/`45s`/`60s`/`90s`/`180s` abaixo são **macro-blocos estruturais** que devem ser subdivididos em sub-beats `<= 4s` antes de rodar `script_check.py`.

## 1. Tabela mestra de orçamento (`130 / 150 / 170 WPM`) e escopo

| Duração | `130 WPM` | `150 WPM` (padrão) | `170 WPM` | Regra de escopo |
| :--- | :--- | :--- | :--- | :--- |
| **15s** | `32` | `37` (`30 a 38`) | `42` | 1 ideia, 1 prova ou virada, zero contexto extra |
| **30s** | `65` | `75` (`65 a 75`) | `85` | 1 dor central + 1 virada ABT + payoff claro |
| **45s** | `97` | `112` (`100 a 115`) | `127` | Hook + 2 micro-blocos + payoff e CTA/loop |
| **60s** | `130` | `150` (`130 a 150`) | `170` | 2 a 3 blocos Setup-Tension-Payoff |
| **90s** | `195` | `225` (`195 a 225`) | `255` | Tutorial completo, PASTOR ou Story Circle curto |
| **180s (3 min)** | `390` | `450` (`390 a 450`) | `510` | Mini-doc, estudo de caso ou comparação profunda |

## 2. Beat sheet de 15s (Loop, POV ou Antes/Depois)
*Orçamento: `32` (`130`) | `37` (`150`) | `42` (`170 WPM`). Uma única virada sem preâmbulo.*

| Tempo | Bloco | Função narrativa | Palavras (`150 WPM`) | Ritmo visual |
| :--- | :--- | :--- | :--- | :--- |
| `0:00 a 0:03` | **Triple-Hook** | Ruptura ou resultado imediato | `6 a 8` | Ação em curso + texto na tela |
| `0:03 a 0:07` | **Contraste / Dor** | Por que o jeito comum falha | `9 a 11` | Corte seco ou zoom `110%` |
| `0:07 a 0:10` | **Virada / Ação** | Troca prática ou ajuste principal | `7 a 8` | B-roll/print provando o substantivo |
| `0:10 a 0:12` | **Prova / Resultado** | Demonstração imediata da troca | `4 a 6` | Close do resultado ou detalhe visual |
| `0:12 a 0:15` | **Loop ou Payoff** | Emenda sintática pro `0:00` ou frase seca | `5 a 7` | Corte limpo sem fade-out |

## 3. Beat sheet de 30s (ABT, HPP ou Ending-First)
*Orçamento: `65` (`130`) | `75` (`150`) | `85` (`170 WPM`). Melhor equilíbrio entre alcance e conclusão.*

| Tempo | Bloco | Função narrativa | Palavras (`150 WPM`) | Ritmo visual |
| :--- | :--- | :--- | :--- | :--- |
| `0:00 a 0:03` | **Triple-Hook** | Promessa ou erro caro (`<= 8` palavras) | `6 a 8` | Visual Pacifier + manchete SEO |
| `0:03 a 0:08` | **Foreshadowing** | Contexto mínimo + pista do payoff | `10 a 12` | L-cut para prova ou cenário |
| `0:08 a 0:15` | **Tensão (Mas)** | Quebra expectativa com obstáculo real | `15 a 18` | 2 trocas visuais (`~3s` cada) |
| `0:15 a 0:23` | **Solução (Por isso)** | Método/troca em 1 ou 2 passos | `18 a 20` | Print, seta ou demonstração física |
| `0:23 a 0:27` | **Grand Payoff** | Fecha o open loop com resultado concreto | `9 a 11` | Close limpo do resultado |
| `0:27 a 0:30` | **CTA / Loop** | 1 verbo único ou ponte pro `0:00` | `5 a 7` | Retorno ao A-roll com corte seco |

## 4. Beat sheet de 45s (Tutorial enxuto ou Listicle de 3 itens)
*Orçamento: `97` (`130`) | `112` (`150`) | `127` (`170 WPM`). Evita queda dos `15s` com re-hook no bloco 2.*

| Tempo | Bloco | Função narrativa | Palavras (`150 WPM`) | Ritmo visual |
| :--- | :--- | :--- | :--- | :--- |
| `0:00 a 0:03` | **Triple-Hook** | Dor + promessa numerada | `6 a 8` | Número na tela + ação no frame 1 |
| `0:03 a 0:07` | **Aposta / Setup** | Custo de ignorar | `9 a 11` | Zoom punch-in `110%` |
| `0:07 a 0:16` | **Item 1 / Passo 1** | Front-load: valor útil nos 30% iniciais | `20 a 23` | Card "1" + B-roll demonstrativo |
| `0:16 a 0:20` | **Re-hook (15s+)** | Reabre atenção antes do item 2 | `8 a 10` | Troca de ângulo ou J-cut + SFX leve |
| `0:20 a 0:30` | **Item 2 / Passo 2** | Erro comum + correção prática | `22 a 25` | Split screen erro x acerto |
| `0:30 a 0:39` | **Item 3 (mais forte)** | Maior revelação por último | `20 a 23` | Demonstração cheia + legenda forte |
| `0:39 a 0:45` | **Payoff + CTA** | Síntese seca + 1 ação (salvar/DM/comentar) | `12 a 15` | Card de keyword na safe zone |

## 5. Beat sheet de 60s (Setup-Tension-Payoff ou AIDA Curto)
*Orçamento: `130` (`130`) | `150` (`150`) | `170` (`170 WPM`). Educação densa, venda leve ou listicle de 3 a 5 itens.*

| Tempo | Bloco | Função narrativa | Palavras (`150 WPM`) | Ritmo visual |
| :--- | :--- | :--- | :--- | :--- |
| `0:00 a 0:03` | **Triple-Hook** | Ruptura direta sem saudação | `6 a 8` | Ação + manchete SEO |
| `0:03 a 0:08` | **Open Loop** | Promessa clara e risco de ignorar | `11 a 13` | B-roll de contraste |
| `0:08 a 0:21` | **Bloco 1 (S-T-P)** | Setup curto -> Tensão -> Mini-payoff 1 | `30 a 34` | A-roll e B-roll a cada `2 a 3s` |
| `0:21 a 0:26` | **Re-hook central** | "Só que o segundo ponto muda tudo" | `10 a 12` | Corte seco + riser/whoosh curto |
| `0:26 a 0:40` | **Bloco 2 (S-T-P)** | Setup -> Tensão -> Mini-payoff 2 | `32 a 36` | Print, seta ou comparação visual |
| `0:40 a 0:49` | **Bloco 3 / CTA 75%** | Clímax prático (CTA opcional em `0:45`) | `20 a 24` | Prova concreta em tela cheia |
| `0:49 a 0:56` | **Grand Payoff** | Fecha o open loop principal | `15 a 18` | Close/resultado real |
| `0:56 a 1:00` | **Encerramento** | Fechamento seco ou ponte pro loop | `8 a 10` | Zero despedida; corte limpo |

## 6. Beat sheet de 90s (PASTOR, Tutorial profundo ou Storytelling)
*Orçamento: `195` (`130`) | `225` (`150`) | `255` (`170 WPM`). Autoridade consultiva, bastidores e conversão em DM.*

| Tempo | Bloco | Função narrativa | Palavras (`150 WPM`) | Ritmo visual |
| :--- | :--- | :--- | :--- | :--- |
| `0:00 a 0:03` | **Triple-Hook** | *In media res* ou promessa específica | `6 a 8` | Ação real ou prova visual |
| `0:03 a 0:12` | **Problema + Aposta** | Situação concreta e custo de não agir | `20 a 23` | B-roll ilustrando a dor |
| `0:12 a 0:28` | **Tentativa 1 (Sim, mas)** | Primeiro avanço que cria novo obstáculo | `36 a 40` | Trocas a cada `2 a 3s` com L-cut |
| `0:28 a 0:34` | **Re-hook (terço 1)** | Virada de expectativa ou erro crítico | `13 a 15` | Zoom + mudança de tom e SFX |
| `0:34 a 0:54` | **Tentativa 2 (Por isso)** | Ajuste prático, processo ou história | `46 a 50` | Sequência visual passo a passo |
| `0:54 a 1:08` | **Transformação** | Prova antes/depois ou resultado mensurado | `32 a 35` | Comparativo ou tela real |
| `1:08 a 1:18` | **CTA nativo (75%-85%)** | Oferta leve ou gatilho comentário/DM | `22 a 25` | Card com keyword na safe zone |
| `1:18 a 1:30` | **Payoff final / Lição** | Entrega bônus fechando o ciclo emocional | `25 a 29` | A-roll calmo + corte seco final |

## 7. Beat sheet de 180s / 3 min (Story Circle ou Mini-doc)
*Orçamento: `390` (`130`) | `450` (`150`) | `510` (`170 WPM`). Só use com conflitos e provas reais (Shorts e Reels longos), com **micro-resets a cada `20 a 30s`**.*

| Tempo | Bloco | Função narrativa | Palavras (`150 WPM`) |
| :--- | :--- | :--- | :--- |
| `0:00 a 0:03` | **Hook + Promessa** | Cena de pico (*in media res*) + open loop grande | `6 a 8` |
| `0:03 a 0:25` | **Contexto (Você + Desejo)** | Cenário inicial e meta concreta | `50 a 55` |
| `0:25 a 0:50` | **Ato 1 (Entrada)** | Primeira decisão e obstáculo (*Sim, mas*) | `58 a 63` |
| `0:50 a 0:58` | **Re-hook 1** | Mudança de rumo evitando abandono no minuto 1 | `18 a 20` |
| `0:58 a 1:35` | **Ato 2 (Adaptação)** | 2 a 3 testes/erros encadeados por *Mas/Por isso* | `88 a 93` |
| `1:35 a 1:43` | **Re-hook 2** | Custo real ou risco maior revelado | `18 a 20` |
| `1:43 a 2:20` | **Virada (Encontro + Preço)** | Descoberta da chave e ajuste mais difícil | `88 a 93` |
| `2:20 a 2:45` | **Clímax (Retorno + Mudança)** | Resultado real e contraste com o início | `58 a 63` |
| `2:45 a 3:00` | **Conclusão + CTA único** | Lição curta + 1 ação nativa sem enrolação | `32 a 38` |

## 8. Diagnóstico rápido de duração

- **1 ideia + 1 exemplo:** `30s` (ou `15s` apenas sob pedido explícito / micro-teaser).
- **3 passos práticos ou 3 erros:** `45s` ou `60s`.
- **História, prova e objeção:** `90s`.
- **Arco completo de estudo de caso / mini-doc:** `180s` (corte tudo que não avance o conflito).
