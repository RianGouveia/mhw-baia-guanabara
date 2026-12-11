# Grade Base da Baía de Guanabara — 200m UTM 23S (EPSG:31983)

> **Fase 1, Tarefa 1.1** — Criação da grade regular de alta resolução com máscara terra/mar.
> **Status:** ✅ Concluído
> **Data:** 2026-12-11

---

## Especificação da Grade

| Parâmetro | Valor |
|-----------|-------|
| **Projeção** | UTM Zona 23S (EPSG:31983) |
| **Resolução** | 200 m |
| **Dimensões** | 313 × 330 pixels (x × y) |
| **Total de células** | 103.290 |
| **Formato** | NetCDF-4 (CF-1.8 compliant) |
| **Compressão** | zlib level 4, chunks (64, 64) |

---

## Extensão Espacial (UTM 23S)

### Bbox Original (Fase 0.4)
- **X**: [653.507, 715.874] m
- **Y**: [7.433.548, 7.499.238] m

### Bbox Ajustado (múltiplos de 200m)
- **X_min**: 653.400 m
- **X_max**: 716.000 m
- **Y_min**: 7.433.400 m
- **Y_max**: 7.499.400 m

### Coordenadas dos Centros dos Pixels
- **X**: 653.500 → 715.900 m (passo 200m)
- **Y**: 7.433.500 → 7.499.300 m (passo 200m)

> **Nota:** Grade ligeiramente expandida (~3 km em cada direção) para garantir cobertura completa da BG + margem de 5 km, conforme recomendado na Fase 0.4.

---

## Variáveis no NetCDF

| Variável | Tipo | Dimensões | Descrição |
|----------|------|-----------|-----------|
| `x` | float64 | (313,) | Coordenada Easting (m), centro dos pixels |
| `y` | float64 | (330,) | Coordenada Northing (m), centro dos pixels |
| `crs` | int32 | () | Grid mapping variable (EPSG:31983) |
| `land_sea_mask` | int8 | (330, 313) | Máscara: 1=mar, 0=terra, -128=nodata |

---

## Atributos da Máscara (`land_sea_mask`)

| Atributo | Valor |
|----------|-------|
| `long_name` | "Land-sea mask (1=sea, 0=land)" |
| `flag_values` | [0, 1] (int8) |
| `flag_meanings` | "land sea" |
| `_FillValue` | -128 (int8) |
| `grid_mapping` | "crs" |
| `description` | "Máscara terra/mar da Baía de Guanabara. 1=mar, 0=terra, -128=nodata (fora do domínio)" |

---

## Estatísticas da Máscara

| Classe | Contagem | Porcentagem |
|--------|----------|-------------|
| **Mar (1)** | 43.901 | 42,5% |
| **Terra (0)** | 59.389 | 57,5% |
| **Nodata (-128)** | 0 | 0,0% |

---

## Metodologia

1. **Grade**: Criada com `numpy.arange` centrada em múltiplos de 200m, alinhada ao bbox ajustado.
2. **Costa**: Obtida do GSHHG (Global Self-consistent Hierarchical High-resolution Geography) via `cartopy.feature.GSHHSFeature` com escala `'i'` (intermediate) e níveis 1 (terra) e 2 (lagos).
3. **Reprojeção**: Costa convertida de WGS84 (EPSG:4326) para UTM 23S (EPSG:31983) via `geopandas`.
4. **Buffer**: Aplicado buffer de 100m nos polígonos de terra antes da rasterização para evitar furos na máscara.
5. **Rasterização**: Usado `rasterio.features.rasterize` com `all_touched=True` para garantir cobertura completa das bordas.
6. **Inversão**: Valores invertidos para convenção CF (1=mar, 0=terra).

---

## Arquivos Gerados

| Arquivo | Descrição |
|---------|-----------|
| `data/processed/grid_bg_200m_utm23s.nc` | Grade base NetCDF com máscara |
| `docs/figs/11_grade_base_mask.png` | Visualização da máscara terra/mar |
| `src/data/grid.py` | Módulo Python reutilizável |
| `notebooks/11_criar_grade_base.ipynb` | Notebook de execução e validação |

---

## Validação

- ✅ NetCDF abre corretamente com `xarray.open_dataset`
- ✅ CRS = EPSG:31983 presente nas variáveis e atributos globais
- ✅ Dimensões: x=313, y=330
- ✅ Resolução: 200m confirmada em ambos eixos
- ✅ Coordenadas são múltiplos de 200m (+100m offset para centros)
- ✅ Máscara: valores 0 (terra), 1 (mar), -128 (nodata)
- ✅ Atributos CF-1.8 completos (flag_values, flag_meanings, grid_mapping)
- ✅ Plot visual confirma máscara correta na BG
- ✅ Arquivo comprimido: ~418 KB

---

## Uso em Fases Subsequentes

### Fase 1.3 (Ingestão Satélite)
```python
import xarray as xr
grid = xr.open_dataset('data/processed/grid_bg_200m_utm23s.nc')
# Regrid produtos satélite para esta grade via rioxarray.reproject(method='bilinear')
```

### Fase 1.5 (Pareamento Boias)
```python
# Interpolação bilinear da grade 200m → ponto da boia
sst_buoy = grid.sst.interp(x=buoy_x, y=buoy_y, method='linear')
```

### Fase 2 (Modelagem U-Net)
```python
# Grade define shape de entrada/saída: (330, 313, n_channels)
# Máscara usada para loss masking (ignorar pixels de terra)
```

---

## Próximos Passos

- [x] **1.1** Grade base concluída
- [ ] **1.2** Ingestão SimCosta (boias)
- [ ] **1.3** Ingestão Satélite (MUR, GOES-16, VIIRS, OSTIA)
- [ ] **1.4** Climatologia e SSTA
- [ ] **1.5** Pareamento satélite-boia

---

## Referências

- Fase 0.4: `docs/03_revisao_escala.md`
- GSHHG: https://www.soest.hawaii.edu/pwessel/gshhg/
- CF Conventions: http://cfconventions.org/
- AGENTS.md / TODO.md do projeto