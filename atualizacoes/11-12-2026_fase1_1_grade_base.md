# 11-12-2026 — Fase 1.1: Grade Base da Baía de Guanabara

## Status: ✅ Concluído

## O que foi feito
- Criada grade regular 200m UTM 23S (EPSG:31983) cobrindo a Baía de Guanabara + margem de 5 km
- Dimensões: 313 × 330 pixels (103.290 células)
- Bbox ajustado para múltiplos de 200m: X=[653400, 716000], Y=[7433400, 7499400]
- Gerada máscara terra/mar via rasterização do GSHHG (escala intermediate) com buffer de 100m
- Máscara segue convenção CF: 1=mar, 0=terra, -128=nodata
- Salvo em NetCDF-4 CF-1.8 compliant com compressão zlib nível 4
- Criado módulo reutilizável `src/data/grid.py` e notebook de validação

## Decisão Principal
- **Grade alvo confirmada em 200m UTM 23S** (conforme Fase 0.4), com bbox expandido para múltiplos limpos de 200m
- **Fonte da costa**: GSHHG via cartopy (sem dependência de arquivos externos)
- **Formato**: NetCDF CF-compliant para interoperabilidade com xarray/rioxarray nas próximas fases

## Entregáveis
- `data/processed/grid_bg_200m_utm23s.nc` — Grade base com máscara (418 KB)
- `docs/figs/11_grade_base_mask.png` — Visualização da máscara
- `docs/11_grade_base.md` — Documentação técnica completa
- `src/data/grid.py` — Módulo Python com funções: `create_target_grid()`, `get_coastline_gshhg()`, `create_land_sea_mask()`, `save_grid_netcdf()`
- `notebooks/11_criar_grade_base.ipynb` — Notebook de execução e validação

## Próximo Passo
- Fase 1.2: Ingestão SimCosta — Baixar, limpar e padronizar séries temporais das boias

## Riscos/Observações
- Máscara mostra 42,5% mar / 57,5% terra — consistente com geometria da BG (estreita, com muita terra ao redor)
- Zero pixels nodata (-128) — grade totalmente preenchida pela máscara
- Dtype lido como float32 pelo xarray devido ao _FillValue=-128 (comportamento esperado); armazenado como int8 no disco
- Dependência cartopy baixou GSHHG automaticamente na primeira execução (~50 MB)