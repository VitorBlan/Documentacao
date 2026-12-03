# Milestone 2: protótipo, UML, banco de dados e métricas

Contexto de ensino: Engenharia de Software (Fábrica de Software I), projeto Bancada (gestão de oficina mecânica). Monitoria em 13/10/2026 e apresentação em 20/10/2026.

Esta página é o checklist de entrega. Cada item aponta para o artefato na árvore de `docs/` e informa o que verificar antes de marcar. A situação registrada é a da documentação em 01/12/2026; ela não reconstitui o que foi mostrado na data da apresentação.

Marcação: `[x]` indica que a verificação foi atendida pelo conteúdo atual da documentação; `[ ]` indica pendência, com o motivo na seção [Pendências](#pendências). As telas e os diagramas do Figma e as issues do GitLab não foram consultados de novo nesta revisão.

## Checklist

| Feito | Entrega | Artefato | Verificação antes de marcar |
|---|---|---|---|
| [ ] | Protótipo: navegação | [README do protótipo](../04-prototipo/README.md), [site-map.svg](../04-prototipo/site-map.svg) | Mapa atualizado com as telas revisadas e protótipo navegável conferido no Figma |
| [ ] | Protótipo: IFML | [ifml/README.md](../04-prototipo/ifml/README.md) | Modelos cobrem as áreas de todos os perfis do site map |
| [x] | Wireframes revisados | [versões do protótipo](../04-prototipo/README.md#versões) | Mudanças registradas e versões anteriores preservadas |
| [x] | UML: visão geral da modelagem | [modelagem/README.md](../05-modelagem/README.md) | Índice aponta para todos os diagramas abaixo |
| [x] | UML: casos de uso | [casos de uso](../05-modelagem/casos-de-uso/README.md) | UC-001 a UC-023 no diagrama e na especificação, conforme o índice de modelagem |
| [x] | UML: classes | [classes.svg](../05-modelagem/classes/classes.svg), [descrição](../05-modelagem/classes/README.md) | Classes do domínio em português e no singular |
| [ ] | UML: sequência | [sequência](../05-modelagem/sequencia/README.md) | Casos de uso críticos (UC-006, UC-010 e UC-014) desenhados conforme a issue |
| [ ] | UML: atividades | [atividades](../05-modelagem/atividades/README.md) | Fluxos principais e alternativos de cada caso de uso escolhido |
| [ ] | UML: estados | [estados](../05-modelagem/estados/README.md) | Estados do orçamento, da OS e do box, sem transições contraditórias |
| [ ] | Banco: modelo conceitual | [modelo-conceitual.svg](../06-banco-de-dados/modelo-conceitual.svg) | Entidades coincidem com as classes do diagrama de classes |
| [x] | Banco: modelo lógico | [modelo-logico.svg](../06-banco-de-dados/modelo-logico.svg) | Chaves e chaves estrangeiras coincidem com o `schema.sql`, conforme o README do banco |
| [x] | Banco: dicionário de dados | [dicionario-de-dados.md](../06-banco-de-dados/dicionario-de-dados.md) | As 155 colunas do `schema.sql` aparecem no dicionário |
| [x] | Banco: script SQL | [schema.sql](../06-banco-de-dados/schema.sql) | Conferido em MySQL 8.0.46, conforme o [README do banco](../06-banco-de-dados/README.md) |
| [ ] | Métricas do processo (Kanban) | [metricas/README.md](../02-processo/metricas/README.md) | Período dos dados exportados cobre o intervalo do milestone |

## Pendências

| Entrega | Motivo | O que fazer |
|---|---|---|
| Protótipo: navegação | O Painel do estoquista e a tela do relatório não têm wireframe; a navegação no Figma não foi conferida nesta revisão | PN-02 do [README do protótipo](../04-prototipo/README.md#pendências); percorrer o protótipo no modo de apresentação |
| IFML | A Agenda dos boxes, as Distribuidoras e os Relatórios foram modelados em 02/12/2026 (IFML-08 a IFML-10); falta o Painel do estoquista, que não tem wireframe | PN-02 do [README do protótipo](../04-prototipo/README.md#pendências) |
| Sequência | O DS-004 não desenha o cadastro da OS nem a guarda de orçamento aprovado | Lacuna L-18 de [lacunas.md](../07-rastreabilidade/lacunas.md) |
| Atividades | DA-013 a DA-016 têm fluxos trocados | Lacuna L-18 de [lacunas.md](../07-rastreabilidade/lacunas.md) |
| Estados | DE-002 e DE-003 se contradizem; o box não tem máquina de estados | Lacunas L-05 e L-13 de [lacunas.md](../07-rastreabilidade/lacunas.md) |
| Modelo conceitual | Há atributos de classe sem coluna e tabelas sem classe | [Divergências do banco](../06-banco-de-dados/README.md#divergências) |
| Métricas | Dados de exemplo do modelo da disciplina | Exportar do GitLab do grupo |

## Critério de conclusão

Todos os itens marcados e cada diagrama conferido contra as issues ou contra o modelo de dados. Divergências ficam registradas no documento de cada diagrama e em [divergencias-m2.md](../05-modelagem/ocl/divergencias-m2.md), e não são corrigidas em silêncio.

## Veja também

- [Milestone 1](milestone-1.md)
- [Milestone 3](milestone-3.md)
- [Modelagem](../05-modelagem/README.md)
- [Banco de dados](../06-banco-de-dados/README.md)
