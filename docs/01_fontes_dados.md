# Fontes de Dados — Resoluções Espaciais e Temporais

> **Contexto:** Fase 0, tarefa 0.2 — Mapeamento das fontes de SST e reanálise para o downscaling na Baía de Guanabara.
> **Objetivo:** Tabela consolidada para subsidiar a decisão da grade alvo (tarefa 0.4).

---

## Tabela Resumo — Fontes Principais (Já Mapeadas)

| Produto / Fonte | Resolução Espacial (Grade) | Resolução Efetiva Estimada | Resolução Temporal | Cobertura | Nível de Processamento | Período Disponível | Acesso |
|-----------------|----------------------------|----------------------------|-------------------|-----------|------------------------|-------------------|--------|
| **MUR SST v4.1 (1 km)** | 0.01° × 0.01° (~1 km) | ~2–4 km | Diária | Global | L4 (análise fundida multi-sensor) | Jun/2002 – presente | PO.DAAC / AWS / ERDDAP |
| **MUR SST v4.2 (0.25°)** | 0.25° × 0.25° (~25 km) | ~50–100 km | Horária → Diária | Global | L4 | Ago/2002 – presente | PO.DAAC |
| **OSTIA (NRT)** | 0.05° × 0.05° (~6 km) | ~12–24 km | Diária (12:00 UTC) | Global | L4 | Últimos 2 anos (rolling) | Copernicus Marine / Met Office / PO.DAAC |
| **OSTIA (Reprocessado)** | 0.05° × 0.05° (~6 km) | ~12–24 km | Diária | Global | L4 | Out/1981 – ~6 meses atrás | Copernicus Marine / PO.DAAC |
| **GOES-16 ABI SST (L2P)** | Nativo: 2 km nadir → ~12 km bordo (VZA 67°) | ~2–4 km (nadir) | 10 min (Full Disk) → composto horário | Hemisfério Oeste (60°S–60°N, 135°W–15°W) | L2P (swath) | Dez/2017 – presente | PO.DAAC / NOAA CoastWatch / STAR |
| **GOES-16 ABI SST (L3C)** | 0.02° × 0.02° (~2 km) | ~4–8 km | Horária | Hemisfério Oeste | L3C (gridado) | Dez/2017 – presente | PO.DAAC / NOAA CoastWatch |
| **HYCOM (GOFS 3.1 / ESPC-D-V02)** | 1/12° (~0.083° × 0.083°; ~7–9 km) | ~15–30 km | Diária (00Z) + previsão 8 dias | Global (78°S–47°N Mercator + patch bipolar) | Análise assimilativa (NCODA) | 2014/2024 – presente | HYCOM THREDDS / APDRC |
| **GLORYS12 (CMEMS GLOBAL_MULTIYEAR_PHY_001_030)** | 1/12° (0.083° × 0.083°; ~8–9 km eq., ~4.5 km subpolar) | ~15–30 km | Diária e mensal | Global (-80° a 90° lat) | L4 (Reanálise) | Jan/1993 – ~1 ano atrás | Copernicus Marine |

---

## Tabela Resumo — Fontes Adicionais Avaliadas e **Recomendadas**

| Produto / Fonte | Resolução Espacial (Grade) | Resolução Efetiva Estimada | Resolução Temporal | Cobertura | Nível | Período | Acesso | **Recomendação** |
|-----------------|----------------------------|----------------------------|-------------------|-----------|-------|---------|--------|------------------|
| **VIIRS ACSPO (SNPP, NOAA-20, NOAA-21)** | L2P: 750 m nadir (M-bands) / 375 m (I-bands)<br>L3C: 0.02° (~2 km) | ~1.5–3 km (L2P nadir) | L2P: ~2x/dia (swath)<br>L3C: Diária (composto) | Global | L2P / L3C | Fev/2012 – presente (SNPP)<br>Jan/2018 – presente (NOAA-20)<br>Nov/2021 – presente (NOAA-21) | PO.DAAC / NOAA CoastWatch THREDDS | **ALTA** — Melhor resolução nativa polar órbita; 3 plataformas ativas; ACSPO unificado |
| **Sentinel-3 SLSTR (S3A + S3B)** | L2P: 1 km nadir (TIR)<br>Dual-view: nadir + oblíquo | ~1–2 km (dual-view melhora correção atmosférica) | L2P: ~0.9 dia (constelação 2 sat) revisita global | Global | L2P (GHRSST) | Abr/2016 – presente (S3A)<br>Nov/2018 – presente (S3B) | EUMETSAT / Copernicus Data Space / PO.DAAC | **ALTA** — Qualidade climática (0.3 K); dual-view único para correção aerossol; boa para validação |
| **MODIS ACSPO RAN1 (Terra + Aqua)** | L2P: 1 km nadir<br>L3C: 0.02° (~2 km) | ~1–2 km (L2P nadir) | ~2x/dia por satélite (swath) | Global | L2P / L3C (Reanálise) | Fev/2000 – presente (Terra)<br>Jul/2002 – presente (Aqua) | NOAA CoastWatch THREDDS / PO.DAAC | **MÉDIA-ALTA** — Maior série histórica 1 km; mas *orbital drift* degrada qualidade pós-2020/2021; útil para climatologia |
| **CMEMS ODYSSEA L3S (per-sensor grids)** | Grade final: 0.1° (~10 km)<br>**Grades por sensor nativas**:<br>- VIIRS/SLSTR: 0.1°<br>- AVHRR: 0.1°<br>- AMSR2: 0.25°<br>- SEVIRI: 0.05° | Conforme sensor nativo (ver acima) | Diária | Global | L3S (supercolatado multi-sensor) | 2016 – presente (NRT) | Copernicus Marine | **MÉDIA** — Acesso facilitado a grades nativas de múltiplos sensores sem lidar com swaths; prioridade: VIIRS/SLSTR |

---

## Fontes Avaliadas e **NÃO Recomendadas** para Este Projeto

| Fonte | Motivo da Exclusão |
|-------|-------------------|
| **BRAN2020 (CSIRO)** | Resolução 1/10° (~11 km) — mais grosseira que GLORYS12/HYCOM; foco no Hemisfério Sul/Austrália; não agrega valor |
| **CMEMS MED/BS L3S/L4 (1/16° a 1/100°)** | Cobertura regional (Mar Mediterrâneo / Mar Negro) — **não cobre o Brasil** |
| **ESA CCI/C3S SST CDR L4** | Resolução 0.05° — igual ou pior que OSTIA; não oferece vantagem de resolução |
| **IMOS SRS-SST** | Domínio australiano (70°E–190°E, 70°S–20°N) — **não cobre o Brasil** |
| **G1SST (JPL 0.009°)** | Precursor do MUR v4.1; essencialmente mesmo produto; MUR v4.1 é a versão atualizada e mantida |

---

## Detalhes das Fontes Principais

### MUR SST (Multi-scale Ultra-high Resolution)
- **Dois produtos distintos:**
  1. **MUR 1 km (v4.1):** Grade 0.01°, fusão de MODIS (1 km), AVHRR, AMSR-E/2, WindSat, *in situ* (iQuam). Método: MRVA (wavelet multi-escala). **Melhor resolução efetiva (~10 km)** segundo Chin et al. (2017).
  2. **MUR 0.25° (v4.2):** Grade 0.25°, mesma base de dados mas resolução reduzida.
- **Variável:** `analysed_sst` (foundation SST, noite, livre de ciclo diurno).
- **Máscara terra/mar, incerteza, concentração de gelo** incluídas.
- **Formato:** NetCDF-4, GHRSST GDS v2.

### OSTIA (Operational SST and Ice Analysis — Met Office UK)
- **Sistema único**, dois fluxos de entrega:
  - **NRT:** últimos 2 anos, latência ~1 dia.
  - **Reprocessado (v2.0):** 1981–presente, consistência climática, latência ~6 meses.
- **Grade:** 0.05° (1/20°) regular lat/lon.
- **Assimilação:** Ótima (OI), satélites IR + MW + *in situ* (HadIOD).
- **Variável:** `analysed_sst` (foundation SST).
- **Inclui:** `analysis_error`, `sea_ice_fraction`, `mask`.
- **Formato:** NetCDF-4, GHRSST GDS v2.

### GOES-16 ABI SST (NOAA STAR / ACSPO)
- **Sensor:** ABI (16 bandas), Full Disk a cada 10 min (modo 6 padrão desde abr/2019).
- **Dois níveis de produto:**
  - **L2P:** Resolução nativa do pixel (2 km nadir, degradando com VZA). Swath, não gridado.
  - **L3C:** Grid regular 0.02° (~2 km), média horária de pixels L2P limpos.
- **Cobertura:** Baía de Guanabara está bem no centro do disco (GOES-East a 75°W) → **VZA baixo (~20–30°)** → resolução efetiva próxima de 2–3 km.
- **Ciclo diurno completo** (dia + noite) — único entre as fontes.
- **Latência NRT:** 2–6 horas. **Reanálise (RAN)** disponível para GOES-16 (dez/2017–mai/2019 + NRT).
- **Formato:** NetCDF-4, GHRSST GDS v2.

### HYCOM + NCODA (NRL / GOFS 3.1 / ESPC-D-V02)
- **Modelo:** HYbrid Coordinate Ocean Model (isopicnal + sigma + z-level).
- **Grade:** Mercator 1/12° equatorial (0.083° lon × 0.04° lat entre 80°S–47°N; patch bipolar ao norte). Espaçamento médio ~7 km.
- **Assimilação:** NCODA (MVOI/3D-Var) — SST satélite, SSH altimetria, perfis T/S *in situ* (Argo, XBT, boias).
- **Forçamento atmosférico:** NAVGEM (análise/previsão).
- **Saída:** Snapshots diários 00Z + hindcast 5 dias + forecast 5–8 dias.
- **Variáveis SST:** `water_temp` (temperatura na camada superior, ~0.5 m) — **não é foundation SST** (contém ciclo diurno se forçado com SW diurno).
- **Vertical:** 41 camadas (ESPC-D-V02) ou 32/40 (versões anteriores).
- **Acesso:** THREDDS catalog em `hycom.org/dataserver` ou APDRC ERDDAP.

### GLORYS12 (Mercator Ocean / Copernicus Marine)
- **Modelo:** NEMO v3.6 / ORCA12 (quase-isotrópico 1/12°).
- **Grade:** 0.083° × 0.083° regular (equirectangular), 50 níveis verticais (22 nos primeiros 100 m).
- **Assimilação:** Filtro de Kalman de ordem reduzida (SEEK) + 3D-Var para viés T/S de grande escala.
  - Dados: SLA along-track (altimetria), SST satélite (OSTIA reprocessado), concentração de gelo (OSI-SAF), perfis T/S *in situ* (CORA).
- **Forçamento:** ERA-Interim (1993–2018) → ERA5 (2019+), amostragem 3h para ciclo diurno.
- **Variável SST:** `thetao` (temperatura potencial da água do mar) na camada de superfície (~0.5 m) — **contém ciclo diurno** (forçamento 3h).
- **Período:** Jan/1993 – ~1 ano atrás (atualização anual/mensal).
- **Formato:** NetCDF-4, CF-compliant.

---

## Detalhes das Fontes Adicionais Recomendadas

### VIIRS ACSPO (SNPP, NOAA-20, NOAA-21)
- **Instrumento:** VIIRS a bordo de Suomi-NPP, NOAA-20 (JPSS-1), NOAA-21 (JPSS-2).
- **Resolução nativa:** 5 bandas I (imagem) a 375 m nadir; 16 bandas M (moderado) a 750 m nadir. Bandas térmicas (M13-M15: 4.05, 10.76, 12.01 µm) a 750 m.
- **Processamento ACSPO:** Sistema empresarial NOAA para SST (L2P, L3U, L3C). Mesma cadeia para AVHRR, VIIRS, ABI, MODIS — **consistência entre sensores**.
- **Produtos:**
  - **L2P:** Swath, resolução nativa, GHRSST GDS v2. Granulas de 5 min.
  - **L3C:** Grid 0.02° (~2 km), colatado diário (múltiplas passagens).
  - **L3S:** Disponível via NOAA CoastWatch setores (750 m nativo) e global 4 km.
- **Vantagens para BG:**
  - 3 plataformas ativas → até 6 passagens/dia (dia/noite cada).
  - Resolução 750 m nativa — melhor que MUR 1 km e GOES-16 2 km.
  - ACSPO unificado facilita harmonização multi-sensor.
  - Cobertura polar órbita complementa GOES-16 (geoestacionário).
- **Acesso:** PO.DAAC (ex: `VIIRS_NPP-STAR-L2P-v2.70`), NOAA CoastWatch THREDDS (setores diários 750 m).

### Sentinel-3 SLSTR (S3A + S3B)
- **Instrumento:** SLSTR (9 bandas: VIS/SWIR 500 m, MWIR/TIR 1 km nadir). **Dual-view** (nadir + oblíquo ~740 km swath) — única característica para correção de aerossol via diferença de caminho atmosférico.
- **Qualidade alvo:** < 0.3 K incerteza global (skin SST), estabilidade 0.1 K/década — **padrão climático (CDR)**.
- **Produtos L2P (GHRSST-like):** `SL_2_WST___` (NRT < 3h, NTC < 30 dias). Quatro algoritmos de recuperação (N2, N3, D2, D3) + N3R para aerossol.
- **Revisita global:** 0.9 dias (constelação 2 sat, dual-view) a 1 dia (nadir-only).
- **Vantagens para BG:**
  - Dual-view → melhor correção atmosférica em região costeira úmida/aerossol.
  - Qualidade climática → referência para validação de outros produtos.
  - Dois satélites operacionais até 2027/2028 (S3C/S3D planejados).
- **Acesso:** EUMETSAT Data Portal, Copernicus Data Space Ecosystem, PO.DAAC.

### MODIS ACSPO RAN1 (Reanálise Terra + Aqua)
- **Sensores:** MODIS Terra (lançado 1999) e Aqua (2002). 3 bandas MWIR (3.7, 3.9, 4.0 µm) + 3 LWIR (11, 12 µm) a 1 km nadir.
- **RAN1 (Reanálise 1):** Primeira reanálise completa ACSPO usando Collection 6.1 L1B. Período: Terra fev/2000+, Aqua jul/2002+. Atualização mensal modo atrasado (~2 meses latência).
- **Problema conhecido:** *Orbital drift* — Terra (última manobra fev/2020), Aqua (mar/2021). Órbitas derivando → horário de passagem muda, afetando ciclo diurno e geometria. **Não recomendado para dados recentes (>1 ano após manobra)**.
- **Uso recomendado:** Climatologia histórica (2000–2020), validação de longo prazo, não para downscaling operacional atual.

### CMEMS ODYSSEA L3S (Multi-sensor Global)
- **Sistema:** ODYSSEA v3 (IFREMER). Fusão multi-sensor: IR polar (VIIRS, SLSTR, AVHRR), MW polar (AMSR2), IR geo (SEVIRI/MSG).
- **Estrutura de entrega:** Grade final 0.1° (~10 km) + **grades por tipo de sensor** em resolução nativa:
  - `cmems_obs-sst_glo_phy_l3s_pir_P1D-m`: IR polar (VIIRS, SLSTR, AVHRR) a 0.1°
  - `cmems_obs-sst_glo_phy_l3s_pmw_P1D-m`: MW polar (AMSR2) a 0.25°
  - `cmems_obs-sst_glo_phy_l3s_gir_P1D-m`: IR geo (SEVIRI) a 0.05°
- **Variável:** Foundation SST (noite, livre de ciclo diurno).
- **Vantagem:** Acesso único a grades nativas de múltiplos sensores sem processar swaths L2P. Útil para ensemble multi-sensor.
- **Acesso:** Copernicus Marine Service (produto `SST_GLO_SST_L3S_NRT_OBSERVATIONS_010_010`).

---

## Comparação Direta para a Baía de Guanabara (~30 km)

| Fonte | Pixels na extensão da BG (30 km) | Adequação como *input* grosso para downscaling 100–500 m |
|-------|----------------------------------|----------------------------------------------------------|
| **MUR 1 km** | ~30 | **Boa** — maior resolução nativa L4, mas ainda requer downscaling 10–50× |
| **MUR 0.25°** | ~1 | **Pobre** — 1 pixel cobre toda a baía |
| **OSTIA 0.05°** | ~5 | **Moderada** — resolve gradiente largo, não canais/plumas |
| **GOES-16 L3C 0.02°** | ~15 | **Boa** — resolução + ciclo diurno único |
| **VIIRS ACSPO L3C 0.02°** | ~15 | **Boa** — resolução nativa 750 m, múltiplas passagens/dia |
| **SLSTR L2P 1 km** | ~30 | **Boa** — qualidade climática, dual-view, complementar |
| **HYCOM 1/12°** | ~4 | **Moderada** — modelo, não observação; viés sistemático |
| **GLORYS12 1/12°** | ~4 | **Moderada** — reanálise consistente, mas suavizada pela assimilação |

---

## Recomendações Consolidadas para a Fase 0.4 (Definição da Grade Alvo)

### Inputs Observacionais Primários (para treino/validação do downscaling)
1. **MUR 1 km (v4.1)** — Melhor L4 global gap-free, foundation SST, longa série (2002+).
2. **GOES-16 ABI L3C (0.02°)** — Único com ciclo diurno completo hora a hora; VZA favorável na BG.
3. **VIIRS ACSPO L3C (0.02°) / L2P (750 m)** — Melhor resolução nativa polar-órbita; 3 plataformas; ACSPO consistente.
4. **Sentinel-3 SLSTR L2P** — Referência de qualidade climática (0.3 K); dual-view para correção atmosférica costeira.

### Inputs para Climatologia de Referência (SSTA)
- **OSTIA Reprocessado (1981+)** — Maior série temporal consistente para climatologia P90 (Hobday).
- **MUR 1 km (2002+)** — Complementar para período recente de alta resolução.

### Covariáveis Físicas 3D (para condicionar a rede neural)
- **GLORYS12** — Melhor reanálise global eddy-resolving: correntes, salinidade, SSH, MLD, T/S 3D. Consistente com OSTIA (SST assimilada).
- **HYCOM (ESPC-D-V02)** — Alternativa para campos dinâmicos em tempo real (forecast + análise).

### Grade Alvo Sugerida: **200 m** (150 pixels na extensão de 30 km)
- **Justificativa:** Equilíbrio entre resolver canais/plumas (100–500 m) e custo computacional / ruído de interpolação.
- 200 m → Nyquist efetivo ~400–800 m → resolve feições de ~1 km (plumas, frentes de canais).
- 100 m seria ideal mas custo 4× maior; 500 m sub-amostra canais principais (~1–3 km).

---

## Próximos Passos (Fase 0)

| Tarefa | Responsável | Entregável |
|--------|-------------|------------|
| 0.3 Levantamento In Situ | @bolsista2 | `docs/02_boias_simcosta.md` |
| 0.4 Revisão de Escala | Equipe | Decisão documentada da resolução alvo com justificativa visual/quantitativa |

---

## Referências de Acesso Rápido

### Fontes Principais
- **MUR 1 km (v4.1):** https://podaac.jpl.nasa.gov/dataset/MUR-JPL-L4-GLOB-v4.1
- **MUR 0.25° (v4.2):** https://podaac.jpl.nasa.gov/dataset/MUR25-JPL-L4-GLOB-v04.2
- **OSTIA NRT:** https://data.marine.copernicus.eu/product/SST_GLO_SST_L4_NRT_OBSERVATIONS_010_001/description
- **OSTIA Reprocessado:** https://data.marine.copernicus.eu/product/SST_GLO_SST_L4_REP_OBSERVATIONS_010_011/description
- **GOES-16 ABI L2P/L3C:** https://podaac.jpl.nasa.gov/dataset/ABI_G16-STAR-L2P-v2.70 / https://podaac.jpl.nasa.gov/dataset/ABI_G16-STAR-L3C-v2.70
- **HYCOM THREDDS:** https://www.hycom.org/dataserver (catálogo THREDDS)
- **GLORYS12:** https://data.marine.copernicus.eu/product/GLOBAL_MULTIYEAR_PHY_001_030/description

### Fontes Adicionais Recomendadas
- **VIIRS ACSPO (PO.DAAC):** https://podaac.jpl.nasa.gov/dataset/ (buscar `VIIRS_*-STAR-L2P-v2.70` e `VIIRS_*-STAR-L3C-v2.70`)
- **VIIRS ACSPO (NOAA CoastWatch THREDDS):** https://coastwatch.noaa.gov/thredds/socd/coastwatch/catalog_coastwatch_sst_acspo_viirs.html
- **Sentinel-3 SLSTR (EUMETSAT):** https://user.eumetsat.int/catalogue/EO:EUM:DAT:0412
- **Sentinel-3 SLSTR (Copernicus Data Space):** https://browser.stac.dataspace.copernicus.eu/collections/sentinel-3-sl-2-lst-nrt
- **MODIS ACSPO RAN1 (NOAA CoastWatch):** https://coastwatch.noaa.gov/cwn/products/acspo-global-sst-modis.html
- **CMEMS ODYSSEA L3S:** https://data.marine.copernicus.eu/product/SST_GLO_SST_L3S_NRT_OBSERVATIONS_010_010/description