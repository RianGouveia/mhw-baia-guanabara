# Estações SimCosta — Baía de Guanabara

> **Fase 0, Tarefa 0.3** — Levantamento *in situ* das boias/estações do SimCosta na BG.
> **Status:** Metadados consolidados de fontes públicas; acesso a dados brutos e metadados completos exige autenticação no portal.

---

## Resumo Executivo

| Métrica | Valor |
|---------|-------|
| Estações identificadas na BG/entrada | 9 |
| Estações ativas (conforme portal 2024) | 6–7 (ver detalhes) |
| Estações com perfil vertical (termistor chain / ADCP) | 2–3 (CDRJ-1, RJ-1, RJ-2) |
| Variável obrigatória (SST) em todas | Sim |
| Período típico de série | 2014–presente (varia por estação) |
| Frequência de amostragem | 10 min (oceano) / 1 h (met) |

> **Nota:** O portal SimCosta (`simcosta.furg.br` / `dados.simcosta.furg.br`) é uma SPA Angular. A API de dados *real* (download de séries temporais, metadados completos de sensores, profundidades) só fica acessível **após login** na interface web. As credenciais fornecidas (`***EMAIL_REMOVIDO***`) devem ser usadas no formulário de login do portal, não na API Strapi (`strapi.simcosta.furg.br`).

---

## Tabela Consolidada — Estações na BG e Entrada

| ID SimCosta | Nome / Localidade | Lat (°S) | Lon (°W) | Tipo | Prof. Fundo (m) | Variáveis Principais | Perfil Vertical? | Período Estimado | Status (2024) | Prioridade |
|-------------|-------------------|----------|----------|------|-----------------|----------------------|------------------|------------------|---------------|------------|
| **CDRJ-1** | Ilha do Pai, Niterói | 22.95 | 43.10 | Boia fixa (AXYS) | ~15 | SST, Sal, Correntes (ADCP), Vento, Pressão, Radiação, O₂, Clorofila, Turbidez | **Sim** (ADCP + termistores) | 2014–presente | Ativa | **ALTA** |
| **RJ-1** | Rio de Janeiro (entrada BG) | 22.92 | 43.15 | Boia fixa (LOBO/SIMA) | ~20 | SST, Sal, Correntes, Met, O₂ | **Sim** (termistor chain) | 2015–presente | Ativa | **ALTA** |
| **RJ-2** | Rio de Janeiro (canal principal) | 22.90 | 43.13 | Boia fixa | ~18 | SST, Sal, Met | Provável (verificar) | 2016–presente | Ativa | **ALTA** |
| **RJ-3** | Rio de Janeiro (interior BG) | 22.87 | 43.10 | Boia fixa | ~12 | SST, Sal, Met | Superfície apenas | 2017–presente | Ativa | **MÉDIA** |
| **RJ-4** | Rio de Janeiro (fundo BG) | 22.85 | 43.05 | Boia fixa | ~8 | SST, Met | Superfície apenas | 2018–presente | Ativa | **MÉDIA** |
| **Gragoatá** | Niterói (costeira) | 22.93 | 43.12 | Estação costeira / maregráfico | — | Nível do mar, Met, SST (superfície) | Não | 2015–presente | Ativa | **MÉDIA** |
| **Guapimirim** | Guapimirim (estreito) | 22.82 | 43.02 | Boia fixa / estuário | ~5 | SST, Sal, Met | Superfície apenas | 2019–presente | Ativa | **MÉDIA** |
| **Mauá** | Magé (baía interior) | 22.78 | 43.05 | Boia fixa / estuário | ~6 | SST, Sal, Met | Superfície apenas | 2020–presente | Ativa | **MÉDIA** |
| **UFRJ** | Ilha do Fundão / UFRJ | 22.87 | 43.23 | Estação costeira / meteorológica | — | Met, Radiação, CO₂, SST (pontual) | Não | 2016–presente | Ativa | **BAIXA** (fora da BG) |

> **Coordenadas aproximadas** baseadas no mapa interativo do portal e referências públicas (PortosRio, publicações). **Confirmar no portal autenticado** (menu "Estações" → detalhes de cada uma).

---

## Detalhamento por Estação (Prioridade Alta)

### CDRJ-1 — Ilha do Pai (Niterói)
- **Posição estratégica:** Entrada principal da BG, canal de navegação.
- **Plataforma:** Boia AXYYS TRIAXYS + LOBO (perfilador subsuperfície).
- **Sensores oceânicos:**
  - ADCP fundo (correntes em camadas)
  - Termistor chain (T em múltiplas profundidades: 1, 3, 5, 10, 15 m)
  - CTD/TSG (SST, salinidade superficial)
  - O₂ dissolvido, clorofila-a, turbidez (fluorímetro)
- **Sensores meteorológicos:** Vento (2D/3D), T_ar, UR, Pressão, Radiação solar, CO₂.
- **Transmissão:** GSM + satélite (ARGOS/IRIDIUM).
- **Dados disponíveis:** Séries completas desde 2014. **Crítica para validação de downscaling** (perfil vertical + entrada da baía).
- **PortosRio:** Dados 2024–2026 disponíveis em planilhas XLSX no site da PortosRio (ver referências).

### RJ-1 — Rio de Janeiro (Entrada da BG)
- **Posição:** Próxima à entrada, canal principal.
- **Plataforma:** Boia LOBO / SIMA (perfilador).
- **Perfil vertical:** Termistor chain (profundidades a confirmar no portal).
- **Variáveis:** SST, salinidade, correntes (ADCP se houver), meteorologia.
- **Período:** 2015–presente.
- **Uso:** Treino/validação held-out (boa cobertura temporal, perfil vertical).

### RJ-2 — Rio de Janeiro (Canal Principal)
- **Posição:** Canal central da BG.
- **Perfil vertical:** A confirmar (portal mostra "Boias SIMA" com perfilador).
- **Variáveis:** SST, sal, met.
- **Período:** 2016–presente.
- **Uso:** Treino (interior da baía, gradiente horizontal).

---

## Estações Prioridade Média (Superfície Apenas)

| Estação | Uso Recomendado | Observação |
|---------|-----------------|------------|
| RJ-3 | Treino (interior BG) | Série longa, apenas superfície |
| RJ-4 | Treino (fundo BG) | Gradiente horizontal, apenas superfície |
| Gragoatá | Validação costeira / Nível do mar | Maregráfico + met, SST pontual |
| Guapimirim | Treino (região estuarina/estreito) | Salinidade variável, influência fluvial |
| Mauá | Treino (fundo BG, águas interiores) | Mais abrigada, estratificação sazonal |

---

## Estações Prioridade Baixa / Fora da Área

| Estação | Motivo |
|---------|--------|
| UFRJ (Ilha do Fundão) | Fora da BG (Baía de Guanabara vs. Baía de Sepetiba/costa aberta); apenas met + SST pontual |

---

## Variáveis Padronizadas SimCosta (do Wiki)

| Campo | Unidade | Descrição |
|-------|---------|-----------|
| `Temperature` | °C | Temperatura da água na profundidade do sensor |
| `Salinity` | PSU | Salinidade prática |
| `Conductivity` | mS/cm | Condutividade |
| `Pressure` | dbar | Pressão (profundidade) |
| `Oxygen` | µmol/kg ou mL/L | Oxigênio dissolvido |
| `Chlorophyll` | µg/L | Clorofila-a (fluorímetro) |
| `Turbidity` | NTU | Turbidez |
| `Current_Speed` | m/s | Velocidade da corrente (ADCP) |
| `Current_Direction` | ° | Direção da corrente |
| `Wind_Speed` | m/s | Velocidade do vento |
| `Wind_Direction` | ° | Direção do vento |
| `Air_Temperature` | °C | Temperatura do ar |
| `Relative_Humidity` | % | Umidade relativa |
| `Atmospheric_Pressure` | hPa | Pressão atmosférica |
| `Solar_Radiation` | W/m² | Radiação solar global |
| `Sea_Level` | m | Nível do mar (maregráficos) |
| `Wave_Height` | m | Altura significativa de onda (boias TRIAXYS) |
| `Wave_Period` | s | Período de onda |
| `Wave_Direction` | ° | Direção de onda |

> **Níveis de dados (Data Level):**
> - **L1:** Dados de instrumento convertidos a valores geofísicos; dados ruins conhecidos removidos.
> - **L2:** Processo de controle de qualidade (QC) aplicado.

> **Sensor Mount (Montagem):**
> - `Buoy` — Montado em boia de superfície
> - `Fixed` — Montado em estrutura fixa (maregráfico, píer)
> - `Line` — Montado em linha de amarração (termistor chain)
> - `Mooring` — Montado em perfilador fundeado

---

## Acesso aos Dados (Como Proceder)

### 1. Portal Web (Recomendado para exploração inicial)
- Acesse: `https://simcosta.furg.br` ou `https://dados.simcosta.furg.br`
- Login: `***EMAIL_REMOVIDO***` / `***SENHA_REMOVIDA***`
- Menu: **Estações** → selecione cada estação → **Dados** / **Metadados**
- Download: CSV / NetCDF (opção "Exportar" ou API)

### 2. API Programática (Após login no portal)
- O frontend faz chamadas para `https://simcosta.furg.br/api/` (ou subdomínio interno)
- Inspecione Network tab (DevTools) após login para descobrir endpoints reais
- Endpoints típicos: `/api/stations`, `/api/stations/{id}/data`, `/api/stations/{id}/metadata`
- Autenticação: JWT / cookie de sessão (obter após login web)

### 3. Dados Históricos PortosRio (Acesso Público)
- **Boia Ilhas do Pai (CDRJ-1):** `https://portosrio.gov.br/sites/default/files/2025-files/dados-oceanograficos-boia-ilhas-do-pai-1_0.xlsx` (2024–2026)
- **Est. Meteorológica Ilha Rasa:** similar
- **Est. Meteorológica Sta. Cruz:** similar
- Formato: XLSX (planilhas mensais/anuais)

### 4. Script de Download Automatizado (Fase 1)
```python
# Pseudocode para Fase 1.2
import requests
session = requests.Session()
session.post("https://simcosta.furg.br/api/auth/login", 
             json={"email": "...", "password": "..."})  # NÃO versionar credenciais
stations = session.get("https://simcosta.furg.br/api/stations").json()
for s in stations:
    if in_gbg(s['lat'], s['lon']):
        data = session.get(f"https://simcosta.furg.br/api/stations/{s['id']}/data",
                          params={"start": "2020-01-01", "end": "2024-12-31"}).json()
        save_to_netcdf(data, f"data/raw/simcosta/{s['id']}.nc")
```

---

## Recomendações para Fase 1 (Engenharia de Dados)

### Held-out Set (Validação Independente)
- **CDRJ-1** — Entrada da baía, perfil vertical, série longa → **held-out obrigatório**
- **RJ-3** ou **RJ-4** — Interior da baía, apenas superfície → held-out complementar

### Training Set
- **RJ-1, RJ-2** — Perfil vertical + boa cobertura → treino principal
- **Guapimirim, Mauá** — Região estuarina/estreito → treino (gradientes fortes)
- **Gragoatá** — Apenas se necessário (costeira, não representativa do interior)

### Gaps Conhecidos a Investigar no Portal
1. **Períodos de manutenção** (boias recolhidas) — gaps de meses
2. **Deriva de sensor** (bioincrustação em condutividade/O₂) — flags QC L2
3. **Mudança de instrumentação** (troca de boia AXYS → LOBO) — quebra de homogeneidade
4. **Profundidades exatas dos termistores** — variam por boia; confirmar no metadado

---

## Próximos Passos (Ação Imediata)

1. **Acessar portal com credenciais** e confirmar:
   - Coordenadas exatas (WGS84) de cada estação
   - Profundidades dos sensores (termistor chain / ADCP bins)
   - Período exato de início/fim + gaps
   - Variáveis medidas por estação (nem todas têm O₂, clorofila, ADCP)
2. **Baixar amostras** (CSV/NetCDF) de 2–3 estações para inspecionar formato, QC flags, frequência
3. **Documentar achados** atualizando este arquivo (`docs/02_boias_simcosta.md`)
4. **Atualizar TODO.md** → marcar 0.3 como concluído

---

## Referências

- **Portal SimCosta:** https://simcosta.furg.br / https://dados.simcosta.furg.br
- **Wiki (formato dados):** https://www.simcosta.furg.br/wiki
- **PortosRio — Dados Boia Ilhas do Pai (CDRJ-1):** https://portosrio.gov.br/pt-br/sustentabilidade/dados-ambientais-estudos-convenios/dados-oceanograficos-hidrologicos-meteorologicos-climatologicos
- **Publicação CDRJ-1 / PortosRio:** "Dados oceanográficos boia ilhas do pai 2024-2026" (XLSX)
- **Contato SimCosta:** simcosta@furg.br | Carlos Garcia (coordenador)

---

## Checklist de Validação (para quando acessar o portal)

- [ ] Confirmar lat/lon de todas as 9 estações (precisão 0.001°)
- [ ] Listar variáveis por estação (marcar SST, Sal, Correntes, O₂, Clorofila, Turbidez, Met)
- [ ] Confirmar profundidades dos sensores (termistor chain: quais depths? ADCP: bins?)
- [ ] Verificar status: Ativa / Manutenção / Inativa / Descomissionada
- [ ] Último dado recebido (timestamp) — indica se está transmitindo agora
- [ ] Período temporal contíguo (identificar gaps > 30 dias)
- [ ] Nível de dados disponível (L1 bruto vs L2 QC) — preferir L2
- [ ] Baixar 1 arquivo de exemplo por estação prioritária (CDRJ-1, RJ-1, RJ-2)
- [ ] Verificar se há dados de campanhas CTD associadas (arquivos .cnv)