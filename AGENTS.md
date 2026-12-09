# Contexto e Regras do Projeto — Downscaling de SST (Baía de Guanabara)

## Objetivo Geral
Detectar e classificar Ondas de Calor Marinhas (Marine Heatwaves - MHW) na Baía de Guanabara (BG), RJ, utilizando redes neurais para fazer o *downscaling* espacial da Temperatura da Superfície do Mar (SST) de satélites, calibrado com dados *in situ* de boias.

## O Problema Central (Atenção Crítica)
- A Baía de Guanabara tem ~30 km de extensão.
- Produtos de satélite possuem resolução espacial grosseira para essa escala (ex: MUR a 0,25° / ~25 km ou 1 km; OSTIA a 0,05° / ~6 km).
- As boias do SimCosta possuem alta resolução temporal, mas são pontos esparsos no espaço.
- **Regra de Ouro:** Não gerar código de redes neurais complexas antes de concluir a **Fase 0** (estudo de escala espacial, gradeamento e diferença entre interpolação e *downscaling* real).

## Definições Técnicas Obrigatórias
- **Grade Alvo:** Grade regular de alta resolução para a BG (entre 100 m e 500 m). **Definida em 200 m UTM 23S (EPSG:31983) na Fase 0.4.**
- **Variável de Interesse:** SSTA (Anomalia de SST) calculada sobre uma climatologia de referência, e não apenas SST absoluta.
- **Critério de Onda de Calor (Hobday et al., 2016):** SSTA acima do percentil 90 por uma duração mínima de 5 dias consecutivos. Classificação em moderada, forte, severa ou extrema.
- **Validação:** Métricas de RMSE e Correlação de Pearson contra boias separadas para teste (*held-out*), buscando meta de precisão ≥ 85% (r ≥ 0.85).

## Diretrizes para Agentes de IA (Kilo Code)
1. **Sem código prematuro:** Enquanto a Fase 0 no `TODO.md` não estiver concluída, atue apenas como tutor conceitual e organizador de documentação em `docs/`.
2. **Estado do Projeto:** Sempre consulte o `TODO.md` antes de sugerir o próximo passo. Atualize o `TODO.md` quando uma tarefa for concluída.
3. **Padrão Técnico (Fases Futuras):** Priorize Python com `xarray`, `netCDF4`, `pandas`, `geopandas` e `pytorch`/`tensorflow`. Mantenha coordenadas padronizadas (WGS84 / EPSG:4326 para fontes; **UTM 23S / EPSG:31983 para grade alvo**).

---

## Protocolo de Trabalho em Equipe — Atualizações de Documentação

### Princípio
Atualizações de documentação (`TODO.md`, `docs/`, `atualizacoes/`) ocorrem **apenas quando um item/tarefa é concluído** (marcado `[x]`), não a cada modificação de código. Objetividade: o que foi entregue, decisão tomada, próximo passo.

### Gatilhos para Atualização Obrigatória

| Evento | Ações Obrigatórias |
|--------|-------------------|
| **Item concluído** (`[ ]` → `[x]` no `TODO.md`) | 1. Atualizar `TODO.md`<br>2. Atualizar `docs/` relevante<br>3. Criar resumo em `atualizacoes/DD-MM-AAAA_<tarefa>.md` |
| **Decisão técnica relevante** | Registrar em `docs/` + `atualizacoes/` |
| **Bloqueio/risco identificado** | Adicionar em `TODO.md` (seção "Riscos") + `atualizacoes/` |
| **Mudança de escopo/escala** | Atualizar `AGENTS.md` se afetar regras de trabalho |

### Formato do Resumo em `atualizacoes/` (por tarefa concluída)

```markdown
# DD-MM-AAAA — Fase X.Y: <Título da Tarefa>

## Status: ✅ Concluído

## O que foi feito
- <bullet 1>
- <bullet 2>

## Decisão Principal
- <decisão técnica chave>

## Entregáveis
- `docs/XX_arquivo.md`
- `src/modulo.py` (se aplicável)

## Próximo Passo
- Fase X.Y+1: <descrição>

## Riscos/Observações
- <se houver>
```

### Fluxo de Commit Sugerido

```bash
git add TODO.md docs/0X_*.md atualizacoes/DD-MM-AAAA_*.md
git commit -m "feat: conclui Fase X.Y — <descrição curta>
- Decisão: <principal decisão>
- Entregável: <arquivo(s) gerado(s)>
- Próximo: <próximo item>"
```

### O que NÃO Gera Commit de Documentação
- Edição de código em `src/` (exceto se altera interface/contrato)
- Debug/exploração em `notebooks/`
- Ajustes de formatação/lint sem mudança funcional
- Commits "WIP" / "fix typo" em docs

### Responsabilidades

| Papel | Responsável por |
|-------|-----------------|
| **Lead/Coordenador** | Validar se item está realmente "done" antes de merge; aprovar mudanças de escopo no `AGENTS.md` |
| **Desenvolvedor/Agente** | Executar item → atualizar `TODO.md` + `docs/` + `atualizacoes/` → commit atômico |
| **Revisor (PR)** | Verificar: item marcado `[x]`? docs atualizados? resumo em `atualizacoes/`? |