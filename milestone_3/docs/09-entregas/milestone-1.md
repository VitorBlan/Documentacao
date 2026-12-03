# Milestone 1: visão, requisitos e protótipo inicial

Contexto de ensino: Engenharia de Software (Fábrica de Software I), projeto Bancada (gestão de oficina mecânica). Monitoria em 08/09/2026 e apresentação em 15/09/2026.

Esta página é o checklist de entrega. Cada item aponta para o artefato na árvore de `docs/` e informa o que verificar antes de marcar. A situação registrada é a da documentação em 01/12/2026; ela não reconstitui o que foi mostrado na data da apresentação.

Marcação: `[x]` indica que a verificação foi atendida pelo conteúdo atual da documentação; `[ ]` indica pendência, com o motivo na seção [Pendências](#pendências). As telas e os diagramas do Figma e as issues do GitLab não foram consultados de novo nesta revisão.

## Checklist

| Feito | Entrega | Artefato | Verificação antes de marcar |
|---|---|---|---|
| [ ] | PM Canvas | [pm-canvas.md](../01-visao/pm-canvas.md), [pm-canvas.svg](../01-visao/pm-canvas.svg) | Todos os blocos preenchidos e coerentes com a RFP e com os requisitos |
| [ ] | RFP e glossário | [rfp.md](../01-visao/rfp.md), [glossario.md](../01-visao/glossario.md) | Termos do glossário usados com o mesmo sentido nos requisitos |
| [x] | Requisitos funcionais | [requisitos-funcionais.md](../03-requisitos/requisitos-funcionais.md) | Cada caso de uso, de UC-001 a UC-023, está ligado a um RF no mapeamento |
| [x] | Requisitos não funcionais | [requisitos-nao-funcionais.md](../03-requisitos/requisitos-nao-funcionais.md) | Cada RNF tem métrica verificável |
| [ ] | Histórias de usuário e backlog | [historias-de-usuario.md](../03-requisitos/historias-de-usuario.md), [backlog.md](../03-requisitos/backlog.md) | Cada caso de uso tem ao menos uma história, numerada US-NNN |
| [ ] | Site map | [site-map.md](../04-prototipo/site-map.md), [site-map.svg](../04-prototipo/site-map.svg) | Toda tela dos wireframes aparece no mapa |
| [x] | Wireframes públicos e de login | [pub](../04-prototipo/wireframes/pub/README.md) | 1 tela, listada e com SVG |
| [x] | Wireframes da secretária | [secretaria](../04-prototipo/wireframes/secretaria/README.md) | 57 telas, listadas e com SVG |
| [x] | Wireframes do estoquista | [estoquista](../04-prototipo/wireframes/estoquista/README.md) | 30 telas (17 vigentes e 13 de versões anteriores), listadas e com SVG |
| [x] | Wireframes do gerente | [gerente](../04-prototipo/wireframes/gerente/README.md) | 1 tela, listada e com SVG |
| [ ] | Métricas do processo (Kanban) | [metricas/README.md](../02-processo/metricas/README.md) | Métricas calculadas a partir de dados exportados do GitLab do grupo |

## Pendências

| Entrega | Motivo | O que fazer |
|---|---|---|
| PM Canvas | A tabela de requisitos cita `US-20` na RF-03 (a história da RF-03 é a #42; a US-020 é de peças, na RF-05) e escreve `US-26`, `US-27` e `US-28` fora do padrão `US-NNN` | Corrigir [pm-canvas.md](../01-visao/pm-canvas.md) e conferir o SVG |
| RFP e glossário | A conferência dos termos contra os requisitos não foi feita nesta revisão | Ler os requisitos com o glossário aberto |
| Histórias e backlog | Há casos de uso sem história no catálogo, entre eles os de distribuidoras (UC-015, UC-016, UC-018 e UC-019) e o de relatórios (UC-023) | Lacunas L-02 e L-17 de [lacunas.md](../07-rastreabilidade/lacunas.md) |
| Site map | Os nós de designação de box e de alertas de estoque entraram no mapa em 02/12/2026, mas o `site-map.svg` ainda não foi exportado de novo | PN-08 do [README do protótipo](../04-prototipo/README.md#pendências) |
| Métricas | Os documentos e os CSV da pasta ainda são os dados de exemplo, fictícios, do modelo da disciplina | Exportar as issues do GitLab do grupo e recalcular |

## Critério de conclusão

O milestone está concluído quando todos os itens estão marcados e cada link abre um artefato do Bancada.

## Veja também

- [Milestone 2](milestone-2.md)
- [Milestone 3](milestone-3.md)
- [Visão do produto](../01-visao/README.md)
- [Requisitos](../03-requisitos/README.md)
- [Protótipo](../04-prototipo/README.md)
