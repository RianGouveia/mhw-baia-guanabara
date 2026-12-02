# Conceitos Fundamentais: Resolução Espacial, Gradeamento, Interpolação vs. Downscaling

> **Contexto:** Fase 0 do projeto de downscaling de SST para detecção de Ondas de Calor Marinhas (MHW) na Baía de Guanabara (BG).
> **Objetivo:** Estabelecer base conceitual rigorosa antes de qualquer implementação de código.

---

## 1. Campos Gridded (Gradeados) e Resolução Espacial

### 1.1 O que é um campo gridded?

Um **campo gridded** (ou gradeado) é uma representação discreta de uma variável contínua no espaço (e/ou tempo), definida sobre uma malha regular ou irregular de pontos. No contexto de dados de satélite e modelos oceânicos:

- **Variável:** Temperatura da Superfície do Mar (SST), SSTA (anomalia), clorofila, etc.
- **Grade:** Conjunto ordenado de coordenadas (lat, lon) onde a variável é amostrada/definida.
- **Pixel (ou célula de grade):** A unidade elementar da grade, associada a um valor único da variável.

### 1.2 Tamanho do pixel vs. Resolução efetiva

| Conceito | Definição | Implicação Prática |
|----------|-----------|-------------------|
| **Tamanho do pixel (grid spacing)** | Distância entre centros de células adjacentes (ex: 0.25° ≈ 25 km, 1 km, 100 m) | Define a **menor escala espacial resolvida** pela grade. |
| **Resolução efetiva (effective resolution)** | Menor escala na qual o sinal real é distinguível do ruído; tipicamente 2–4× o tamanho do pixel (teorema de Nyquist-Shannon aplicado a campos 2D) | Um produto de 1 km **não resolve** feições de 1 km; resolve feições ≥ 2–4 km. |
| **Resolução nativa do sensor** | Determinada pela órbita, abertura do instrumento, processamento de nível (L2, L3, L4) | Produtos L4 (análise/assimilação) podem ter grade fina mas resolução efetiva grosseira. |

**Regra prática para a BG:** A Baía tem ~30 km de extensão. Um pixel de 1 km fornece ~30 pixels na direção longa — **insuficiente** para capturar gradientes costeiros, plumas de rios, circulação interna e frentes térmicas sub-mesoscalas. Daí a necessidade de grade alvo entre **100 m e 500 m** (60–300 pixels na extensão total).

### 1.3 Grade de destino (target grid)

A **grade de destino** é a malha regular de alta resolução sobre a qual queremos estimar a variável (SSTA) para toda a BG.

- **Projeção recomendada:** WGS84 / EPSG:4326 (lat/lon geodésico) — compatível com produtos de satélite e dados de boias.
- **Resolução alvo:** 100–500 m (definida na tarefa 0.4 após análise comparativa).
- **Extensão:** Bounding box que cubra a BG + margem de buffer (ex: 1–2 km) para evitar efeitos de borda.
- **Máscara terra/mar:** Essencial — a grade deve distinguir células oceânicas de terrestres para evitar interpolação sobre terra.

---

## 2. Interpolação vs. Downscaling: Diferença Matemática e Física

### 2.1 Interpolação Espacial (Simple Spatial Interpolation)

**Definição:** Estimativa de valores em locais não amostrados baseada **apenas** na informação espacial dos vizinhos imediatos na mesma grade/imagem.

**Métodos comuns:**
- **Vizinho mais próximo (nearest neighbor):** Copia o valor do pixel mais próximo. Preserva valores originais mas cria degraus artificiais.
- **Bilinear / Bicúbica:** Ajusta polinômios de grau 1 ou 3 aos vizinhos. Suaviza o campo, **atenuando gradientes e variância de alta frequência**.
- **Kriging / Gaussiano:** Interpolação geoestatística ótima (linear, não-viesada, variância mínima) assumindo um variograma. Melhor que bicúbica mas ainda **limitado pela informação contida na grade grossa**.

**Limitação fundamental (Teorema da Amostragem):**
> A interpolação **não pode criar informação** que não esteja contida na amostragem original. Se a grade grossa tem pixels de 1 km, a interpolação para 100 m apenas **redistribui** a mesma informação em células menores — o campo resultante tem aparência de alta resolução mas **não possui variabilidade real em escalas < 2–4 km**.

**Matematicamente:** Seja $T_c(\mathbf{x})$ o campo grosso (resolução $\Delta_c$) e $T_f(\mathbf{x})$ o campo fino (resolução $\Delta_f \ll \Delta_c$). A interpolação é um operador linear $\mathcal{I}$ tal que:
$$ T_f^{\text{interp}}(\mathbf{x}) = \mathcal{I}[T_c](\mathbf{x}) $$
O espectro de potência de $T_f^{\text{interp}}$ **decai para zero** em ondas curtas ($k > \pi/\Delta_c$), ao passo que o campo real $T_f$ tem energia nessas escalas.

### 2.2 Downscaling Estatístico / Dinâmico (Statistical / Dynamical Downscaling)

**Definição:** Estimativa de campos de alta resolução usando **informação adicional** além dos vizinhos espaciais imediatos — tipicamente:
- **Preditores de grande escala** (campos grossos de satélite, reanálise, modelo numérico)
- **Preditores locais / físicos** (batimetria, distância à costa, tipo de fundo, ventos locais, correntes de maré)
- **Dados de verdade terreno (ground truth)** — boias *in situ*, perfis CTD, campanhas

**Downscaling via Rede Neural (Deep Learning Downscaling):**
- Aprende um mapeamento **não-linear** $\mathcal{F}_\theta$: 
  $$ \hat{T}_f(\mathbf{x}, t) = \mathcal{F}_\theta\big( T_c(\mathbf{x}, t), \mathbf{X}_{\text{aux}}(\mathbf{x}), \mathbf{B}(t) \big) $$
  onde $\mathbf{X}_{\text{aux}}$ são covariáveis estáticas (batimetria, máscara terra/mar, distância à foz) e $\mathbf{B}(t)$ são séries temporais das boias.
- A rede **infere** variabilidade de sub-pixel baseada em padrões aprendidos da relação entre grande escala + forçantes locais + observações pontuais.
- **Não é interpolação:** A rede pode gerar estruturas (frentes, redemoinhos, plumas) **ausentes na entrada grossa**, desde que sejam consistentes com a física aprendida e os dados de treino.

### 2.3 Comparação Sintética

| Aspecto | Interpolação (Bicúbica/Kriging) | Downscaling (Rede Neural / Estatístico) |
|---------|----------------------------------|------------------------------------------|
| **Entrada** | Apenas campo grosso $T_c$ | Campo grosso + covariáveis físicas + dados *in situ* |
| **Informação de alta frequência** | Zero (suaviza) | Recuperada / gerada via aprendizado |
| **Gradientes costeiros** | Subestimados (borrados) | Preservados / sharpened se batimetria/costa informam |
| **Variância espacial** | Reduzida (over-smoothing) | Próxima da real (se bem treinado) |
| **Extrapolação temporal** | Não aplica (apenas espacial) | Sim — aprende dinâmica espaço-temporal |
| **Validação necessária** | Erro de interpolação (leave-one-out) | **Generalização em boias *held-out*** (fora do treino) |
| **Custo computacional (inferência)** | Negligenciável | Moderado (GPU) mas trivial para BG |
| **Papel no projeto** | **Baseline (Fase 2.1)** | **Modelo principal (Fase 2.2)** |

---

## 3. Aplicação Específica à Baía de Guanabara

### 3.1 Geometria e escalas características da BG

| Feição | Escala horizontal típica | Relevância para SST |
|--------|-------------------------|---------------------|
| Extensão total (N-S) | ~30 km | Define domínio da grade alvo |
| Largura média | ~10–15 km | Gradientes transversais fortes |
| Canais principais | 1–3 km | Advecção de água fria/quente |
| Plumas de rios (Carioca, Iguaçu, etc.) | 100 m – 2 km | Frentes térmicas e halinas agudas |
| Redemoinhos/sub-mesoscalas | 500 m – 5 km | Variabilidade de SST não resolvida por satélite |
| Batimetria | 0–50 m (rasa) |forte acoplamento ar-mar, ressurgência local |

### 3.2 Por que interpolação falha na BG?

1. **Gradientes costeiros:** A transição mar-terra e a batimetria rasa criam gradientes de SST de > 1°C em < 500 m. Interpolação de 1 km → 100 m **borra** essas fronteiras.
2. **Plumas fluviais:** Têm largura de centenas de metros. Pixel de 1 km **média** a pluma com água ambiente, apagando o sinal.
3. **Circulação de maré/vento:** Gera variabilidade sub-diária e sub-mesoscalar que satélites L4 (diários) não capturam. Boias *in situ* capturam — a rede neural deve aprender a relacionar forçantes (vento, maré) com resposta térmica local.

### 3.3 O que o downscaling neural deve aprender (Target Mapping)

| Entrada (Coarse + Auxiliar) | Saída Esperada (Fine, 100–500 m) |
|----------------------------|----------------------------------|
| SST grossa (MUR 1 km / OSTIA 6 km) | Campo SSTA de alta resolução com frentes costeiras nítidas |
| Batimetria (GEBCO / DHN) | Modulação da SST por profundidade (água mais fria em canais) |
| Máscara terra/mar + distância à costa | Gradientes costeiros realísticos |
| Vento (ERA5 / GOES) + Maré (modelo) | Variabilidade diurna e de maré (resfriamento noturno, mistura) |
| Séries temporais de boias (SimCosta) | **Calibração/ancoragem** — corrige viés sistemático do satélite |

---

## 4. Implicações para o Design do Projeto

1. **Grade alvo (100–500 m)** não é arbitrariedade — é a **menor resolução** que começa a resolver plumas e canais. A tarefa 0.4 definirá o valor exato.
2. **Variável alvo = SSTA (anomalia)**, não SST absoluta. Remove sinal sazonal/climatológico, foca no downscaling da **variabilidade anômala** (MHW).
3. **Baseline obrigatório:** Interpolação bicúbica/kriging da grade grossa para a grade fina (Fase 2.1). Qualquer rede neural deve **superar** esse baseline em RMSE e correlação nas boias *held-out*.
4. **Validação rigorosa:** Separação espacial/temporal estrita de boias para treino vs. teste. Métricas: RMSE, Pearson $r$, viés, e *skill score* relativo à interpolação.
5. **Meta de 85% de precisão:** Interpretada como correlação de Pearson $r \ge 0.85$ nas boias *held-out* para SSTA downscaled vs. observado.

---

## 5. Referências Conceituais

- **Hobday et al. (2016):** *A hierarchical approach to defining marine heatwaves*. Prog. Oceanogr. — Critério MHW (P90, ≥5 dias).
- **Wilks (2011):** *Statistical Methods in the Atmospheric Sciences* — Downscaling estatístico, validação cruzada.
- **Vannitsem et al. (2021):** *Statistical postprocessing of ensemble forecasts* — Analogias com downscaling de SST.
- **Bailey & McGreevy (2022):** *Deep learning for spatial downscaling of climate variables* — U-Net, SRGAN, perda perceptual.
- **SimCosta / PNBOIA:** Metadados das boias — frequência, sensores, controle de qualidade.

---

## 6. Próximos Passos (Fase 0)

| Tarefa | Responsável | Entregável |
|--------|-------------|------------|
| 0.2 Mapeamento de Fontes | @bolsista1 | `docs/01_fontes_dados.md` com tabelas de resolução nativa/temporal |
| 0.3 Levantamento In Situ | @bolsista2 | `docs/02_boias_simcosta.md` com coordenadas, período, variáveis |
| 0.4 Revisão de Escala | Equipe | Decisão documentada da resolução alvo (100, 200, 500 m) com justificativa visual/quantitativa |

---

> **Nota:** Este documento é a base conceitual. Nenhum código de modelo deve ser escrito antes da conclusão da Fase 0 (tarefas 0.1–0.4 marcadas como concluídas no `TODO.md`).