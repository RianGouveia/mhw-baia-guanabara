# 08-12-2026 — Fase 0.1: Conceitos Base (Concluído)

## Status: ✅ Concluído

---

## O que foi feito

Documentação rigorosa da base conceitual para o projeto de downscaling de SST na Baía de Guanabara, estabelecendo:

1. **Campos gridded e resolução espacial** — Distinção entre tamanho do pixel (grid spacing), resolução efetiva (2–4× pixel) e resolução nativa do sensor
2. **Grade de destino (target grid)** — Definição, projeção (WGS84/UTM 23S), máscara terra/mar, extensão com buffer
3. **Interpolação vs. Downscaling** — Diferença matemática e física fundamental:
   - Interpolação: apenas redistribui informação existente (suaviza, não cria variabilidade sub-pixel)
   - Downscaling neural: usa covariáveis físicas + dados *in situ* para **inferir** variabilidade de alta frequência
4. **Aplicação à BG** — Escalas características (canais 1–3 km, plumas 100 m–2 km), por que interpolação falha
5. **Target mapping** — O que a rede neural deve aprender (SST grossa + batimetria + vento + boias → SSTA fina)
6. **Implicações para design** — Grade alvo 100–500 m, variável SSTA, baseline obrigatório, validação rigorosa, meta r ≥ 0.85

---

## Decisão Principal

> **Nenhum código de modelo deve ser escrito antes da conclusão da Fase 0 (tarefas 0.1–0.4).**
> 
> A Fase 0.1 estabelece que o downscaling neural **não é interpolação** — é um problema de inferência estatística condicionada a dados físicos e observacionais.

---

## Entregável

- `docs/00_conceitos_base.md` (147 linhas, 6 seções, tabelas comparativas, equações, referências)

---

## Próximo Passo

- **Fase 0.2:** Mapeamento de fontes de dados (satélite + reanálise) com resoluções nativas/temporais

---

*Resumo gerado em 08-12-2026 conforme protocolo: item concluído → documentação atualizada.*