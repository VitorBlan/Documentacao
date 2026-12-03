# Requisitos não funcionais

Milestone 1 (requisitos) · Unidade de requisitos da disciplina Engenharia de Software (Fábrica de Software I) · Bancada

Este documento lista os requisitos não funcionais (RNF) do Bancada, derivados das issues RNF-01 a RNF-05 do GitLab ([#45](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/45), [#46](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/46), [#47](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/47), [#48](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/48) e [#49](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/49)), da RFP, da ata da reunião com o cliente, do banco e do protótipo. Cada RNF traz tipo, métrica verificável e evidência com caminho relativo à pasta `docs`. A issue de origem aparece entre parênteses no nome do requisito. Os requisitos funcionais que cada RNF afeta estão em [requisitos-funcionais.md](requisitos-funcionais.md).

## Como ler

Tipos usados: produto, desempenho, segurança, usabilidade, disponibilidade, organizacional e externo.

Estados:

| Estado | Significado |
|---|---|
| Atendido | O banco, o protótipo ou o repositório cumprem o requisito, com evidência |
| Parcial | Cumprido em parte, ou dependente da aplicação, que ainda não existe |
| Lacuna | Nada no repositório cumpre o requisito |
| Não medido | Meta proposta; não há aplicação em funcionamento para medir |

Metas marcadas como "proposta" são sugestões do grupo de requisitos, porque as issues descrevem os RNF em linguagem qualitativa. Dependem das respostas do cliente à seção 12 da [RFP](../01-visao/rfp.md#12-perguntas-em-aberto-ao-cliente).

## Resumo

| Tipo | Total | Atendido | Parcial | Lacuna | Não medido |
|---|---:|---:|---:|---:|---:|
| Produto | 4 | 3 | 1 | 0 | 0 |
| Desempenho | 2 | 1 | 0 | 0 | 1 |
| Segurança | 5 | 0 | 3 | 2 | 0 |
| Usabilidade | 3 | 0 | 2 | 0 | 1 |
| Disponibilidade | 3 | 0 | 0 | 2 | 1 |
| Organizacional | 2 | 0 | 2 | 0 | 0 |
| Externo | 3 | 1 | 1 | 1 | 0 |
| **Total** | **22** | **5** | **9** | **5** | **3** |

## Produto

Qualidade interna do software: integridade, rastreabilidade e implantação do banco.

| ID | Requisito | Métrica verificável | Evidência no repositório | Estado |
|---|---|---|---|---|
| RNF-001 | Integridade dos dados garantida pelo SGBD (RNF-05) | Nenhum CPF, e-mail, placa, código de peça ou OS por orçamento duplicado; estoque nunca negativo; status sempre dentro da lista e na ordem do ciclo. Verificado com inserções e alterações de teste | `schema.sql` (chaves únicas `uk_*`, 17 restrições `CHECK`, 5 gatilhos); conferência em MySQL 8.0.46 registrada no [README do banco](../06-banco-de-dados/README.md#regras-que-o-banco-garante) | Atendido |
| RNF-002 | Gravação sem perda em caso de falha (RNF-05) | Orçamento, itens e histórico gravados na mesma transação: uma falha no meio não deixa orçamento sem itens nem mudança de status sem histórico | Tabelas InnoDB (transacionais) em `schema.sql`. O uso de transação depende da aplicação, que ainda não existe | Parcial |
| RNF-003 | Exclusão sem perda de rastro (RNF-05) | Nenhum registro referenciado é apagado; peça usada em orçamento ou OS só é desativada | 27 chaves estrangeiras sem `CASCADE` (`NO ACTION`); `peca.peca_ativo` em `schema.sql` | Atendido |
| RNF-004 | Banco criado por script versionado | Um MySQL 8.0.16 ou superior vazio recebe todo o banco executando só o `schema.sql` | [schema.sql](../06-banco-de-dados/schema.sql) com cabeçalho de convenções; [README do banco](../06-banco-de-dados/README.md#sgbd-e-ferramentas) | Atendido |

## Desempenho

Tempo de resposta e volume de dados.

| ID | Requisito | Métrica verificável | Evidência no repositório | Estado |
|---|---|---|---|---|
| RNF-005 | Tempo de resposta das consultas (RNF-03) | Proposta: consultas de histórico por placa, de estoque e de relatório respondem em até 2 s em 95% das requisições, com a base povoada com cinco anos de atendimentos | Nenhuma medição no repositório: a aplicação não existe. O tempo aceitável depende da pergunta 1 da [RFP](../01-visao/rfp.md#12-perguntas-em-aberto-ao-cliente) | Não medido |
| RNF-006 | Índices nas colunas de consulta (RNF-03) | Toda consulta frequente usa índice: placa, nome, categoria e quantidade da peça, status e data do orçamento, históricos por orçamento e por OS | `uk_veiculo_placa`, `ix_nome_peca`, `ix_cate_peca`, `ix_esto_peca`, `ix_orcamento_01`, `ix_orcamento_02`, `ix_orcamento_orhi`, `ix_os_oshi` em `schema.sql` | Atendido |

## Segurança

Autenticação, autorização e registro de autoria.

| ID | Requisito | Métrica verificável | Evidência no repositório | Estado |
|---|---|---|---|---|
| RNF-007 | Acesso somente com login e senha (RNF-02) | Nenhuma tela além do login abre sem sessão válida; login único por funcionário | `funcionario.func_login` e `func_senha`, `uk_funcionario_login`, `ck_func_acesso`; tela T-PUB-01. Não há aplicação que exija a sessão | Parcial |
| RNF-008 | Senha guardada como hash | Proposta: `func_senha` guarda só o hash da senha; nenhuma tela ou relatório exibe a senha | `func_senha VARCHAR(100)` em `schema.sql`; o banco não verifica se o valor é um hash | Lacuna |
| RNF-009 | Acesso às áreas conforme o perfil | Secretária, estoquista e gerente acessam apenas as áreas do site map; tentativa de abrir outra área é recusada | Site map com três perfis ([site-map.md](../04-prototipo/site-map.md)); perfil derivado de `funcao.funo_funcao`. Não há coluna de perfil nem aplicação | Parcial |
| RNF-010 | Autoria das ações relevantes (RNF-02) | 100% das mudanças de status de orçamento e de OS geram linha de histórico com funcionário e data/hora | `orcamento_historico` e `ordem_servico_historico` (`func_id`, `*_CRIADO_EM`). Nenhum gatilho grava o histórico: a gravação é da aplicação | Parcial |
| RNF-011 | Histórico de status não editável | Proposta: nenhuma linha de histórico pode ser alterada ou apagada depois de gravada | Sem restrição ou gatilho em `schema.sql` que impeça `UPDATE` ou `DELETE` nas tabelas de histórico | Lacuna |

## Usabilidade

Facilidade de aprendizado e de uso pela equipe da oficina.

| ID | Requisito | Métrica verificável | Evidência no repositório | Estado |
|---|---|---|---|---|
| RNF-012 | Operação sem treinamento extenso (RNF-01) | Proposta: em teste com o protótipo navegável, a secretária conclui sem ajuda as tarefas de balcão (identificar o cliente, abrir o orçamento e registrar a decisão) em pelo menos 4 de cada 5 tentativas | Protótipo navegável no Figma "Gestão de Oficina Mecânica". Não houve teste com usuários | Não medido |
| RNF-013 | Estados vazios e mensagens de erro desenhados | Toda tela de consulta tem estado inicial, estado sem resultado e mensagem de erro | Telas T-SEC-17, T-SEC-18, T-SEC-19, T-SEC-22 e T-EST-03. A Agenda dos boxes sem box ocupado não tem estado vazio (UX-08 do [protótipo](../04-prototipo/README.md)) | Parcial |
| RNF-014 | Interface em português, com menu lateral por perfil | Todas as telas em português, com o menu lateral do perfil sempre visível | Wireframes de [04-prototipo](../04-prototipo/README.md); o menu lateral de cada perfil ainda precisa seguir o site map (PN-03) | Parcial |

## Disponibilidade

Continuidade do serviço e guarda dos dados.

| ID | Requisito | Métrica verificável | Evidência no repositório | Estado |
|---|---|---|---|---|
| RNF-015 | Disponibilidade no horário da oficina (RNF-04) | Proposta: disponível em todo o horário de funcionamento da oficina; manutenções programadas só fora desse horário | Nenhum ambiente de implantação definido. O horário depende da pergunta 2 da [RFP](../01-visao/rfp.md#12-perguntas-em-aberto-ao-cliente) | Não medido |
| RNF-016 | Cópia de segurança do banco (RNF-05) | Proposta: backup diário do banco, com retenção de 7 dias e restauração testada | Não há rotina de backup no repositório | Lacuna |
| RNF-017 | Tempo de guarda do histórico | Prazo de guarda do histórico do veículo e das OS definido com o cliente e aplicado | Sem definição; pergunta 9 da [RFP](../01-visao/rfp.md#12-perguntas-em-aberto-ao-cliente) | Lacuna |

## Organizacional

Processo de entrega, governança e registro das decisões.

| ID | Requisito | Métrica verificável | Evidência no repositório | Estado |
|---|---|---|---|---|
| RNF-018 | Gestão no GitLab com Kanban e métricas | Toda issue tem labels `prio::`, `size::` e `type::` e milestone; métricas Cycle Time, Lead Time, Throughput, WIP e Rework Rate calculadas a partir do export do GitLab | Issues do [projeto2](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2). A RF-04 (#17) não tem labels nem milestone; as métricas de [02-processo](../02-processo/metricas/README.md) ainda usam dados de exemplo | Parcial |
| RNF-019 | Documentação do projeto versionada no repositório | Cada artefato do projeto tem documento em `milestone_3/docs`, atualizado no mesmo commit que muda o artefato | Pasta `milestone_3/docs` do repositório; [CHANGELOG](../CHANGELOG.md) | Parcial |

## Externo

Exigências de lei, do cliente e do ambiente de uso.

| ID | Requisito | Métrica verificável | Evidência no repositório | Estado |
|---|---|---|---|---|
| RNF-020 | Tratamento de dados pessoais conforme a LGPD | Inventário dos dados pessoais publicado; prazo de eliminação a pedido do titular definido com o cliente | `pessoa` guarda nome, CPF, data de nascimento, telefone, e-mail e endereço. Não há política de privacidade nem de retenção | Lacuna |
| RNF-021 | Plataforma web | O sistema é usado pelo navegador, em telas de 1440 × 900 | Decisão da reunião de 26/08/2026 (issue #2); protótipo desenhado em 1440 × 900 | Parcial |
| RNF-022 | Ferramentas sem licença paga | Todo o projeto usa ferramentas gratuitas ou com licença educacional | GitLab institucional, Figma (Education) e MySQL Community ([RFP](../01-visao/rfp.md), seção 6) | Atendido |

## Divergências

Diferenças encontradas entre as issues de RNF, a RFP, a ata da reunião e o banco. A ordem segue a importância para o backlog.

1. **Metas sem número.** RNF-01, RNF-03 e RNF-04 não têm valor verificável no GitLab. As métricas de RNF-005, RNF-012 e RNF-015 são propostas da equipe e precisam ser confirmadas com o cliente.
2. **Matrícula ou login.** A RNF-02 fala em "matrícula e senha"; o banco usa `func_login`. A equipe deve escolher um termo e atualizar a issue ou o glossário.
3. **Senha sem garantia de hash.** A RNF-02 exige autenticação, mas o banco aceita qualquer texto em `func_senha` (RNF-008).
4. **Autoria depende da aplicação.** A RNF-02 exige registrar quem aprovou o orçamento e quem mudou o status da OS. As tabelas de histórico existem, mas nenhum gatilho as preenche, e o banco não impede editá-las (RNF-010 e RNF-011).
5. **Cópia de segurança e retenção.** A RNF-05 cita perda de dados em caso de falha, mas nenhum RNF do GitLab trata de backup nem do tempo de guarda do histórico (RNF-016 e RNF-017).
6. **Perfis de acesso sem RNF.** A decisão de três perfis com login (secretária, estoquista e gerente) não tem issue de RNF; RNF-009 registra o requisito.
7. **Classificação das issues.** As cinco issues de RNF usam `type::Feature`. O texto da RNF-01 termina com um caractere solto ("extenso.eu").
8. **Plataforma web sem RNF.** A ata de 26/08/2026 define a interface web como plataforma principal, mas não há issue de RNF; RNF-021 registra o requisito.

## Veja também

- [Requisitos funcionais](requisitos-funcionais.md)
- [Histórias de usuário](historias-de-usuario.md)
- [Backlog priorizado](backlog.md)
- [Rastreabilidade de requisitos](rastreabilidade-requisitos.svg)
- [Casos de uso](../05-modelagem/casos-de-uso/README.md)
- [Modelo de classes](../05-modelagem/classes/README.md)
- [Modelo de dados](../06-banco-de-dados/README.md)
- [Monitorias de qualidade](../08-qualidade/monitorias.md)
- [Milestone 1](../09-entregas/milestone-1.md)
- [Template de requisito](../templates/requisito.md)
