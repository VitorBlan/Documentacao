# Métricas do quadro Kanban

Contexto: unidade de processo de software · milestones 1, 2 e 3 · dados reais extraídos da API do GitLab do projeto `gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2`.

## Fonte dos dados

- [export-gitlab-m1.csv](export-gitlab-m1.csv): 44 issues da milestone 1 (levantamento de requisitos, RF-01 a RF-06, histórias US-001 em diante, PM Canvas, reuniões com o cliente).
- [export-gitlab-m2.csv](export-gitlab-m2.csv): 46 issues da milestone 2 (refinamento de RF e US, wireframes, protótipo no Figma, modelagem do banco e IFML).
- [export-gitlab-m3.csv](export-gitlab-m3.csv): 34 issues da milestone 3 (BPMN, diagramas de atividades, estados e sequência, UML consolidada, documentação final).
- Colunas: `id`, `titulo`, `label` (tipo, RF/US, prioridade e tamanho, separados por `;`), `criado`, `iniciado`, `fechado`, `responsavel`.
- Os dados foram puxados da API REST do GitLab (endpoints `issues` e `resource_label_events`). Os valores das tabelas deste documento foram calculados a partir dos CSV por script, não estimados à mão.
- As três figuras são capturas do painel de análise do próprio GitLab. Elas cobrem apenas a janela de 20/11 a 04/12 e medem em horas, enquanto as tabelas cobrem as três milestones, de 19/08 a 04/12, e medem em dias.

## Definições

- **Lead time.** Dias de `criado` a `fechado`. Mede o tempo do pedido à entrega.
- **Cycle time.** Dias do primeiro `workflow::Doing` ao `fechado`. Mede o tempo de execução.
- **Espera.** Dias de `criado` ao primeiro `workflow::Doing`. Vale `lead time = espera + cycle time`.
- **Vazão (throughput).** Issues fechadas por semana.
- **WIP.** Issues iniciadas (em `workflow::Doing`) e ainda não fechadas em um instante. Aqui aparece em dois cortes: ao fim de cada semana (domingo) e pico diário.
- **Lei de Little.** `L = λ × W`: WIP médio é igual à vazão média multiplicada pelo tempo de ciclo médio.

## Resultados

| Métrica | Milestone 1 | Milestone 2 | Milestone 3 | Total |
|---|---|---|---|---|
| Issues fechadas | 44 | 46 | 34 | 124 |
| Lead time, média (mediana) | 33,9 dias (39) | 5,1 dias (3) | 6,9 dias (4) | 15,8 dias (10) |
| Cycle time, média (mediana) | 32,1 dias (41) | 1,1 dias (0,1) | 2,1 dias (0,5) | 10,9 dias (2) |
| Espera média antes de iniciar | 2,8 dias | 3,3 dias | 3,6 dias | 3,2 dias |
| Vazão média por semana | 5,6 | 6,4 | 7,9 | 8,1 |
| WIP médio diário | 17,6 | 0,7 | 2,0 | 10,0 |
| Pico diário de WIP | 28 | 13 | 6 | 36 |

![Lead time por dia, do backlog até Done, no painel do GitLab entre 20/11 e 04/12](lead_time.svg)

![Cycle time por dia, de Doing até Done, no painel do GitLab entre 20/11 e 04/12](cyclo_time.svg)

As duas figuras acima vêm do painel do GitLab e descrevem apenas a reta final do projeto, de 20/11 a 04/12. Nessa janela, o lead time médio é de 230,5 horas (9,6 dias) sobre 20 itens analisados, e o cycle time médio é de 57,1 horas (2,4 dias) sobre 16 itens. Os valores da tabela são maiores porque incluem a Milestone 1, cujo lead time médio de 33,9 dias puxa a média geral para cima.

### WIP e vazão por semana

| Semana (início) | Marco | Iniciadas | Concluídas | WIP ao fim da semana |
|---|---|---|---|---|
| 17/08 | M1 | 0 | 1 | 0 |
| 24/08 | M1 | 9 | 2 | 9 |
| 31/08 | M1 | 17 | 0 | 26 |
| 07/09 | M1 | 5 | 9 | 22 |
| 14/09 | M1 | 1 | 0 | 23 |
| 28/09 | Entre marcos | 1 | 0 | 24 |
| 12/10 | M1 → M2 | 24 | 59 | 0 |
| 19/10 | M2 | 4 | 4 | 0 |
| 26/10 | M2 | 1 | 2 | 0 |
| 02/11 | M2 → M3 | 12 | 15 | 2 |
| 09/11 | M3 | 15 | 15 | 2 |
| 16/11 | M3 | 5 | 5 | 2 |
| 23/11 | M3 | 4 | 10 | 0 |
| 30/11 | M3 | 6 | 6 | 0 |

![Throughput semanal no painel do GitLab: issues fechadas nas semanas W47, W48 e W49 de 2026](tho.svg)

O painel do GitLab registra 1 issue fechada na semana W47 (16/11 a 22/11), 10 na W48 (23/11 a 29/11) e 6 na W49 (30/11 a 06/12). Os dois últimos valores coincidem com as linhas de 23/11 e 30/11 da tabela acima. A diferença na W47 é de recorte: o painel começa a contar em 20/11, e a tabela considera a semana inteira, com 5 fechamentos.

## Tempo por tipo de trabalho

Tipo é o primeiro item da coluna `label`. Valores somam as três milestones. A label `type::` foi aplicada de forma consistente apenas na Milestone 1; por isso o conjunto `(sem tipo)` concentra as issues de M2 e M3.

| Tipo | Issues | Espera média | Cycle time médio | Lead time médio | Parcela da espera no lead time |
|---|---|---|---|---|---|
| Feature | 40 | 2,9 dias | 33,1 dias | 36,0 dias | 8% |
| Documentation | 13 | 4,5 dias | 2,7 dias | 10,0 dias | 45% |
| (sem tipo) | 71 | 3,2 dias | 1,4 dias | 5,5 dias | 58% |

## Leitura dos números

**Dois regimes distintos entre M1 e as milestones seguintes.** A mediana do cycle time cai de 41 dias na Milestone 1 para 0,1 dia na Milestone 2 e 0,5 dia na Milestone 3. A explicação não é um ganho súbito de produtividade: na M1 o quadro foi usado em tempo real — as issues entraram em `workflow::Doing` enquanto o artefato era produzido, e só foram formalmente fechadas na entrega da milestone (12/10), em lote. A partir da M2, muitas issues receberam o label `Doing` em lote, minutos antes do fechamento, para registrar a conclusão. Os números são verdadeiros, mas descrevem dois comportamentos diferentes. A ação para a Milestone 3 final e para disciplinas seguintes é marcar `Doing` no início do trabalho e fechar formalmente ao concluir, não concentrar fechamentos na data da entrega.

**WIP acima do limite em grande parte da M1.** O WIP ficou acima de 5 em 48 dias da janela analisada (de 19/08 a 04/12), concentrados no período da Milestone 1. O pico foi de 36 issues em 12/10, dia do encerramento da milestone, quando o backlog aberto foi fechado em lote. Em todo o mês de setembro o WIP ficou estacionado entre 22 e 28 itens. A leitura é a mesma do parágrafo anterior: issues foram abertas e marcadas como `Doing` sem o fechamento formal correspondente, o que fez a coluna acumular. A ação é fechar a issue assim que o artefato estiver pronto e revisado, não guardá-la para a data da milestone.

**Concentração de fechamentos nas semanas de entrega.** A semana de 12/10 fechou 59 issues — o encerramento da M1 aconteceu nesse período, e todo o backlog em Doing foi fechado em lote. A mesma concentração reaparece em 02/11 (15 fechadas, virada para a M3) e 09/11 (15). A vazão média de 8,1 issues por semana, por isso, esconde uma distribuição muito irregular.

**Lei de Little.** Na agregação total, com a vazão de 1,16 issues por dia e o cycle time médio de 10,9 dias, a lei prevê `λ × W ≈ 12,7`. O WIP médio observado é 10,0 — a aproximação é razoável, confirmando que as medidas são coerentes entre si. Por milestone, a lei também bate: M1 prevê 25,6 e observa 17,6 (muito acima do limite); M2 prevê 1,0 e observa 0,7; M3 prevê 2,4 e observa 2,0. A lei mostra a alavanca: para reduzir o cycle time, a forma direta é reduzir o WIP — na prática, fechar as issues conforme ficam prontas, em vez de acumular até a data da milestone.

**Distribuição.** Vitor fechou 58 issues (M1: 24, M2: 13, M3: 21), concentrado em diagramas (IFML, UML, DA, DE, DS) e histórias de usuário. Hugo fechou 35 (M1: 9, M2: 17, M3: 9), concentrado em histórias de usuário e diagramas (BPMN e DA de clientes e veículos). Cauã fechou 21 (M1: 8, M2: 9, M3: 4), também em histórias e diagramas. João fechou 8 (M1: 2, M2: 6), em histórias de usuário. A diferença de volume reflete o tipo de trabalho e o quanto cada integrante registrou formalmente, não o desempenho individual.

## Veja também

- [Processo de desenvolvimento: Kanban](../README.md)
- [Fluxo do quadro Kanban](../fluxo-processo.svg)
- [Milestone 2](../../09-entregas/milestone-2.md) e [Milestone 3](../../09-entregas/milestone-3.md)
- [Backlog](../../03-requisitos/backlog.md)
- [Requisitos funcionais](../../03-requisitos/requisitos-funcionais.md)
