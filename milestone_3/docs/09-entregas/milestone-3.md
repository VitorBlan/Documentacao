# Milestone 3: entrega final, documentação e apresentação

Contexto de ensino: Engenharia de Software (Fábrica de Software I), projeto Bancada (gestão de oficina mecânica). Monitoria em 01/12/2026 e apresentação final em 08/12/2026. Além do checklist, esta página traz a pontuação e o roteiro da apresentação de 10 a 15 minutos.

Esta página é o checklist de entrega. Cada item aponta para o artefato na árvore de `docs/` e informa o que verificar antes de marcar. A situação registrada é a da documentação em 01/12/2026; ela não reconstitui o que foi mostrado na data da apresentação.

Marcação: `[x]` indica que a verificação foi atendida pelo conteúdo atual da documentação; `[ ]` indica pendência, com o motivo na seção [Pendências](#pendências). As telas e os diagramas do Figma e as issues do GitLab não foram consultados de novo nesta revisão.

## Checklist

| Feito | Entrega | Artefato | Verificação antes de marcar |
|---|---|---|---|
| [ ] | UML consolidado: casos de uso | [casos de uso](../05-modelagem/casos-de-uso/README.md) | Versão final, com uma única numeração |
| [ ] | UML consolidado: classes | [classes.svg](../05-modelagem/classes/classes.svg) | Nomes iguais aos do glossário e do dicionário de dados |
| [ ] | UML consolidado: sequência, atividades e estados | [sequência](../05-modelagem/sequencia/README.md), [atividades](../05-modelagem/atividades/README.md), [estados](../05-modelagem/estados/README.md) | Diagramas correspondem às issues e cobrem os fluxos com decisão |
| [x] | Banco de dados final | [README do banco](../06-banco-de-dados/README.md), [modelo-logico.svg](../06-banco-de-dados/modelo-logico.svg), [dicionario-de-dados.md](../06-banco-de-dados/dicionario-de-dados.md), [schema.sql](../06-banco-de-dados/schema.sql) | Documentos conferidos contra o `schema.sql` |
| [x] | OCL | [ocl/README.md](../05-modelagem/ocl/README.md), [divergencias-m2.md](../05-modelagem/ocl/divergencias-m2.md) | Restrições escritas e divergências resolvidas ou listadas |
| [ ] | Documentação do projeto | [índice](../README.md), [CHANGELOG.md](../CHANGELOG.md), [CONTRIBUTING.md](../CONTRIBUTING.md) | Nenhum documento com conteúdo do modelo da disciplina |
| [ ] | Decisões de arquitetura | [índice de ADRs](../adr/README.md) | ADRs descrevem decisões do Bancada, ou a ausência delas está registrada |
| [ ] | BPMN do processo atual (as-is) | [README do BPMN](../02-processo/bpmn/README.md) | Corresponde ao processo atual da oficina |
| [ ] | Processo de desenvolvimento | [02-processo/README.md](../02-processo/README.md) | Descreve o quadro Kanban do grupo |
| [ ] | Métricas do processo (Kanban) | [metricas/README.md](../02-processo/metricas/README.md) | Cycle Time, Lead Time, Throughput, WIP e Rework Rate do projeto inteiro |
| [ ] | Rastreabilidade: matriz | [matriz.md](../07-rastreabilidade/matriz.md) | Todo UC, RF, RNF e US aparece na matriz |
| [ ] | Rastreabilidade: lacunas | [lacunas.md](../07-rastreabilidade/lacunas.md) | Cada lacuna tem responsável, ação e prazo válido |
| [ ] | Rastreabilidade: malha | [malha-rastreabilidade.svg](../07-rastreabilidade/malha-rastreabilidade.svg), [rastreabilidade-requisitos.svg](../03-requisitos/rastreabilidade-requisitos.svg) | Os dois diagramas coincidem com a matriz |
| [ ] | Qualidade: monitorias e retrospectivas | [monitorias.md](../08-qualidade/monitorias.md), [retrospectiva SWEBOK](../08-qualidade/retrospectiva-swebok.md), [retrospectiva final](../08-qualidade/retrospectiva-final.md) | Registros do Bancada, incluída a monitoria de 01/12/2026 |
| [ ] | Apresentação de 10 a 15 minutos | [Roteiro](#roteiro-da-apresentação-14-minutos) | Ensaiada no tempo, com os artefatos abertos |

Observação sobre a OCL: o quadro final de [ocl/README.md](../05-modelagem/ocl/README.md) informa que o INV-09 não tem garantia no banco, mas o `schema.sql` ajustado tem a restrição `ck_os_execucao`. Convém alinhar o texto antes da apresentação.

## Pontuação

Conforme a [RFP, seção 11](../01-visao/rfp.md#11-como-o-grupo-será-avaliado).

| Item | Pontos |
|---|---|
| Documentação do projeto | 40 |
| Diagramas UML | 20 |
| Apresentação | 15 |
| Modelagem do banco de dados | 10 |
| Processos | 5 |
| Autoavaliação | 5 |
| Nota do cliente | 5 |

## Ordem sugerida até 08/12/2026

1. Substituir o conteúdo do modelo em `02-processo/`, `08-qualidade/`, CHANGELOG e CONTRIBUTING.
2. Corrigir os diagramas das lacunas L-05, L-11 e L-18.
3. Completar a matriz e atribuir responsáveis às lacunas.
4. Corrigir o PM Canvas, o site map e os achados UX-01, UX-02 e UX-05 do [protótipo](../04-prototipo/README.md#achados-abertos).
5. Montar os slides e ensaiar a apresentação.

## Roteiro da apresentação (14 minutos)

Perguntas ficam fora do tempo. Cada bloco indica o que mostrar na tela.

| Minutos | Bloco | O que dizer | O que mostrar |
|---|---|---|---|
| 0 a 1 | Abertura | Problema: ordens de serviço em papel e planilhas, sem prova de aprovação, sem histórico por veículo e sem controle de boxes e estoque | [PM Canvas](../01-visao/pm-canvas.svg) |
| 1 a 2 | Visão e escopo | Cliente Antônio Júnior, objetivos, usuários e perguntas em aberto | [RFP](../01-visao/rfp.md) |
| 2 a 4 | Requisitos | RF-01 a RF-07, RNF-01 a RNF-05 e um exemplo de história com critério em Gherkin | [Requisitos funcionais](../03-requisitos/requisitos-funcionais.md), [Histórias](../03-requisitos/historias-de-usuario.md) |
| 4 a 6 | Protótipo | Três perfis do site map; fluxo da secretária: cliente, veículo, orçamento e OS | [Site map](../04-prototipo/site-map.svg), protótipo navegável no Figma |
| 6 a 8 | Modelagem UML | Casos de uso, classes, a sequência de aprovação do orçamento (DS-012) e o estado da OS (DE-001) | [Casos de uso](../05-modelagem/casos-de-uso/README.md), [Classes](../05-modelagem/classes/classes.svg), [Sequência](../05-modelagem/sequencia/README.md), [Estados](../05-modelagem/estados/README.md) |
| 8 a 10 | Banco e OCL | Modelo lógico e a regra "OS só de orçamento aprovado": INV-08 e o gatilho `tg_os_bi_orcamento_aprovado` | [Modelo lógico](../06-banco-de-dados/modelo-logico.svg), [OCL](../05-modelagem/ocl/README.md) |
| 10 a 11 | Processo e métricas | Quadro Kanban e as métricas do grupo (depende da pendência de métricas) | [Processo](../02-processo/README.md), [Métricas](../02-processo/metricas/README.md) |
| 11 a 12 | Rastreabilidade | Cadeia da US-003, do requisito à tela e à tabela; lacunas abertas | [Malha](../07-rastreabilidade/malha-rastreabilidade.svg), [Lacunas](../07-rastreabilidade/lacunas.md) |
| 12 a 14 | Qualidade e encerramento | O que manter, mudar e parar; próximos passos, entre eles a implementação e os testes | [Retrospectiva final](../08-qualidade/retrospectiva-final.md) |

## Pendências

| Entrega | Motivo | O que fazer |
|---|---|---|
| Casos de uso | Os diagramas por assunto usam "UC-01" a "UC-06", e o catálogo usa UC-001 a UC-023 | Lacuna L-19 de [lacunas.md](../07-rastreabilidade/lacunas.md) |
| Classes | `Peca.tipo` e "Categoria"; `matricula` e `func_login`, entre outras | Lacuna L-15 de [lacunas.md](../07-rastreabilidade/lacunas.md) |
| Sequência, atividades e estados | Casos de uso sem diagrama e diagramas com conteúdo trocado ou contraditório | Lacunas L-03, L-05, L-13 e L-18 |
| Documentação | CHANGELOG, CONTRIBUTING, `templates/`, `02-processo/` e `08-qualidade/` ainda têm o conteúdo do modelo | Adaptar ao Bancada |
| ADRs | Os cinco registros são do modelo (banco, sessão, camadas, GraphQL e observabilidade); o Bancada ainda não tem código | Confirmar com o professor se a pasta se aplica |
| BPMN, processo e métricas | Conteúdo do modelo; os CSV são fictícios | Desenhar o as-is da oficina e exportar do GitLab |
| Matriz | Não aparecem UC-015, UC-016, UC-018, UC-019 nem RNF-01 a RNF-05 | Acrescentar as linhas ou registrar por que ficam fora |
| Lacunas | A tabela não tem coluna de responsável, e há prazos vencidos | Atribuir responsáveis e reprogramar |
| Malha | A coincidência com a matriz não foi conferida nesta revisão | Conferir após corrigir a matriz |
| Qualidade | Conteúdo do modelo | Registrar as monitorias e escrever as retrospectivas |
| Apresentação | Ainda não ensaiada nesta documentação | Montar os slides a partir do roteiro e ensaiar |

## Critério de conclusão

O checklist está completo, cada item foi conferido contra o artefato, e a apresentação foi ensaiada dentro de 10 a 15 minutos.

## Veja também

- [Milestone 1](milestone-1.md)
- [Milestone 2](milestone-2.md)
- [Rastreabilidade](../07-rastreabilidade/matriz.md)
- [Lacunas](../07-rastreabilidade/lacunas.md)
