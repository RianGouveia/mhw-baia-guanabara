# 08-12-2026 — Fase 0.2: Mapeamento de Fontes de Dados (Concluído)

## Status: ✅ Concluído

---

## O que foi feito

Levantamento e comparação sistemática de **9 produtos de satélite e reanálise** para SST na Baía de Guanabara, com tabelas consolidadas de resolução espacial/temporal nativa, resolução efetiva, cobertura, nível de processamento, período e acesso.

---

## Fontes Mapeadas (Tabela Resumo)

| Produto | Res. Grade | Res. Efetiva | Res. Temporal | Nível | Período | Acesso | Recomendação |
|---------|------------|--------------|---------------|-------|---------|--------|--------------|
| **MUR 1 km (v4.1)** | 0.01° (~1 km) | **2–4 km** | Diária | L4 | Jun/2002+ | PO.DAAC/ERDDAP | **Primária** |
| MUR 0.25° (v4.2) | 0.25° (~25 km) | ~50–100 km | Diária | L4 | Ago/2002+ | PO.DAAC | Excluída (grosseira) |
| **OSTIA 0.05°** | 0.05° (~6 km) | ~12–24 km | Diária | L4 | Out/1981+ | Copernicus/PO.DAAC | **Climatologia** |
| **GOES-16 ABI L3C** | 0.02° (~2 km) | **2–4 km** | Horária | L3C | Dez/2017+ | PO.DAAC/CoastWatch | **Primária** (ciclo diurno) |
| **VIIRS ACSPO L3C** | 0.02° (~2 km) | **1.5–3 km** | Diária | L3C | Fev/2012+ | PO.DAAC/CoastWatch | **Primária** |
| **Sentinel-3 SLSTR L2P** | 1 km nadir | **1–2 km** | ~0.9 dia | L2P | Abr/2016+ | EUMETSAT/Copernicus | **Referência qualidade** |
| HYCOM 1/12° | ~0.083° (~8 km) | ~15–30 km | Diária | Modelo | 2014+ | HYCOM THREDDS | Covariável 3D |
| GLORYS12 1/12° | 0.083° (~8 km) | ~15–30 km | Diária | Reanálise | Jan/1993+ | Copernicus | **Covariável 3D primária** |

---

## Fontes Adicionais Recomendadas

| Fonte | Res. Nativa | Vantagem para BG |
|-------|-------------|------------------|
| VIIRS ACSPO (SNPP/NOAA-20/NOAA-21) | 750 m nadir | 3 plataformas ativas, ACSPO unificado, 6 passagens/dia |
| Sentinel-3 SLSTR (S3A+S3B) | 1 km nadir + dual-view | Qualidade climática (0.3 K), correção aerossol costeira |
| MODIS ACSPO RAN1 (Terra+Aqua) | 1 km nadir | Série histórica 2000+, mas *orbital drift* pós-2020 |
| CMEMS ODYSSEA L3S | Grades por sensor | Acesso único a múltiplos sensores nativos |

---

## Fontes Excluídas (com Justificativa)

| Fonte | Motivo |
|-------|--------|
| BRAN2020 | 1/10° (~11 km) — mais grosseira que GLORYS12/HYCOM |
| CMEMS MED/BS | Não cobre Brasil |
| ESA CCI/C3S L4 | 0.05° — igual/pior que OSTIA |
| IMOS SRS-SST | Domínio australiano |
| G1SST | Precursor do MUR v4.1 |

---

## Comparação Direta para BG (~30 km)

| Fonte | Pixels na BG | Adequação como Input Grosso |
|-------|--------------|------------------------------|
| MUR 1 km | ~30 | **Boa** — melhor L4, requer downscaling 10–50× |
| OSTIA 0.05° | ~5 | Moderada — resolve gradiente largo apenas |
| GOES-16 L3C | ~15 | **Boa** — resolução + ciclo diurno único |
| VIIRS L3C | ~15 | **Boa** — 750 m nativo, múltiplas passagens |
| SLSTR L2P | ~30 | **Boa** — qualidade climática, dual-view |
| HYCOM/GLORYS12 | ~4 | Moderada — modelo/reanálise, viés sistemático |

---

## Decisões Principais

1. **Inputs observacionais primários:** MUR 1km, GOES-16 L3C, VIIRS ACSPO L3C, SLSTR L2P (referência)
2. **Climatologia SSTA:** OSTIA Reprocessado (1981+) + MUR 1km (2002+)
3. **Covariáveis 3D:** GLORYS12 (primária, consistente com OSTIA), HYCOM (tempo real)
4. **Grade alvo sugerida:** 200 m (confirmada na Fase 0.4)

---

## Entregável

- `docs/01_fontes_dados.md` (208 linhas, 4 tabelas principais, detalhes por fonte, referências de acesso rápido)

---

## Próximo Passo

- **Fase 0.3:** Levantamento das boias SimCosta na BG (coordenadas, período, sensores de profundidade)

---

*Resumo gerado em 08-12-2026 conforme protocolo: item concluído → documentação atualizada.*