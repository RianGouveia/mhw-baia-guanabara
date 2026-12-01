# Contexto e Regras do Projeto — Downscaling de SST (Baía de Guanabara)

## Objetivo Geral
Detectar e classificar Ondas de Calor Marinhas (Marine Heatwaves - MHW) na Baía de Guanabara (BG), RJ, utilizando redes neurais para fazer o *downscaling* espacial da Temperatura da Superfície do Mar (SST) de satélites, calibrado com dados *in situ* de boias.

## O Problema Central (Atenção Crítica)
- A Baía de Guanabara tem ~30 km de extensão.
- Produtos de satélite possuem resolução espacial grosseira para essa escala (ex: MUR a 0,25° / ~25 km ou 1 km; OSTIA a 0,05° / ~6 km).
- As boias do SimCosta possuem alta resolução temporal, mas são pontos esparsos no espaço.
- **Regra de Ouro:** Não gerar código de redes neurais complexas antes de concluir a **Fase 0** (estudo de escala espacial, gradeamento e diferença entre interpolação e *downscaling* real).

## Definições Técnicas Obrigatórias
- **Grade Alvo:** Grade regular de alta resolução para a BG (entre 100 m e 500 m).
- **Variável de Interesse:** SSTA (Anomalia de SST) calculada sobre uma climatologia de referência, e não apenas SST absoluta.
- **Critério de Onda de Calor (Hobday et al., 2016):** SSTA acima do percentil 90 por uma duração mínima de 5 dias consecutivos. Classificação em moderada, forte, severa ou extrema.
- **Validação:** Métricas de RMSE e Correlação de Pearson contra boias separadas para teste (*held-out*), buscando meta de precisão ≥ 85%.

## Diretrizes para Agentes de IA (Kilo Code)
1. **Sem código prematuro:** Enquanto a Fase 0 no `TODO.md` não estiver concluída, atue apenas como tutor conceitual e organizador de documentação em `docs/`.
2. **Estado do Projeto:** Sempre consulte o `TODO.md` antes de sugerir o próximo passo. Atualize o `TODO.md` quando uma tarefa for concluída.
3. **Padrão Técnico (Fases Futuras):** Priorize Python com `xarray`, `netCDF4`, `pandas`, `geopandas` e `pytorch`/`tensorflow`. Mantenha coordenadas padronizadas (WGS84 / EPSG:4326).