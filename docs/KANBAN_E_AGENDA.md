# Kanban e agenda do projeto

> Estrutura criada em 02/12/2026. As datas da agenda são **propostas** e podem
> ser ajustadas nas próprias milestones do GitHub.

## 1. Como o trabalho está organizado

| Elemento no GitHub | Papel no projeto |
|---|---|
| **Milestones** (M1–M5) | Fases da **agenda** (com prazo) |
| **Issues** | **Cartões** do kanban (tarefas) |
| **Labels** | Filtros: área, prioridade, tipo e status (fallback) |
| **GitHub Project** | Quadro **Kanban** + visão **Agenda/Roadmap** |

### Colunas do kanban

| Coluna | Label de fallback | Significado |
|---|---|---|
| Backlog | `status: backlog` | ideia ainda não priorizada |
| A fazer | `status: a-fazer` | priorizada e pronta para começar |
| Em andamento | `status: em-andamento` | em execução |
| Em revisão | `status: em-revisao` | em revisão/orientação/pares |
| Concluído | `status: concluido` (ou issue fechada) | concluído |
| Bloqueado | `status: bloqueado` | depende de terceiros |

## 2. Agenda (fases)

| Fase | Período proposto | Foco | Entrega |
|---|---|---|---|
| **M1** · Fechamento da análise e reprodutibilidade | até 11/12/2026 | pipeline, tabelas/figuras, documentação | análise reproduzível |
| **M2** · Redação e revisão do TCC | até 19/12/2026 | Introdução → Discussão, referências | texto revisado |
| **M3** · Manuscrito pronto para a RESS | até 09/01/2027 | metadados, declarações, versão cega | pacote de submissão |
| **M4** · Submissão e depósito (DOI) | até 23/01/2027 | limites editoriais, submissão, DOI | manuscrito submetido |
| **M5** · Defesa e divulgação | até 27/02/2027 | TCC final, apresentação | defesa realizada |

Detalhamento por fase:

- **M1 — Fechamento da análise e reprodutibilidade**
  - Reproduzir o pipeline ponta a ponta (`scripts/run_all.R`).
  - Fechar tabelas e figuras (principais e suplementares).
  - Documentar dicionário de dados, fontes e critérios de inclusão.
- **M2 — Redação e revisão do TCC**
  - Revisar Introdução e Métodos (STROBE/RECORD).
  - Revisar Resultados e Discussão (limitações e falácia ecológica).
  - Revisar referências (Vancouver) e conferir DOIs.
- **M3 — Manuscrito pronto para a RESS**
  - Preencher autoria (ORCID, afiliação, e-mail, CRediT).
  - Confirmar financiamento, conflito de interesses e agradecimentos.
  - Montar versão cega e documentos complementares.
- **M4 — Submissão e depósito (DOI)**
  - Depositar dados e código (SciELO Data/Zenodo) e obter DOI.
  - Ajustar o manuscrito aos limites editoriais.
  - Submeter e registrar o protocolo.
- **M5 — Defesa e divulgação**
  - Redigir a versão final do TCC conforme as normas institucionais.
  - Preparar apresentação e roteiro da defesa.
  - Divulgar os resultados após a defesa.

## 3. Criar o GitHub Project (quadro + agenda)

> O GitHub Projects V2 exige que o token/`gh` tenha o escopo **`project`**.

### Passo a passo (interface)

1. No repositório, abra a aba **Projects** → **New project**.
2. Escolha o template **Board** (kanban).
3. Nome sugerido: `TCC · Cardiopatias congênitas, clima e qualidade do ar`.
4. Em **…** → **Settings** → **Manage access** e confirme o acesso.
5. Em **…** → **Settings** → **Link a repository** → selecione
   `leticiamariasantos/fatores_climatico_ambientais_e_cardiopatias_congenitas`.
6. Adicione os cartões: **+ Add item** → **Add item from repository** →
   selecione as issues abertas.
7. Em **Settings → Fields**, crie:
   - **Status** (single select): `Backlog`, `A fazer`, `Em andamento`,
     `Em revisão`, `Concluído`, `Bloqueado`.
   - **Prioridade** (single select): `Alta`, `Média`, `Baixa`.
   - **Área** (single select): `Dados`, `Análise`, `Manuscrito`,
     `Submissão`, `Reprodutibilidade`, `Gestão`.
   - **Data de início** (date) e **Data alvo** (date).
8. Crie as visões:
   - **Kanban** — Board, agrupar por **Status**.
   - **Agenda** — Roadmap, usando **Data de início** e **Data alvo**
     (agrupar por **Milestone**).
   - **Por área** — Board/Table, agrupar por **Área**.
   - **Prioridades** — Table, filtrar `Prioridade = Alta`.

### Automação (opcional, com GitHub CLI)

```bash
gh auth refresh -s project

# cria o projeto (anote o número retornado, ex.: 1)
gh project create --owner leticiamariasantos \
  --title "TCC · Cardiopatias congênitas, clima e qualidade do ar"

# vincula ao repositório
gh project link 1 --owner leticiamariasantos \
  --repo leticiamariasantos/fatores_climatico_ambientais_e_cardiopatias_congenitas

# adiciona uma issue ao projeto
gh project item-add 1 --owner leticiamariasantos \
  --url https://github.com/leticiamariasantos/fatores_climatico_ambientais_e_cardiopatias_congenitas/issues/2
```

## 4. Convenções de uso

- **Uma issue = uma tarefa verificável**, com critérios de aceite no corpo.
- Ao iniciar: mover para **Em andamento** e aplicar `status: em-andamento`.
- Ao concluir: fechar a issue (ela vai para **Concluído**).
- Revisar a agenda **semanalmente** e ajustar as datas das milestones.
- Os labels `status:` são um **fallback** até o Project estar configurado;
  depois disso, o campo **Status** do Project passa a ser a fonte da verdade.
- Priorizar sempre o que está em **M1** e **M2** antes de avançar para M3–M5.
