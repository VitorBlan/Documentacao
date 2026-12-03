# Backlog priorizado

Milestone 1 (requisitos) · Unidade de requisitos da disciplina Engenharia de Software (Fábrica de Software I) · Bancada

Backlog do produto, ordenado por milestone e, dentro de cada milestone, por prioridade MoSCoW. Cada item aponta para a história (US), o caso de uso (UC) e os requisitos não funcionais (RNF) que afeta. O estado reflete a documentação e a modelagem na data deste documento, porque o Bancada ainda não tem código.

## Premissas

- **Milestones.** M1 Base (acesso, clientes e veículos), M2 Núcleo da oficina (orçamento, OS, boxes e estoque) e M3 Histórico, relatórios e qualidade. É a ordem proposta de implementação. No GitLab, todos os requisitos e as histórias estão no Milestone 1, e os casos de uso no Milestone 2. O conteúdo de cada entrega deve ser confirmado com [milestone-1.md](../09-entregas/milestone-1.md) e as seguintes.
- **Numeração.** Os RF seguem a tabela de mapeamento de [requisitos-funcionais.md](requisitos-funcionais.md) (53 RF), e os RNF, a de [requisitos-nao-funcionais.md](requisitos-nao-funcionais.md) (22 RNF). As histórias usam os números do GitLab; a lista completa está em [historias-de-usuario.md](historias-de-usuario.md).
- **Estado.** "Especificado": requisito e história escritos. "Modelado": o caso de uso tem diagrama de sequência e de atividades ou de estados. "Pendente": falta especificação ou o banco não cobre a regra. Nenhum estado significa que o item foi implementado.
- **MoSCoW.** Convertido da label `prio::` da história de maior prioridade do item (P1 = Must, P2 = Should, P3 = Could). Must: sem ele o produto não atende ao escopo. Should: importante, com alternativa temporária aceitável. Could: desejável se houver tempo. Won't: fora desta entrega. Os itens sem UC próprio ficam na seção própria até a equipe decidir.

## Rastreabilidade

O diagrama liga cada requisito do GitLab (RF-01 a RF-07) às histórias e aos casos de uso. Os itens abaixo usam os mesmos IDs.

![Rastreabilidade de requisitos: RF, US e UC](rastreabilidade-requisitos.svg)

## M1 Base: acesso, clientes e veículos

| ID | Item | Histórias | UC | RNF | MoSCoW | Estado | Evidência |
|---|---|---|---|---|---|---|---|
| BL-001 | Login e acesso por perfil | US-001 | Autenticar-se | RNF-007, RNF-009 | Must | Especificado | RF-001 a RF-004; tela T-PUB-01; sem UC próprio |
| BL-002 | Cadastro de cliente | US-003 | UC-001 | RNF-001 | Must | Modelado | DS-001, DA-001; telas T-SEC-03 a T-SEC-05 |
| BL-003 | Atualização, lista, busca e perfil de clientes | US-004, US-010, US-005, US-013 | UC-002, UC-003, UC-011 | RNF-001, RNF-013 | Should | Modelado | DS-005, DS-009, DS-018; DA-002, DA-008, DA-015 |
| BL-004 | Cadastro de veículo | US-006 | UC-004 | RNF-001 | Must | Modelado | DS-002, DA-003; telas T-SEC-12 e T-SEC-13 |
| BL-005 | Atualização, lista e informações de veículos | US-007, US-011, US-014 | UC-005, UC-008, UC-012 | RNF-001 | Should | Modelado | DS-006, DS-014, DS-015; DA-006, DA-011, DA-012 |

## M2 Núcleo da oficina

| ID | Item | Histórias | UC | RNF | MoSCoW | Estado | Evidência |
|---|---|---|---|---|---|---|---|
| BL-006 | Montagem do orçamento | US-016 | UC-006 | RNF-001, RNF-002 | Must | Modelado | DS-003, DA-004; telas T-SEC-24 a T-SEC-30 |
| BL-007 | Decisão do cliente sobre o orçamento | US-017 | UC-009, UC-010 | RNF-010 | Must | Modelado | DS-012, DS-013; DE-002, DE-003; tela T-SEC-31 |
| BL-008 | Lista, filtro e histórico de orçamentos | US-018, US-026 | UC-007 | RNF-010, RNF-011 | Should | Modelado | DS-016, DA-013; telas T-SEC-35 a T-SEC-43 |
| BL-009 | Criação da OS a partir do orçamento aprovado | US-008 | UC-014 | RNF-001 | Must | Modelado | DS-004, DA-005; gatilho `tg_os_bi_orcamento_aprovado` |
| BL-010 | Designação de box e mecânico | #42 | UC-014 | RNF-001 | Must | Especificado | Telas T-SEC-53, T-SEC-56 e T-SEC-57; `uk_os_box_ativo`; sem diagrama |
| BL-011 | Execução e conclusão da OS, com histórico | US-028, US-027 | UC-013, UC-014 | RNF-010 | Must | Modelado | DS-008, DE-001; telas T-SEC-46 a T-SEC-49 |
| BL-012 | Lista, informações e correção da OS | US-012, US-015, US-009 | UC-014 | RNF-013 | Should | Modelado | DS-017, DS-020, DA-014 (diagramas com `UC-000` no GitLab) |
| BL-013 | Cadastro, consulta, edição e exclusão de peças | US-019, US-020, US-021, US-022 | UC-017, UC-021, UC-022 | RNF-001, RNF-003 | Must | Especificado | Telas T-EST-04 a T-EST-10; UC sem diagramas |
| BL-014 | Lista e filtro de peças e alerta de estoque baixo | US-023, US-024 | UC-020 | RNF-006 | Must | Especificado | Telas T-EST-01 a T-EST-03 e T-EST-11; UC sem diagramas |
| BL-015 | Cadastro e consulta de distribuidoras | (sem história) | UC-015, UC-016, UC-018, UC-019 | RNF-001 | Must | Modelado em parte | DS-010, DS-011, DA-009, DA-010; telas T-EST-12 a T-EST-17; UC-018 e UC-019 sem diagramas |

## M3 Histórico, relatórios e qualidade

| ID | Item | Histórias | UC | RNF | MoSCoW | Estado | Evidência |
|---|---|---|---|---|---|---|---|
| BL-016 | Histórico do veículo por placa | US-029 | UC-012 | RNF-005, RNF-006 | Must | Especificado | Telas T-SEC-18 a T-SEC-21; sem UC próprio |
| BL-017 | Relatório da ordem de serviço | (sem história) | UC-023 | RNF-005 | Must | Especificado | Tela T-GER-01; UC sem diagramas |
| BL-018 | Métricas do Kanban com dados do GitLab | (transversal) | (todos) | RNF-018 | Must | Pendente | [02-processo/metricas](../02-processo/metricas/README.md) com dados de exemplo |
| BL-019 | Senha guardada como hash | US-001 | Autenticar-se | RNF-008 | Must | Pendente | `func_senha` sem verificação em `schema.sql` |
| BL-020 | Retirada do veículo apenas por quem o entregou | US-002 | UC-013 | RNF-010 | Should | Pendente | Sem tabela ou coluna de entrada e retirada no banco |
| BL-021 | Histórico de status não editável | US-018, US-027 | UC-007, UC-013 | RNF-011 | Should | Pendente | Sem restrição nas tabelas de histórico |
| BL-022 | Cópia de segurança e prazo de guarda do histórico | (transversal) | (todos) | RNF-016, RNF-017 | Should | Pendente | Sem rotina de backup; pergunta 9 da RFP |
| BL-023 | Teste de usabilidade com o protótipo | US-016, US-017 | UC-006, UC-009, UC-010 | RNF-012 | Should | Pendente | Sem teste com usuários registrado |
| BL-024 | Orientação inicial na tela de histórico | US-030 | UC-012 | RNF-013 | Could | Especificado | Tela T-SEC-17 |
| BL-025 | Inventário de dados pessoais (LGPD) | (transversal) | (todos) | RNF-020 | Could | Pendente | `pessoa` guarda CPF, data de nascimento e endereço |

## Itens sem UC próprio: decisão de escopo pendente

Estes itens têm RF ou aparecem na ata da reunião com o cliente, mas não têm caso de uso próprio no catálogo (divergência 4 em [requisitos-funcionais.md](requisitos-funcionais.md#divergências)). Até a equipe decidir, ficam ligados ao UC mais próximo ou fora do backlog.

| Item | RF | Situação no código | Decisão necessária |
|---|---|---|---|
| Autenticação | RF-001 a RF-004 | Banco: `func_login`, `func_senha`, `uk_funcionario_login`; tela T-PUB-01. Nos diagramas, "Autenticar-se" só aparece como `<<include>>` | Criar UC próprio ou manter como inclusão |
| Histórico do veículo por placa | RF-026 a RF-029 | Consulta sobre `ordem_servico`, `orcamento` e `veiculo`; telas T-SEC-17 a T-SEC-21 | Criar UC próprio ou manter sob UC-012 |
| Agenda dos boxes | RF-032, RF-035 a RF-037 | Coluna gerada `os_box_ativo` e `uk_os_box_ativo`; telas T-SEC-53 a T-SEC-57 | Criar UC próprio ou manter sob UC-013 e UC-014 |
| Retirada do veículo | RF-033 | Sem tabela ou coluna de entrada e retirada | Criar a estrutura no banco e o UC, ou tirar do escopo |
| Pagamento, inclusive parcelado | Sem RF | Tabelas `pagamento` e `pagamento_parcelas`; ata de 26/08/2026 | Criar RF e UC ou tirar do escopo (pergunta 6 da RFP) |
| Peças trazidas pelo cliente | Sem RF | Sem estrutura no banco; ata de 26/08/2026 | Criar regra na RF-02 (cobrança só da mão de obra) |

## Definição de Pronto para entrar no backlog (Definition of Ready)

Um item só entra em milestone quando:

1. Tem ator (ACT-01 a ACT-04), caso de uso (UC-001 a UC-023) e história com o título no padrão `US-0XX - RF-0Y - <nome>`, número único e critérios de aceite na estrutura completa `Dado` / `Quando` / `Então` / `E`.
2. Cita os RF e RNF que afeta, com IDs existentes em [requisitos-funcionais.md](requisitos-funcionais.md) e [requisitos-nao-funcionais.md](requisitos-nao-funcionais.md).
3. Tem regra de negócio conferida no banco ([06-banco-de-dados](../06-banco-de-dados/README.md)); conflitos foram registrados em Divergências.
4. Lista as telas do protótipo e os modelos IFML afetados.
5. Identifica mudança no `schema.sql`. Mudança que apaga dados exige confirmação explícita antes de entrar.
6. Tem as labels `prio::`, `size::` e `type::` no GitLab e está ligado ao RF de origem.

## Definição de Pronto (Definition of Done)

Um item só é concluído quando:

1. O diagrama está no arquivo do Figma "Gestão de Oficina Mecânica", na página correspondente.
2. A issue tem a seção "Diagrama" com o link para o quadro no Figma, e o título do quadro tem link de volta para a issue.
3. O título da issue segue o padrão de rastreabilidade (`DS-0XX | UC-0YY - <nome>`, `DA-0XX | DS-0YY - <nome>`).
4. As telas do protótipo e os modelos IFML refletem a história e os RF do item.
5. A regra foi conferida contra o `schema.sql`, e o README do banco registra o que o banco garante e o que fica com a aplicação.
6. A documentação desta pasta e a [matriz de rastreabilidade](../07-rastreabilidade/matriz.md) estão atualizadas.
7. A métrica dos RNF afetados foi verificada e registrada na tabela do requisito.
8. Outro integrante revisou o artefato antes do fechamento da issue.

## Veja também

- [Requisitos não funcionais](requisitos-nao-funcionais.md)
- [Requisitos funcionais](requisitos-funcionais.md)
- [Histórias de usuário](historias-de-usuario.md)
- [Rastreabilidade de requisitos](rastreabilidade-requisitos.svg)
- [Casos de uso](../05-modelagem/casos-de-uso/README.md)
- [Milestone 1](../09-entregas/milestone-1.md)
- [Milestone 2](../09-entregas/milestone-2.md)
- [Milestone 3](../09-entregas/milestone-3.md)
- [Template de história de usuário](../templates/historia-de-usuario.md)
