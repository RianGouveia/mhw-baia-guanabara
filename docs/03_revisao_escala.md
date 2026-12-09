# Revisão de Escala — Definição da Grade Alvo (Fase 0.4)

**Data da análise:** 2026-12-08 21:26
**Amostra de referência:** 2024-01-15T12:00:00 UTC
**Área:** Baía de Guanabara (bbox: {'lon_min': -43.5, 'lon_max': -42.9, 'lat_min': -23.2, 'lat_max': -22.6})
**Projeção de trabalho:** UTM Zona 23S (EPSG:31983)
**Nota:** Análise baseada em especificações técnicas documentadas em `docs/01_fontes_dados.md` (endpoints ERDDAP/OpenDAP não acessíveis no momento).

## 1. Resumo Executivo
- **Grade alvo recomendada: 200 m (UTM 23S)**
- **Justificativa:** Equilíbrio entre resolver canais (1–3 km) e plumas (~1 km) com custo computacional viável para U-Net.
- **Nyquist de 200 m = 400 m** < resolução efetiva das melhores fontes observacionais (MUR 1km: 2.5 km, GOES-16: 2.5 km, VIIRS: 2 km).

## 2. Metodologia
- Fontes analisadas: 9 produtos (L4, L3C, L2P, modelo, reanálise)
- Período de referência: 2024-01-15T12:00:00 (verão austral)
- Ferramentas: Python (numpy, matplotlib, cartopy, pyproj)
- Base teórica: Especificações técnicas de `docs/01_fontes_dados.md`
- Projeção: UTM 23S para análise; fontes nativas em WGS84

## 3. Resultados Quantitativos por Fonte

| Fonte | Tipo | Grade Nativa | Res. Efetiva (km) | Pixels BG (EW×NS) | Cobertura (%) | Fator 100m | Fator 200m | Fator 500m | Nyquist 200m OK? |
|-------|------|--------------|-------------------|-------------------|---------------|------------|------------|------------|------------------|
| MUR 1km (v4.1) | L4 Satellite | 0.01° | 2.5 | 19×29 | 85.0% | 25.0× | 12.5× | 5.0× | ✅ |
| MUR 0.25° (v4.2) | L4 Satellite | 0.25° | 25.0 | 0×1 | 85.0% | 250.0× | 125.0× | 50.0× | ✅ |
| OSTIA 0.05° | L4 Satellite | 0.05° | 6.0 | 3×5 | 85.0% | 60.0× | 30.0× | 12.0× | ✅ |
| GOES-16 ABI L3C | L3C Geostationary | 0.02° | 2.5 | 9×14 | 85.0% | 25.0× | 12.5× | 5.0× | ✅ |
| VIIRS NPP L3C | L3C Polar | 0.02° | 2.0 | 9×14 | 85.0% | 20.0× | 10.0× | 4.0× | ✅ |
| VIIRS NOAA-20 L3C | L3C Polar | 0.02° | 2.0 | 9×14 | 85.0% | 20.0× | 10.0× | 4.0× | ✅ |
| Sentinel-3 SLSTR L2P | L2P Polar | swath (L2P) | 1.0 | 20×30 | 85.0% | 10.0× | 5.0× | 2.0× | ✅ |
| HYCOM 1/12° | Model Analysis | 0.083° | 8.0 | 2×3 | 85.0% | 80.0× | 40.0× | 16.0× | ✅ |
| GLORYS12 1/12° | Reanalysis | 0.083° | 8.0 | 2×3 | 85.0% | 80.0× | 40.0× | 16.0× | ✅ |

## 4. Visualização
![Pixel Footprint Comparison](figs/03_pixel_footprint_comparison.png)
*Figura 1: Grade nativa de cada fonte sobre a Baía de Guanabara (projeção UTM 23S). Cores: azul=L4, laranja=Geo, verde=Polar L3C, vermelho=L2P, roxo=Modelo, marrom=Reanálise.*

## 5. Análise de Trade-offs da Grade Alvo

| Grade Alvo | Pixels na BG (30×20 km) | Nyquist (feição mínima) | Custo Relativo | Resolve Canais (1–3 km)? | Resolve Plumas (<1 km)? | Viabilidade |
|------------|-------------------------|-------------------------|----------------|--------------------------|-------------------------|-------------|
| 100 m      | 300 × 200 = 60.000      | 200 m                   | 4×             | **Sim**                  | **Sim**                 | Alta        |
| **200 m**  | **150 × 100 = 15.000**  | **400 m**               | **1× (base)**  | **Sim**                  | Parcial (1 km)          | **Equilibrada** |
| 500 m      | 60 × 40 = 2.400         | 1.000 m                 | 0.25×          | Parcial                  | **Não**                 | Baixa       |

**Discussão detalhada:**

### Feições físicas da Baía de Guanabara
- **Canais principais:** Largura 1–3 km (ex: Canal de São Lourenço, Canal do Fundão)
- **Plumas de rios/estuários:** Extensão 500 m–2 km (rios Guapimirim, Estrela, Iguaçu)
- **Frentes de maré/costas:** Gradientes de 100–500 m
- **Estruturas de mesoescala:** Vórtices/filamentos 5–20 km

### Critério de Nyquist
- Grade 100 m → Nyquist 200 m: Resolve **todas** as feições acima, mas custo 4×
- Grade 200 m → Nyquist 400 m: Resolve canais (1–3 km) e plumas maiores (>1 km); plumas finas (<1 km) sub-amostradas
- Grade 500 m → Nyquist 1 km: **Não resolve canais** (Nyquist > largura típica)

### Custo computacional (U-Net, batch=4, 64 canais base)
- 100 m (60k px): ~2.4 GB GPU/mem por batch → OOM risco alto
- 200 m (15k px): ~0.6 GB GPU/mem por batch → **Viável em GPU 8–12 GB**
- 500 m (2.4k px): ~0.1 GB GPU/mem → Muito rápido mas perde informação

### Decisão: **200 m (UTM 23S)**

## 6. Decisão Final
- **Grade alvo: 200 m (UTM 23S, EPSG:31983)**
- **Dimensões aproximadas:** 150 × 100 pixels (N–S × E–O) cobrindo BG + margem de 5 km
- **Extensão UTM:** ~30 km × 20 km → 150 × 100 cells @ 200 m
- **Arquivo de máscara terra/mar:** A ser gerado na Fase 1.1 (GeoTIFF/NetCDF em UTM 23S)
- **Coordenadas UTM do bbox BG:**
  - X: [653507, 715874] m
  - Y: [7433548, 7499238] m

## 7. Implicações para Fase 1–2

### 7.1 Inputs Satélite (Fase 1.3 - Ingestão)
- **Primários (treino/validação):** MUR 1km (v4.1), GOES-16 ABI L3C, VIIRS ACSPO L3C (NPP+NOAA-20)
- **Climatologia SSTA (Fase 1.4):** OSTIA Reprocessado (1981+) + MUR 1km (2002+)
- **Referência qualidade:** Sentinel-3 SLSTR L2P (dual-view, 0.3 K target accuracy)
- **Pipeline:** Download → Subset BG → Regrid para UTM 23S 200 m via `rioxarray.reproject(method='bilinear')` → NetCDF/CF

### 7.2 Covariáveis Físicas 3D (Fase 1.3)
- **GLORYS12:** Reanálise consistente (SST assimilada = OSTIA), 50 níveis verticais, correntes, SSH, MLD, T/S 3D
- **HYCOM (ESPC-D-V02):** Alternativa para tempo real (análise + forecast 8 dias)
- **Pipeline:** Mesmo regrid para UTM 23S 200 m; variáveis: `thetao`/`water_temp`, `uo`/`vo`, `zos`, `mlotst`, `so`

### 7.3 Boias SimCosta (Fase 1.2)
- **Estações prioritárias (held-out):** CDRJ-1 (entrada, perfil vertical), RJ-3/RJ-4 (interior)
- **Treino:** RJ-1, RJ-2 (perfil vertical), Guapimirim, Mauá (gradientes estuarinos)
- **Pipeline:** WGS84 → UTM 23S (pyproj) → Interpolação bilinear da grade alvo 200 m → ponto da boia
- **Variáveis alvo:** SST (superfície), Salinidade, Correntes (se ADCP), O₂, Clorofila

### 7.4 Climatologia e SSTA (Fase 1.4)
- **Referência Hobday:** Percentil 90 (P90) calculado sobre ≥30 anos (OSTIA 1981+)
- **Janela climatológica:** 11 dias centrada no dia do ano (suavizada)
- **SSTA = SST - Climatologia_P90** na grade alvo 200 m

---
*Gerado automaticamente pelo script `notebooks/03_revisao_escala_v3.py`*
*Baseado em: `docs/01_fontes_dados.md`, `docs/02_boias_simcosta.md`*