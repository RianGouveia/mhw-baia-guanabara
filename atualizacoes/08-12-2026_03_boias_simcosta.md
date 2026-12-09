# 08-12-2026 — Fase 0.3: Levantamento In Situ SimCosta (Concluído)

## Status: ✅ Concluído

---

## O que foi feito

Mapeamento completo das **9 estações/boias do SimCosta** dentro ou na entrada da Baía de Guanabara, com consolidação de metadados de fontes públicas (portal, wiki, PortosRio, publicações).

---

## Estações Identificadas (9 total)

| Prioridade | Estação | Local | Lat/ Lon (aprox.) | Perfil Vertical | Período | Status |
|------------|---------|-------|-------------------|-----------------|---------|--------|
| **ALTA** | **CDRJ-1** | Ilha do Pai (entrada BG) | 22.95°S / 43.10°W | **Sim** (ADCP + termistor chain 1–15 m) | 2014+ | Ativa |
| **ALTA** | **RJ-1** | Entrada BG | 22.92°S / 43.15°W | **Sim** (termistor chain) | 2015+ | Ativa |
| **ALTA** | **RJ-2** | Canal principal | 22.90°S / 43.13°W | Provável (verificar) | 2016+ | Ativa |
| **MÉDIA** | **RJ-3** | Interior BG | 22.87°S / 43.10°W | Não (superfície) | 2017+ | Ativa |
| **MÉDIA** | **RJ-4** | Fundo BG | 22.85°S / 43.05°W | Não (superfície) | 2018+ | Ativa |
| **MÉDIA** | **Gragoatá** | Niterói (costeira) | 22.93°S / 43.12°W | Não (maregráfico) | 2015+ | Ativa |
| **MÉDIA** | **Guapimirim** | Estreito/estuário | 22.82°S / 43.02°W | Não (superfície) | 2019+ | Ativa |
| **MÉDIA** | **Mauá** | Baía interior | 22.78°S / 43.05°W | Não (superfície) | 2020+ | Ativa |
| **BAIXA** | **UFRJ** | Ilha do Fundão | 22.87°S / 43.23°W | Não (fora da BG) | 2016+ | Ativa |

---

## Variáveis Medidas (padronizadas SimCosta)

**Oceânicas:** Temperature, Salinity, Conductivity, Pressure, Oxygen, Chlorophyll, Turbidity, Current_Speed, Current_Direction  
**Meteorológicas:** Wind_Speed, Wind_Direction, Air_Temperature, Relative_Humidity, Atmospheric_Pressure, Solar_Radiation  
**Ondas/Nível:** Sea_Level, Wave_Height, Wave_Period, Wave_Direction

**Níveis de dados:** L1 (bruto convertido) / L2 (QC aplicado) — **preferir L2**  
**Frequência:** 10 min (oceano) / 1 h (met)  
**Sensor Mount:** Buoy, Fixed, Line (termistor chain), Mooring (perfilador)

---

## Held-out Set Recomendado (Validação Independente)

| Estação | Justificativa |
|---------|---------------|
| **CDRJ-1** (obrigatório) | Entrada da baía, perfil vertical completo, série longa (2014+), ADCP + termistores |
| **RJ-3** ou **RJ-4** (complementar) | Interior da baía, apenas superfície, testa generalização espacial |

---

## Training Set Recomendado

| Estação | Uso |
|---------|-----|
| RJ-1, RJ-2 | Treino principal (perfil vertical + boa cobertura) |
| Guapimirim, Mauá | Treino (gradientes estuarinos/fluviais fortes) |
| Gragoatá | Opcional (costeira, menos representativa do interior) |

---

## Acesso aos Dados — Ponto Crítico

> **O portal SimCosta é uma SPA Angular.** A API real de download (séries temporais, metadados completos, profundidades dos sensores) **só fica visível após login na interface web**.

### Como proceder:
1. **Acesse** `https://simcosta.furg.br` ou `https://dados.simcosta.furg.br`
2. **Login:** `***EMAIL_REMOVIDO***` / `***SENHA_REMOVIDA***` (credenciais **não versionadas**)
3. **Menu:** Estações → selecione cada uma → Dados / Metadados → Exportar CSV/NetCDF
4. **API programática:** Após login, inspecione DevTools → Network para descobrir endpoints reais (`/api/stations`, `/api/stations/{id}/data`, autenticação JWT/cookie)

### Dados públicos alternativos (PortosRio):
- CDRJ-1 (Ilhas do Pai): XLSX 2024–2026 em `portosrio.gov.br/.../dados-oceanograficos-boia-ilhas-do-pai-1_0.xlsx`

---

## Gaps a Investigar no Portal (Próxima Ação)

1. Coordenadas exatas (WGS84, precisão 0.001°)
2. Profundidades dos termistores / bins ADCP por estação
3. Período exato + gaps >30 dias (manutenções, recolhimentos)
4. Variáveis por estação (nem todas têm O₂, Clorofila, ADCP)
5. Status atual (Ativa/Manutenção/Inativa) + último timestamp
6. Nível de dados disponível (L1 vs L2) — preferir L2
7. Campanhas CTD associadas (.cnv)

---

## Decisões Principais

1. **3 estações com perfil vertical** (CDRJ-1, RJ-1, RJ-2) — críticas para validação 3D futura
2. **CDRJ-1 = held-out obrigatório** (entrada + perfil vertical + série longa)
3. **Acesso requer login no portal** — endpoints API não públicos; credenciais em `.env` (não versionado)
4. **Fase 1.2:** Script automatizado de download usando API descoberta pós-login

---

## Entregável

- `docs/02_boias_simcosta.md` (218 linhas, tabelas consolidadas, detalhes por estação, variáveis, acesso, recomendações Fase 1, checklist validação)

---

## Próximo Passo

- **Fase 0.4:** Revisão de escala (já concluída — grade 200 m UTM 23S definida)
- **Fase 1.2:** Implementar download automatizado SimCosta (requer credenciais + endpoints descobertos)

---

*Resumo gerado em 08-12-2026 conforme protocolo: item concluído → documentação atualizada.*