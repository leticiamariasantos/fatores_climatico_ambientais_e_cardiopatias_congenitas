# Kanban e agenda do projeto

> Atualizado em 02/12/2026. O quadro fica no GitHub Projects:
> **Organização das atividades da pesquisa** →
> https://github.com/users/leticiamariasantos/projects/1

## 1. Estrutura

O projeto tem **duas visões**, apenas: **Kanban** e **Agenda** (roadmap).

| Elemento | Configuração |
|---|---|
| Projeto | **Organização das atividades da pesquisa** (vinculado a este repositório) |
| Visão **Kanban** | Board agrupado por **Status** |
| Visão **Agenda** | Roadmap do histórico (usa os campos **Start date** e **Target date**) |

### Campos

| Campo | Tipo | Valores |
|---|---|---|
| **Status** | seleção única | Backlog · A fazer · Em andamento · Em revisão · Concluído · Bloqueado |
| **Categoria** | seleção única | GRÁFICOS · ANÁLISE ESTATÍSTICA · DADOS OBSERVADOS · Fundamentação · Dados · Análises · Redação · Organização |
| **Prioridade** | seleção única | Alta · Média · Baixa |
| **Start date** | data | — |
| **Target date** | data | — |

## 2. Roadmap — o que já foi feito

O estudo começou em **fevereiro de 2026** (ideias, idealização, conceituação e
pesquisa do estado da arte). Todos os itens estão com **Status = Concluído**.

| Item | Categoria | Start date | Target date |
|---|---|---|---|
| Ideação, idealização e conceituação do projeto | Fundamentação | 2026-02-01 | 2026-03-31 |
| Pesquisa do estado da arte na literatura | Fundamentação | 2026-02-01 | 2026-07-31 |
| Pré-projeto do TCC: tema, problema e objetivos | Fundamentação | 2026-08-01 | 2026-08-31 |
| Revisão de literatura e fundamentação teórica | Fundamentação | 2026-08-01 | 2026-11-18 |
| Estruturação do repositório e do pipeline reprodutível | Organização | 2026-08-31 | 2026-08-31 |
| Extração dos dados de saúde (SINASC e SIH-RD, 2010–2024) | Dados | 2026-08-31 | 2026-11-16 |
| Obtenção das exposições ambientais (INMET A607 e VIGIAR/MP2,5) | Dados | 2026-08-31 | 2026-11-16 |
| Gráficos de tendência | GRÁFICOS | 2026-09-01 | 2026-09-08 |
| Limpeza, padronização e critérios de caso (CID-10 Q20–Q26/Q20–Q28) | Dados | 2026-11-16 | 2026-11-16 |
| Auditoria dos microdados (variáveis sensíveis, SHA-256 e trilha de auditoria) | Dados | 2026-11-16 | 2026-11-17 |
| Etapa 1: prevalências, razões de internação, tendência e sazonalidade (2010–2019) | Análises | 2026-11-16 | 2026-11-16 |
| Etapa 1 replicada para 2020–2024 e panorama 2010–2024 | Análises | 2026-11-17 | 2026-11-17 |
| Dicionário de dados e documentação das fontes | Dados | 2026-11-17 | 2026-11-17 |
| Redação de Resultados e Discussão (2010–2024) | Redação | 2026-11-17 | 2026-11-18 |
| Etapa 2: correlação de Spearman com pré-branqueamento e ajuste de Holm | Análises | 2026-11-18 | 2026-11-18 |
| Etapa 3: modelos quasi-Poisson (IRR por IIQ) e discussão | Análises | 2026-11-18 | 2026-11-18 |
| Validação do modelo (colinearidade/VIF e autocorrelação residual) | Análises | 2026-11-18 | 2026-11-18 |
| Análises de sensibilidade e robustez (Q20–Q28, splines, binomial negativa) | Análises | 2026-11-18 | 2026-11-18 |
| Auditoria de consistência dos resultados (texto × tabelas × figuras) | Análises | 2026-11-18 | 2026-11-19 |
| Auditoria científica e revisão metodológica (pares e orientação) | Organização | 2026-11-19 | 2026-11-20 |
| Diagrama metodológico (fluxograma do estudo) | Redação | 2026-11-23 | 2026-11-23 |
| Figuras finais: panorama anual e sazonalidade 2010–2024 | Redação | 2026-11-23 | 2026-11-24 |

## 3. Como adicionar as etapas futuras

1. Abra o projeto: https://github.com/users/leticiamariasantos/projects/1
2. Na visão **Agenda**, clique em **+ Add item**.
3. Digite o título da etapa e pressione Enter (cria um rascunho).
4. Abra o item e preencha **Start date**, **Target date**, **Status**, **Categoria** e **Prioridade**.
5. Alternativamente, crie uma issue no repositório e use
   **+ Add item → Add item from repository** para adicioná-la ao quadro.

> Dica: no roadmap, itens com **Start date** e **Target date** viram barras na linha do tempo.

## 4. Convenções

- Uma etapa = um item com **Start date** e **Target date**.
- Ao iniciar: **Status = Em andamento**.
- Ao concluir: **Status = Concluído**.
- Use **Categoria** para agrupar/filtrar por tipo de atividade.
- O histórico não deve ser alterado; novas etapas entram como itens novos.
