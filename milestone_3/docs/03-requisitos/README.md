# Requisitos

Milestone 1 · Fábrica de Software I · Unidade de requisitos

Esta pasta registra o levantamento de requisitos do Bancada, o sistema de gestão de oficina mecânica da RFP 2 (cliente Antônio Júnior). Os requisitos funcionais foram derivados das issues do GitLab do projeto ([projeto2](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2)), da reunião de levantamento com o cliente, do catálogo de casos de uso, do banco ([06-banco-de-dados](../06-banco-de-dados/README.md)) e do protótipo ([04-prototipo](../04-prototipo/README.md)). O Bancada ainda não tem código de aplicação: quando o modelo da disciplina cita o código, esta pasta cita o banco e as telas.

## Técnicas de elicitação

| Técnica | Fonte | O que produziu |
|---|---|---|
| Análise documental | RFP 2 apresentada pelo professor ([rfp.md](../01-visao/rfp.md)) e PM Canvas (issue [#3](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/3), [pm-canvas.md](../01-visao/pm-canvas.md)) | Necessidades N01 a N12, usuários, restrições e objetivos |
| Análise das issues do GitLab | Issues RF-01 a RF-07, RNF-01 a RNF-05, as 30 histórias e as issues de caso de uso UC-001 a UC-023 | Texto de cada requisito, critérios de aceite, prioridades (`prio::`) e tamanhos (`size::`) |
| Entrevistas | Reunião de levantamento com o cliente em 26/08/2026; ata na issue [#2](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/2) | Fluxo da OS, perfis de usuário, regras de estoque e de retirada do veículo |
| Oficina de priorização | Classificação das issues pela equipe com a label `prio::` | Classificação MoSCoW das funcionalidades |
| Validação com o cliente | Apresentações das milestones, com o cliente e o professor | Aceites e perguntas em aberto registradas na RFP |

## Entrevistas

| Data | Entrevistado | Ator | Principais achados |
|---|---|---|---|
| 26/08/2026 | Cliente do projeto, na reunião de levantamento das 20h40 às 20h55 (ata na issue #2, que registra a equipe de desenvolvimento como participante) | ACT-01 Secretária | Fluxo completo da OS: atendimento pela secretária, diagnóstico e orçamento pelo mecânico, autorização do cliente, execução, pagamento e entrega; o veículo só pode ser retirado pela mesma pessoa que o entregou |
| 26/08/2026 | Cliente do projeto (mesma reunião) | ACT-02 Mecânico | O mecânico faz o diagnóstico e o orçamento e executa o serviço autorizado |
| 26/08/2026 | Cliente do projeto (mesma reunião) | ACT-04 Estoquista | Estoque próprio controlado pelo código da peça; peças trazidas pelo cliente cobram apenas a mão de obra, com garantia restrita ao serviço |
| 26/08/2026 | Cliente do projeto (mesma reunião) | ACT-03 Gerente | Perfis citados: Secretária, Mecânico, Almoxarifado e Gerente/Financeiro; só a gerência e o financeiro alteram a tabela de preços dos serviços; a plataforma principal é web |

## Oficina de priorização

Data: de 25/08/2026 a 12/09/2026, à medida que as issues de requisito e de história foram abertas no GitLab. A equipe classificou cada issue com a label `prio::`, convertida em MoSCoW:

- **Must** (`prio::P1`): sem ela o fluxo principal (atender no balcão, orçar, abrir e concluir a OS, controlar o estoque) não funciona.
- **Should** (`prio::P2`): agrega valor forte, mas o fluxo principal funciona sem ela.
- **Could** (`prio::P3`): desejável, entra se houver tempo.
- **Won't**: fora desta entrega (não há itens nesta classe no levantamento atual).

O tamanho usa a label `size::` (S, M, L), copiada sem alteração. A RF-04 (#17) não tem label de prioridade; os RF que dela derivam usam a prioridade das histórias.

## Validação com o cliente

Data: apresentações do Milestone 1 (15/09/2026) e do Milestone 2 (20/10/2026), com o cliente e o professor. Método: apresentação dos requisitos, das histórias, do protótipo e da modelagem, caso de uso a caso de uso.

Resultado:

- Aceitos: as issues de requisito e de história foram fechadas no GitLab até 13/10/2026.
- Ajustados: não há ata de validação no GitLab. Os ajustes decididos pelo grupo depois das apresentações (status do orçamento separados dos da OS e três perfis com login) estão nas divergências de [requisitos-funcionais.md](requisitos-funcionais.md#divergências).
- Incluídos: nenhum requisito novo foi aberto no GitLab depois das apresentações.
- Perguntas em aberto ao cliente: listadas na seção 12 da [RFP](../01-visao/rfp.md#12-perguntas-em-aberto-ao-cliente). Enquanto não houver resposta, os documentos desta pasta registram a premissa adotada.

## Método de análise

1. Inventário: listar todas as issues de requisito (RF, RNF), de história (US) e de caso de uso (UC) do GitLab, com labels, milestone e texto completo.
2. Agrupamento: atribuir cada regra a um caso de uso do catálogo (UC-001 a UC-023). Quando nenhum UC cobre a regra, atribuir ao mais próximo e registrar em Divergências.
3. Redação verificável: cada RF traz ator, comportamento observável e, quando a regra existe no banco, a restrição que a garante (chave única, `CHECK` ou gatilho). Cada RF cita a issue de origem (RF-NN e história).
4. Priorização: MoSCoW convertido da label `prio::`. Para o campo Milestone, vale a milestone do GitLab: todos os requisitos e as histórias estão no Milestone 1.
5. Rastreabilidade: cada RF aponta para um UC; a tabela de mapeamento UC para RF no fim de `requisitos-funcionais.md` alimenta as demais entregas.
6. Conferência: todos os RF foram comparados, item a item, com o `schema.sql` e com as telas do [índice das telas](../04-prototipo/wireframes/indice-das-telas.md).

## Convenções de identificação

| Prefixo | Significado | Exemplo |
|---|---|---|
| `UC-NNN` | Caso de uso (catálogo fixo, issues do GitLab) | UC-006 Cadastrar orçamento |
| `RF-NNN` | Requisito funcional, agrupado por UC | RF-016 |
| `RF-NN` | Requisito do GitLab que dá origem aos RF-NNN | RF-02 Orçamento e aprovação do serviço |
| `RNF-NNN` | Requisito não funcional | RNF-007 |
| `RNF-NN` | Requisito não funcional do GitLab que dá origem aos RNF-NNN | RNF-02 Segurança |
| `US-NNN` | História de usuário (número do GitLab) | US-016 |
| `ACT-NN` | Ator | ACT-01 Secretária |
| `T-<perfil>-NN` | Tela (wireframe) | T-SEC-03 |

## Atores

| ID | Ator | Papel no sistema (`funcao.funo_funcao`) |
|---|---|---|
| ACT-01 | Secretária | Perfil com login; áreas Painel, Clientes, Carros, Orçamentos, OS e Agenda dos Box |
| ACT-02 | Mecânico | Sem login; é designado à OS (`ordem_servico.meca_id`) |
| ACT-03 | Gerente | Perfil com login; área Relatórios. Nas histórias, aparece como gestor da oficina |
| ACT-04 | Estoquista | Perfil com login; áreas Painel, Peças e Estoque e Distribuidora. Nas histórias, aparece como funcionário de estoque ou de atendimento |

Visitante é quem não está autenticado. Não é ator do catálogo; aparece no texto dos requisitos como "visitante (sem login)".

## Arquivos desta pasta

- [requisitos-funcionais.md](requisitos-funcionais.md): RF-001 a RF-053, mapeamento UC para RF e divergências.
- `requisitos-nao-funcionais.md`: RNF-001 a RNF-022 (frente de requisitos não funcionais).
- `historias-de-usuario.md`: as 30 histórias do GitLab, agrupadas por UC.
- `backlog.md`: ordenação dos itens por prioridade e milestone.
- `rastreabilidade-requisitos.svg`: diagrama de rastreabilidade entre RF, US e UC.

## Veja também

- [Visão do produto](../01-visao/README.md)
- [Casos de uso](../05-modelagem/casos-de-uso/README.md)
- [Protótipo e telas](../04-prototipo/README.md)
- [Matriz de rastreabilidade](../07-rastreabilidade/matriz.md)
- [Requisitos funcionais](requisitos-funcionais.md)
- [Requisitos não funcionais](requisitos-nao-funcionais.md)
- [Histórias de usuário](historias-de-usuario.md)
- [Backlog](backlog.md)
