# Template: Checklist Gate de 95 Pontos (Pré-Gravação)

Avalie de **0 a 100 pontos** (**corte: `>= 95`**). Descontos objetivos: `-5 pts` hook `> 3s` ou abertura fraca; `-4 pts` por beat estático `> 4s`; `-3 pts` por clichê de IA, travessão ou métrica inventada; `-5 pts` por 2+ CTAs conflitantes. Abaixo de 95, corrija só os critérios com perda (até 3 rodadas cirúrgicas).

## Tabela ponderada de auditoria

| Critério | Peso | Exigência para nota máxima | Nota | Observação / ajuste |
| :--- | :---: | :--- | :---: | :--- |
| **1. Triple-Hook e payoff** | **25** | 3 camadas alinhadas em `0.0s a 3.0s`, payoff `LEADS` (`<= 8` palavras; teto `10` em `170 WPM`), zero saudação/"Eu" (`references/engenharia-de-hooks-e-triple-hook.md`). | `/25` | `{{NOTA}}` |
| **2. Estrutura causal e retenção** | **20** | Ideia única, Grand Payoff definido antes, cadeia `Mas / Por isso`, valor nos primeiros 30%, virada `8s a 15s`, re-hooks `5 a 8s` e open loop fechado. | `/20` | `{{NOTA}}` |
| **3. Oralidade PT-BR e WPM** | **15** | *Verbal Test* natural, frases curtas (5ª série), dentro do WPM (`130/150/170`), zero clichê de IA e zero travessões. | `/15` | `{{NOTA}}` |
| **4. Decupagem 3 camadas e SFX** | **15** | 5 colunas completas, troca visual a cada `1.5 a 3s` (zero beat `> 4s`), "mostre o substantivo na palavra exata", J/L-cuts e SFX funcionais. | `/15` | `{{NOTA}}` |
| **5. Safe zones e plataforma** | **10** | Texto/legenda/CTA na caixa segura (`references/retencao-oralidade-edicao-e-safe-zones.md`), keyword SEO antes de `125` chars e regras da rede respeitadas. | `/10` | `{{NOTA}}` |
| **6. Precisão factual e provas** | **10** | Zero dado inventado (lacunas em `{{SEU_DADO}}`) e promessa cumprida integralmente no corpo. | `/10` | `{{NOTA}}` |
| **7. CTA nativo ou Loop** | **5** | Zero despedida; 1 ação única em `70% a 80%` ou colada ao payoff (keyword alinhada) ou loop contínuo (`references/sub/ctas-nativos-trial-reels-e-reaproveitamento.md`). | `/5` | `{{NOTA}}` |
| **TOTAL** | **100** | **Aprovado se `>= 95/100` e zero alertas críticos no `script_check.py`.** | **`/100`** | **`{{APROVADO / REVISAR}}`** |

## Verificação automática e decisão final

```bash
python3 scripts/script_check.py <caminho-do-roteiro> --wpm 150
```

- [ ] Nota `>= 95/100`
- [ ] `script_check.py` sem alertas críticos (hook `<= 3s`, zero beat `> 4s`, zero abertura fraca, zero clichê de IA)
- [ ] **Verbal Test** concluído em voz alta sem travar ar
