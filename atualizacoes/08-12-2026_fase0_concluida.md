# 08-12-2026 — Fase 0 Concluída: Nivelamento Conceitual e Espacial

## Status: ✅ Concluído (4/4 tarefas)

---

## Visão Geral

A **Fase 0** estabeleceu a base conceitual, técnica e espacial para o projeto de downscaling de SST na Baía de Guanabara. Nenhum código de modelo foi escrito — apenas documentação rigorosa e decisões fundamentadas.

---

## Tarefas Concluídas

| Tarefa | Responsável | Entregável | Status |
|--------|-------------|------------|--------|
| **0.1** Conceitos Base | Rian & Yan | `docs/00_conceitos_base.md` | ✅ |
| **0.2** Mapeamento de Fontes | @bolsista1 | `docs/01_fontes_dados.md` | ✅ |
| **0.3** Levantamento In Situ | @bolsista2 | `docs/02_boias_simcosta.md` | ✅ |
| **0.4** Revisão de Escala | Equipe | `docs/03_revisao_escala.md` + figura | ✅ |

---

## Decisões Principais

### 1. Grade Alvo: **200 m (UTM 23S, EPSG:31983)**
- **Justificativa:** Nyquist 400 m < resolução efetiva das melhores fontes (MUR 2.5 km, GOES-16 2.5 km, VIIRS 2 km, SLSTR 1 km)
- **Dimensões:** ~150 × 100 pixels cobrindo BG + margem 5 km
- **Custo GPU:** ~0.6 GB/batch (viável em GPU 8–12 GB)
- **Resolve:** Canais 1–3 km (sim), Plumas >1 km (parcial)

### 2. Fontes Primárias para Treino/Validação
| Fonte | Res. Efetiva | Papel |
|-------|--------------|-------|
| MUR 1 km (v4.1) | 2.5 km | Principal L4 gap-free, longa série (2002+) |
| GOES-16 ABI L3C | 2.5 km | Único com ciclo diurno horário (VZA favorável na BG) |
| VIIRS ACSPO L3C | 2.0 km | Melhor resolução nativa polar (750 m), 3 plataformas |
| Sentinel-3 SLSTR L2P | 1.0 km | Referência qualidade climática (0.3 K), dual-view |

### 3. Covariáveis Físicas 3D
- **GLORYS12** (primária): Reanálise consistente, 50 níveis, SST assimilada = OSTIA
- **HYCOM** (alternativa tempo real): Análise + forecast 8 dias

### 4. Boias SimCosta — Held-out Set
| Prioridade | Estação | Local | Perfil Vertical | Uso |
|------------|---------|-------|-----------------|-----|
| **Alta** | CDRJ-1 | Ilha do Pai (entrada BG) | ADCP + termistores | **Held-out obrigatório** |
| **Alta** | RJ-1 | Entrada BG | Termistores | Held-out complementar |
| **Média** | RJ-3, RJ-4 | Interior BG | Superfície | Treino / validação espacial |

### 5. Variável Alvo: **SSTA (Anomalia de SST)**
- Climatologia P90 baseada em ≥30 anos (OSTIA 1981+ + MUR 2002+)
- Critério MHW: Hobday et al. (2016) — SSTA > P90 por ≥5 dias consecutivos
- Classificação: Moderada, Forte, Severa, Extrema

### 6. Meta de Validação
- **RMSE** e **Correlação de Pearson (r ≥ 0.85)** nas boias *held-out*
- Baseline: interpolação bicúbica/kriging (Fase 2.1)

---

## Entregáveis Gerados

```
docs/
├── 00_conceitos_base.md       # Base teórica: gridded, interpolação vs downscaling, Hobday
├── 01_fontes_dados.md         # 9 fontes mapeadas com tabelas comparativas
├── 02_boias_simcosta.md       # 9 estações, 3 com perfil vertical, acesso API
├── 03_revisao_escala.md       # Análise quantitativa, trade-offs, decisão 200m
└── figs/
    └── 03_pixel_footprint_comparison.png  # Figura multi-painel 3×3 (UTM 23S)

notebooks/
└── 03_revisao_escala_v3.py    # Script reprodutível da análise teórica
```

---

## Próximos Passos — Fase 1 (Engenharia de Dados)

| Item | Descrição | Dependência |
|------|-----------|-------------|
| **1.1** | Criar grade UTM 23S 200 m + máscara terra/mar (GeoTIFF/NetCDF) | Fase 0.4 ✅ |
| **1.2** | Script download SimCosta (endpoints API + credenciais) | `docs/02_boias_simcosta.md` |
| **1.3** | Pipeline satélite: MUR/GOES/VIIRS → regrid UTM 23S 200 m | `docs/01_fontes_dados.md` |
| **1.4** | Climatologia P90 (OSTIA 1981+ + MUR 2002+) → SSTA na grade 200 m | Fase 0.1, 0.2 |
| **1.5** | Pareamento espaço-temporal + split held-out (CDRJ-1, RJ-3/4) | 1.2, 1.3, 1.4 |

---

## Riscos Identificados

1. **API SimCosta:** Endpoints reais só acessíveis após login no portal; credenciais não versionadas
2. **Dados satélite:** Cloud masking, gaps, viés inter-sensor precisam tratamento na Fase 1.3
3. **Climatologia P90:** Requer série ≥30 anos consistente (OSTIA reprocessado + MUR)
4. **Computação:** GPU ≥8 GB recomendada para treino U-Net batch 4

---

## Resumo Executivo para Stakeholders

> **Projeto:** Downscaling de SST para detecção de Ondas de Calor Marinhas na Baía de Guanabara
> 
> **Fase 0:** Concluída. Base conceitual sólida estabelecida. Grade alvo definida em **200 m UTM 23S** baseada em critérios físicos (Nyquist), computacionais (GPU) e oceanográficos (canais/plumas da BG).
> 
> **Próximo marco:** Fase 1.1–1.5 (Jan/2027) — Entregar ≥1 ano de dados pareados satélite+boia limpos e padronizados na grade 200 m.
> 
> **Meta final:** U-Net treinada com r ≥ 0.85 nas boias held-out para SSTA downscaled, permitindo catálogo de MHW na BG com resolução inédita.

---

*Gerado automaticamente em 08-12-2026 como parte do protocolo de atualizações (item concluído → documentação atualizada).*