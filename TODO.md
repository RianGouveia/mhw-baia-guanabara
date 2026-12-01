# Plano de Ação — Piloto Baía de Guanabara

## Fase 0: Nivelamento Conceitual e Espacial (Imediato — Sem Código de Modelo)
*Objetivo: Entender a relação entre o tamanho dos pixels dos satélites e a geometria da Baía de Guanabara antes de baixar ou processar bases completas.*

- [ ] **0.1 Estudo de Conceitos (Rian & Yan):** Documentar em `docs/00_conceitos_base.md` a diferença entre campo *gridded* (tamanho de pixel vs. grade de destino) e a diferença matemática/física entre interpolação simples (bicúbica/kriging) e *downscaling* via rede neural.
- [ ] **0.2 Mapeamento de Fontes (`@bolsista1`):** Listar em `docs/01_fontes_dados.md` as resoluções espaciais e temporais nativas de MUR (0,25° e 1 km), OSTIA (0,05°), GOES-16 ABI SST e reanálises (HYCOM / GLORYS12).
- [ ] **0.3 Levantamento In Situ (`@bolsista2`):** Mapear as estações/boias do SimCosta dentro ou na entrada da Baía de Guanabara (coordenadas, período disponível e verificar existência de sensores em profundidade ou campanhas de CTD).
- [ ] **0.4 Revisão de Escala:** Comparar visualmente o tamanho dos pixels das fontes mapeadas frente aos ~30 km da BG para definir a resolução ideal da grade alvo (100 m a 500 m).

---

## Fase 1: Engenharia de Dados e Pré-processamento (Meta: até Jan/2027)
*Objetivo: Entregar ≥ 1 ano de dados pareados (satélite + boia) limpos e padronizados.*

- [ ] **1.1 Definição da Grade:** Criar arquivo base da grade regular da BG (ex: 200 m) com máscara terra/mar.
- [ ] **1.2 Ingestão SimCosta:** Criar notebook/script para baixar, limpar (*gaps* e *outliers*) e padronizar séries temporais das boias.
- [ ] **1.3 Ingestão Satélite:** Criar pipeline de recorte para a área da BG dos produtos selecionados na Fase 0.
- [ ] **1.4 Climatologia e SSTA:** Calcular a climatologia de referência e gerar os campos de anomalia (SSTA) em formato NetCDF.
- [ ] **1.5 Pareamento:** Alinhar temporal e espacialmente os dados de satélite e boias (separando conjunto de treino e conjunto *held-out* para validação).

---

## Fase 2: Modelagem de Downscaling (Meta: Fev–Abr/2027)
*Objetivo: Treinar a U-Net e validar frente à meta de precisão ≥ 85%.*

- [ ] **2.1 Baseline:** Implementar interpolação simples (bicúbica/kriging) para servir de linha de base de erro.
- [ ] **2.2 Modelo Principal (U-Net):** Estruturar e treinar a U-Net (satélite baixa resolução -> grade BG alta resolução calibrada com boias).
- [ ] **2.3 Benchmark Generativo:** Testar GAN condicional (pix2pix/SRGAN) para comparação de desempenho com a U-Net.
- [ ] **2.4 Avaliação:** Calcular RMSE e Correlação de Pearson nas boias *held-out* e documentar o atingimento (ou gap) da meta de 85%.

---

## Fase 3: Detecção de Ondas de Calor e Entrega
- [ ] **3.1 Algoritmo de Hobday:** Aplicar limiar de percentil 90 com duração ≥ 5 dias sobre a série SSTA *downscaled*.
- [ ] **3.2 Catálogo de Eventos:** Classificar eventos detectados (moderada, forte, severa, extrema) e gerar relatório técnico final.
- [ ] *(Em aberto)* Avaliar viabilidade de extensão para subsuperfície (HYCOM/GLORYS12) conforme disponibilidade de perfis verticais.