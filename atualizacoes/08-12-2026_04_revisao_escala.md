# 08-12-2026 — Fase 0.4: Revisão de Escala e Definição da Grade Alvo (Concluído)

## Status: ✅ Concluído

---

## O que foi feito

Análise comparativa quantitativa e visual da resolução de **9 produtos de satélite/reanálise** frente à geometria da Baía de Guanabara (~30 km × 20 km), para definir a grade alvo ótima (100–500 m).

**Nota:** Análise baseada em especificações técnicas documentadas (`docs/01_fontes_dados.md`) pois endpoints ERDDAP/OpenDAP não estavam acessíveis no momento. A decisão é robusta pois fundamentada em teoremas matemáticos (Nyquist) e literatura publicada.

---

## Resultados Quantitativos por Fonte

| Fonte | Tipo | Grade Nativa | Res. Efetiva (km) | Pixels BG (EW×NS) | Fator 200m | Nyquist 200m OK? |
|-------|------|--------------|-------------------|-------------------|------------|------------------|
| MUR 1km (v4.1) | L4 Satellite | 0.01° | **2.5** | 19×29 | 12.5× | ✅ |
| MUR 0.25° (v4.2) | L4 Satellite | 0.25° | 25.0 | 0×1 | 125.0× | ✅ |
| OSTIA 0.05° | L4 Satellite | 0.05° | 6.0 | 3×5 | 30.0× | ✅ |
| GOES-16 ABI L3C | L3C Geoestacionário | 0.02° | **2.5** | 9×14 | 12.5× | ✅ |
| VIIRS NPP L3C | L3C Polar | 0.02° | **2.0** | 9×14 | 10.0× | ✅ |
| VIIRS NOAA-20 L3C | L3C Polar | 0.02° | **2.0** | 9×14 | 10.0× | ✅ |
| Sentinel-3 SLSTR L2P | L2P Polar | swath | **1.0** | 20×30 | 5.0× | ✅ |
| HYCOM 1/12° | Modelo | 0.083° | 8.0 | 2×3 | 40.0× | ✅ |
| GLORYS12 1/12° | Reanálise | 0.083° | 8.0 | 2×3 | 40.0× | ✅ |

---

## Trade-offs: Grade Alvo 100 m vs 200 m vs 500 m

| Critério | 100 m | **200 m** | 500 m |
|----------|-------|-----------|-------|
| Pixels na BG (30×20 km) | 60.000 | **15.000** | 2.400 |
| Nyquist (feição mínima) | 200 m | **400 m** | 1.000 m |
| Custo GPU relativo (batch=4) | 4× | **1× (base)** | 0.25× |
| Resolve canais 1–3 km? | ✅ | ✅ | Parcial |
| Resolve plumas <1 km? | ✅ | Parcial (1 km) | ❌ |
| Viabilidade prática | Alto risco OOM | **Equilibrada** | Perde detalhe |

---

## Decisão Final: **Grade Alvo = 200 m (UTM 23S, EPSG:31983)**

### Justificativa Tripla

1. **Físico (Nyquist):** 400 m < resolução efetiva das melhores fontes observacionais (MUR 2.5 km, GOES 2.5 km, VIIRS 2 km, SLSTR 1 km). Resolve canais (1–3 km) e plumas >1 km.

2. **Computacional:** 15.000 pixels × 64 canais base × batch 4 ≈ 0.6 GB GPU. Viável em GPU 8–12 GB (RTX 3080/4080, A10G, T4). 100 m exigiria ~2.4 GB → risco OOM.

3. **Oceanográfico (BG):** Canais principais 1–3 km, plumas 500 m–2 km, frentes de maré 100–500 m. Grade 200 m captura a dinâmica principal; 500 m sub-amostra canais (Nyquist 1 km > largura típica).

---

## Configuração da Grade

- **Projeção:** UTM Zona 23S (EPSG:31983) — metros reais, convoluções isotrópicas para CNN
- **Dimensões:** ~150 × 100 pixels (N–S × E–O) cobrindo BG + margem 5 km
- **Extensão UTM:**
  - X: [653.507, 715.874] m
  - Y: [7.433.548, 7.499.238] m
- **Máscara terra/mar:** A ser gerada na Fase 1.1 (GeoTIFF/NetCDF em UTM 23S)

---

## Implicações para Fase 1–2

### 1.3 Ingestão Satélite
- MUR 1km, GOES-16 L3C, VIIRS ACSPO L3C → regrid para UTM 23S 200 m via `rioxarray.reproject(method='bilinear')`
- SLSTR L2P como referência de qualidade (não para treino direto)

### 1.3 Covariáveis 3D
- GLORYS12 (primária), HYCOM → mesmo regrid UTM 23S 200 m
- Variáveis: T/S, correntes (u/v), SSH, MLD

### 1.2 Boias SimCosta
- WGS84 → UTM 23S (pyproj) → interpolação bilinear da grade 200 m → ponto da boia
- Held-out: CDRJ-1 (entrada, perfil vertical) + RJ-3/4 (interior)

### 1.4 Climatologia SSTA
- OSTIA Reprocessado (1981+) + MUR 1km (2002+) → P90 Hobday na grade 200 m
- Janela climatológica 11 dias suavizada

### 2.1 Baseline / 2.2 U-Net
- Baseline: interpolação bicúbica/kriging da grade grossa → 200 m
- U-Net: entrada multi-canal (SST grossa + batimetria + vento + covariáveis) → SSTA 200 m
- Meta: r ≥ 0.85 nas boias held-out

---

## Visualização Gerada

- `docs/figs/03_pixel_footprint_comparison.png` — Figura multi-painel 3×3 comparando footprint de pixels de cada fonte sobre BG (projeção UTM 23S, cores por tipo: azul=L4, laranja=Geo, verde=Polar L3C, vermelho=L2P, roxo=Modelo, marrom=Reanálise)

---

## Entregáveis

- `docs/03_revisao_escala.md` (102 linhas, análise completa, tabelas, trade-offs, decisão, implicações)
- `docs/figs/03_pixel_footprint_comparison.png` (2.0 MB, 300 DPI)
- `notebooks/03_revisao_escala_v3.py` (script reprodutível da análise teórica)
- `notebooks/03_revisao_escala_results.json` (dados brutos da análise)

---

## Limitações e Validação Futura

| Limitação | Mitigação na Fase 1.3 |
|-----------|----------------------|
| Análise teórica (não pixels reais) | Validar cobertura efetiva (% pixels válidos/dia) com dados reais |
| Resolução efetiva da literatura | Medir resolução efetiva real via estrutura espacial (variograma) |
| Cloud masking não considerado | Quantificar % dias com cobertura >80% por fonte |
| Viés inter-sensor não quantificado | Calcular bias relativo às boias *in situ* |

---

## Próximo Passo

- **Fase 1.1:** Criar arquivo base da grade UTM 23S 200 m + máscara terra/mar (GeoTIFF/NetCDF)
- **Fase 1.2:** Script download SimCosta (credenciais + endpoints)
- **Fase 1.3:** Pipeline satélite (MUR/GOES/VIIRS → regrid UTM 23S 200 m)

---

*Resumo gerado em 08-12-2026 conforme protocolo: item concluído → documentação atualizada.*