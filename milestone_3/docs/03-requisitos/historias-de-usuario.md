# Histórias de usuário

Milestone M1 · Unidade: Engenharia de Software (Fábrica de Software I) · Pasta `03-requisitos/`

Este documento detalha os casos de uso UC-001 a UC-023 nas 30 histórias de usuário registradas no GitLab do projeto (US-001 a US-030, sem US-025, e a história de agenda de boxes, registrada como "US -20" na issue #42). Os critérios de aceite em Gherkin seguem o texto das issues, o banco ([schema.sql](../06-banco-de-dados/schema.sql)) e o protótipo. Quando a issue diverge do banco ou de uma decisão do grupo, o cenário recebe a tag `@defeito`; quando a regra esperada não é cumprida pelo banco nem pelo protótipo, recebe `@lacuna`; quando a issue não tem critério verificável, a equipe escreveu um cenário `@proposta`. As divergências estão na seção [Divergências](#divergências), no fim do documento.

## Índice

| US | Título | Ator | UC | MoSCoW | Depende de |
|---|---|---|---|---|---|
| [US-001](#us-001-autenticação-da-secretária) | Autenticação da secretária | ACT-01 Secretária | Autenticar-se | Must | — |
| [US-003](#us-003-cadastro-do-cliente) | Cadastro do cliente | ACT-01 Secretária | UC-001 | Must | US-001 |
| [US-004](#us-004-atualização-cadastral-do-cliente) | Atualização cadastral do cliente | ACT-01 Secretária | UC-002 | Should | US-003 |
| [US-010](#us-010-listagem-de-clientes-cadastrados) | Listagem de clientes cadastrados | ACT-01 Secretária | UC-003 | Should | US-003 |
| [US-005](#us-005-relatórios-e-controle-de-acesso) | Relatórios e controle de acesso | ACT-01 Secretária | UC-003 | Should | US-003 |
| [US-006](#us-006-cadastro-do-carro) | Cadastro do carro | ACT-01 Secretária | UC-004 | Must | US-003 |
| [US-007](#us-007-atualização-cadastral-do-carro) | Atualização cadastral do carro | ACT-01 Secretária | UC-005 | Should | US-006 |
| [US-016](#us-016-montar-o-orçamento-da-os) | Montar o orçamento da OS | ACT-02 Mecânico | UC-006 | Must | US-006 |
| [US-018](#us-018-consultar-o-histórico-de-status-do-orçamento) | Consultar o histórico de status do orçamento | ACT-03 Gerente | UC-007 | Should | US-017 |
| [US-026](#us-026-filtrar-orçamentos-por-status) | Filtrar orçamentos por status | ACT-01 Secretária | UC-007 | Should | US-016 |
| [US-011](#us-011-listagem-de-carros-cadastrados) | Listagem de carros cadastrados | ACT-01 Secretária | UC-008 | Should | US-006 |
| [US-017](#us-017-registrar-a-decisão-do-cliente-sobre-o-orçamento) | Registrar a decisão do cliente sobre o orçamento | ACT-01 Secretária | UC-009 | Must | US-016 |
| [US-013](#us-013-visualizar-perfil-do-cliente) | Visualizar perfil do cliente | ACT-01 Secretária | UC-011 | Should | US-003 |
| [US-014](#us-014-visualização-das-informações-do-carro) | Visualização das informações do carro | ACT-01 Secretária | UC-012 | Should | US-006 |
| [US-029](#us-029-consultar-histórico-do-veículo-por-placa) | Consultar histórico do veículo por placa | ACT-01 Secretária | UC-012 | Must | US-028 |
| [US-030](#us-030-ver-orientação-inicial-ao-abrir-a-tela-de-histórico) | Ver orientação inicial ao abrir a tela de histórico | ACT-01 Secretária | UC-012 | Could | US-029 |
| [US-028](#us-028-alterar-os-status-de-uma-os) | Alterar os status de uma OS | ACT-01 Secretária | UC-013 | Must | #42 |
| [US-027](#us-027-consultar-o-histórico-de-status-da-os) | Consultar o histórico de status da OS | ACT-03 Gerente | UC-013 | Must | US-028 |
| [US-002](#us-002-registro-de-retirada) | Registro de retirada | ACT-01 Secretária | UC-013 | Should | US-028 |
| [US-008](#us-008-cadastro-da-os) | Cadastro da OS | ACT-01 Secretária | UC-014 | Must | US-017 |
| [#42](#42-organizar-minha-agenda-de-boxes) | Organizar minha agenda de boxes | ACT-02 Mecânico | UC-014 | Must | US-008 |
| [US-012](#us-012-listagem-de-os) | Listagem de OS | ACT-01 Secretária | UC-014 | Should | US-008 |
| [US-015](#us-015-visualização-das-informações-de-uma-os) | Visualização das informações de uma OS | ACT-01 Secretária | UC-014 | Should | US-008 |
| [US-009](#us-009-atualização-da-os) | Atualização da OS | ACT-01 Secretária | UC-014 | Should | US-015 |
| [US-019](#us-019-cadastrar-uma-nova-peça-no-estoque) | Cadastrar uma nova peça no estoque | ACT-04 Estoquista | UC-017 | Must | US-001 |
| [US-023](#us-023-filtrar-e-buscar-peças-no-estoque) | Filtrar e buscar peças no estoque | ACT-04 Estoquista | UC-020 | Must | US-019 |
| [US-024](#us-024-ser-alertado-quando-o-estoque-de-uma-peça-estiver-baixo) | Ser alertado quando o estoque de uma peça estiver baixo | ACT-04 Estoquista | UC-020 | Must | US-019 |
| [US-020](#us-020-visualizar-os-detalhes-de-uma-peça) | Visualizar os detalhes de uma peça | ACT-04 Estoquista | UC-021 | Must | US-019 |
| [US-021](#us-021-editar-as-informações-de-uma-peça) | Editar as informações de uma peça | ACT-04 Estoquista | UC-022 | Must | US-020 |
| [US-022](#us-022-excluir-uma-peça-do-estoque) | Excluir uma peça do estoque | ACT-04 Estoquista | UC-022 | Must | US-019 |

## Convenções

- Formato: **Como** `<ator>`, **quero** `<ação>`, **para** `<benefício>`. O texto é o da issue, com correção ortográfica. Atores conforme o [glossário](../01-visao/glossario.md): ACT-01 Secretária, ACT-02 Mecânico (sem login), ACT-03 Gerente e ACT-04 Estoquista.
- Vínculo com requisitos funcionais: cada história cita o UC, os RF de [requisitos-funcionais.md](requisitos-funcionais.md) que detalha, a prioridade e a issue do GitLab. Quando nenhum UC do catálogo cobre a história, ela foi ligada ao UC mais próximo (ver [Divergências](#divergências), D-12).
- Mensagens: não há código da aplicação. As mensagens e os estados citados nos cenários são os das issues e das telas do protótipo; as regras de dados são as do banco.
- Gherkin em português: `Funcionalidade`, `Cenário`, `Dado`, `Quando`, `Então`, `E`, na estrutura completa exigida pelo professor.
- Tags: `@lacuna` (o banco e o protótipo não cumprem a regra esperada), `@defeito` (critério da issue que contradiz o banco ou uma decisão do grupo) e `@proposta` (cenário escrito pela equipe, porque a issue não tem critério verificável; deve ser revisado e copiado para a issue).

## Autenticar-se (incluído por todos os UC)

### US-001 Autenticação da secretária

**Como** secretária (ACT-01), **quero** ter acesso privilegiado ao sistema, **para** cadastrar carros e clientes e modificar o status de clientes, OS e carros.

- Vínculo: Autenticar-se · RF: RF-001 a RF-004 · Prioridade: Must · Tamanho: M · Issue: [#5](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/5)
- Regras: Login único (`uk_funcionario_login`); login e senha existem juntos (`ck_func_acesso`). Só funcionário com login entra; cada perfil vê apenas as suas áreas (RF-004). A RNF-02 fala em "matrícula e senha".

```gherkin
Funcionalidade: Autenticação da secretária

  Cenário: login com credenciais de usuário privilegiado
    Dado que tenho o login e a senha de um usuário privilegiado
    Quando informo essas credenciais na tela de login
    Então sou redirecionada para a seção de funcionários
    E as operações privilegiadas ficam liberadas (cadastro, atualização de informações do cliente etc.)

  Cenário: login com informação faltando ou incorreta
    Dado que o login ou a senha de um usuário privilegiado está faltando ou incorreto
    Quando tento fazer login no sistema
    Então o login falha

  Cenário: login de usuário não privilegiado
    Dado que tenho o login e a senha de um usuário não privilegiado
    Quando tento fazer login no sistema
    Então o login falha
```

## UC-001 Cadastro de cliente

### US-003 Cadastro do cliente

**Como** secretária (ACT-01), **quero** registrar o cliente para a elaboração da OS ou a retirada do veículo, **para** saber quem apresentou e quem retirou o veículo.

- Vínculo: UC-001 · RF: RF-005, RF-006 · Prioridade: Must · Tamanho: M · Issue: [#7](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/7)
- Regras: CPF e e-mail únicos (`uk_pessoa_cpf`, `uk_pessoa_email`). Nome, CPF, data de nascimento, telefone, e-mail, contato preferencial, logradouro, número e bairro são obrigatórios; CEP, complemento e observações são opcionais.

```gherkin
Funcionalidade: Cadastro de cliente

  Cenário: cadastro com dados válidos
    Dado que estou autenticada
    E tenho as informações pessoais do cliente que trouxe o veículo: nome completo, CPF, telefone celular e endereço (rua, número, bairro e CEP)
    Quando preencho a seção de cadastro de cliente e confirmo
    Então um novo cliente é cadastrado na oficina

  Cenário: CPF já cadastrado
    Dado que estou autenticada
    E tenho as informações pessoais de um cliente cujo CPF já está no sistema
    Quando tento cadastrá-lo na seção de cadastro de cliente
    Então o cadastramento falha
    E nenhum cliente novo é cadastrado
```

O banco também exige e-mail único, data de nascimento e contato preferencial (`pessoa`), campos que a história não cita.

## UC-002 Atualizar informações do cliente

### US-004 Atualização cadastral do cliente

**Como** secretária (ACT-01), **quero** atualizar as informações de um cliente no sistema, **para** que, quando o serviço for concluído ou por uma questão de marketing, eu possa entrar em contato por um telefone ou e-mail correto.

- Vínculo: UC-002 · RF: RF-007, RF-008 · Prioridade: Should · Tamanho: M · Issue: [#8](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/8)
- Regras: A atualização não pode repetir CPF ou e-mail de outro cliente (`uk_pessoa_cpf`, `uk_pessoa_email`). A data da alteração é gravada em `PESS_ATUALIZADO_EM`.

```gherkin
Funcionalidade: Atualização cadastral do cliente

  Cenário: atualização de dados desatualizados
    Dado que estou autenticada
    E há informações desatualizadas do cliente no sistema
    Quando informo as novas informações do cliente e confirmo
    Então as informações do cliente são atualizadas

  Cenário: CPF já cadastrado para outro cliente
    Dado que estou autenticada
    E o novo CPF informado já consta como cadastrado no sistema
    Quando tento atualizar as informações do cliente
    Então a atualização é negada
    E é emitido um aviso de conflito de CPF
```

## UC-003 Visualizar lista de clientes cadastrados

### US-010 Listagem de clientes cadastrados

**Como** secretária (ACT-01), **quero** visualizar a lista de clientes, **para** saber quais clientes estão cadastrados e poder realizar ações em cada registro.

- Vínculo: UC-003 · RF: RF-009 · Prioridade: Should · Tamanho: M · Issue: [#16](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/16)
- Regras: Lista os registros de `pessoa` ligados a veículos; não existe tabela `cliente` (N-01 do banco).

```gherkin
Funcionalidade: Listagem de clientes

  Cenário: abrir a lista de clientes
    Dado que estou autenticada
    Quando abro a seção de lista de clientes
    Então os clientes cadastrados são listados na tela
    E tenho acesso à visualização do perfil e à atualização das informações de cada cliente
```

### US-005 Relatórios e controle de acesso

**Como** secretária (ACT-01), **quero** uma interface de busca de clientes, **para** pesquisar clientes já cadastrados.

- Vínculo: UC-003 · RF: RF-010 · Prioridade: Should · Tamanho: M · Issue: [#9](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/9)
- Regras: Busca pelo nome em `pessoa.pess_nome`. O título da issue não corresponde ao conteúdo (D-04).

```gherkin
Funcionalidade: Busca de clientes cadastrados

  Cenário: busca pelo nome do cliente
    Dado que preciso das informações cadastradas de um cliente
    Quando pesquiso o nome do cliente na seção de busca de clientes
    Então encontro os dados do cliente já cadastrado
```

O título da issue fala em relatórios e controle de acesso, mas o conteúdo trata de busca de clientes (D-04).

## UC-004 Cadastro de um veículo

### US-006 Cadastro do carro

**Como** secretária (ACT-01), **quero** registrar o carro do cliente para a elaboração da OS ou a retirada do veículo, **para** saber qual veículo foi apresentado e retirado pelo cliente.

- Vínculo: UC-004 · RF: RF-011, RF-012 · Prioridade: Must · Tamanho: M · Issue: [#10](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/10)
- Regras: Placa única (`uk_veiculo_placa`), com até 7 caracteres. O veículo pertence a um cliente (`veiculo.pess_id`) e a um modelo, que pertence a uma marca (`carro_modelo.cama_id`). O ano é opcional.

```gherkin
Funcionalidade: Cadastro de veículo

  Cenário: cadastro com placa nova
    Dado que estou autenticada
    E o cadastro do cliente já foi realizado
    E tenho as informações do carro: placa, marca, modelo e ano
    Quando preencho a seção de cadastro de veículo e confirmo
    Então um novo veículo é cadastrado no sistema

  Cenário: placa já cadastrada
    Dado que estou autenticada
    E o cadastro do cliente já foi realizado
    E tenho a marca, o modelo, o ano e uma placa de veículo já cadastrada
    Quando tento cadastrar um novo veículo com essa placa
    Então o cadastramento falha
    E é emitido um alerta de placa já cadastrada
```

## UC-005 Atualizar informações do veículo

### US-007 Atualização cadastral do carro

**Como** secretária (ACT-01), **quero** atualizar as informações do carro do cliente, **para** saber qual veículo foi apresentado e retirado pelo cliente e corrigir possíveis erros críticos.

- Vínculo: UC-005 · RF: RF-013, RF-014 · Prioridade: Should · Tamanho: M · Issue: [#11](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/11)
- Regras: A atualização não pode repetir a placa de outro veículo (`uk_veiculo_placa`).

```gherkin
Funcionalidade: Atualização cadastral do veículo

  Cenário: atualização com dados válidos
    Dado que estou autenticada
    E o cadastro do cliente já foi realizado
    E tenho as informações a serem atualizadas do carro
    Quando preencho a seção de atualização do veículo e confirmo
    Então as informações do veículo são atualizadas no sistema

  Cenário: placa já cadastrada em outro veículo
    Dado que estou autenticada
    E as informações a serem atualizadas incluem uma placa que já está cadastrada
    Quando tento atualizar as informações do veículo
    Então a atualização é negada
    E é emitido um alerta de placa já cadastrada
```

## UC-006 Cadastrar orçamento

### US-016 Montar o orçamento da OS

**Como** mecânico (ACT-02), **quero** lançar no orçamento os serviços e as peças de que o veículo precisa, com quantidade e valor, **para** que o balcão apresente ao cliente um valor com origem técnica, e não um chute.

- Vínculo: UC-006 · RF: RF-015, RF-016 · Prioridade: Must · Tamanho: M · Issue: [#22](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/22)
- Regras: O orçamento nasce `aberto` (`tg_orca_bi_status_inicial`) e passa a `orçado` (`tg_orca_bu_transicao`). Peças com quantidade maior que zero e preço não negativo (`ck_orpe_valores`); serviço com valor não negativo (`ck_orse_valor`); sem item repetido (chave composta). O valor total (`orca_valor`) é gravado pela aplicação.

```gherkin
Funcionalidade: Montagem do orçamento

  @defeito
  Cenário: lançar serviços e peças
    Dado uma OS "Aberta" com o problema relatado registrado na entrada
    Quando lanço os serviços e as peças previstas, cada um com quantidade e valor unitário
    Então a OS passa a "Orçada", com o total e a divisão entre peças e mão de obra
    E o orçamento fica registrado com o meu nome e a data/hora
```

No banco, "aberto" e "orçado" são status do orçamento, não da OS (D-06).

## UC-007 Visualizar lista de orçamentos feitos

### US-018 Consultar o histórico de status do orçamento

**Como** gestor da oficina (ACT-03), **quero** ver cada transição de status da OS com autor e data/hora, **para** saber onde o atendimento travou quando o cliente reclama da demora.

- Vínculo: UC-007 · RF: RF-017, RF-019 · Prioridade: Should · Tamanho: S · Issue: [#25](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/25)
- Regras: Cada mudança de status grava `orcamento_historico` com o novo status, o funcionário e a data/hora. O banco não grava o status anterior (N-11) e não impede alterar o histórico (D-15).

```gherkin
Funcionalidade: Histórico de status do orçamento

  Cenário: orçamento que já passou por vários status
    Dado uma OS que já passou por Aberta, Orçada e Aprovada
    Quando abro o histórico da OS
    Então vejo cada transição em ordem, com status anterior, novo status, autor e data/hora
    E a transição de aprovação mostra também o meio pelo qual o cliente respondeu

  Cenário: orçamento recém-aberto
    Dado uma OS recém-aberta
    Quando abro o histórico
    Então vejo apenas o registro da abertura, e não uma tela vazia sem explicação

  Cenário: tentativa de alterar o histórico
    Dado uma transição já gravada no histórico
    Quando tento alterá-la ou removê-la
    Então a ação é recusada, porque o histórico não é editável
```

O título da issue fala em OS, mas os status citados (Aberta, Orçada, Aprovada) são do orçamento; por isso o título desta seção usa "orçamento". A US-027 tem o mesmo título (D-02). No protótipo, esta história é a tela principal de Orçamentos.

### US-026 Filtrar orçamentos por status

**Como** secretária (ACT-01), **quero** filtrar os orçamentos já criados por status (aberto, orçado, aprovado), **para** encontrar meus orçamentos já criados.

- Vínculo: UC-007 · RF: RF-018 · Prioridade: Should · Tamanho: M · Issue: [#37](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/37)
- Regras: Status do orçamento: `aberto`, `orçado`, `aprovado` e `recusado` (`ck_orca_status`); índice `ix_orcamento_01` para a listagem por status.

```gherkin
Funcionalidade: Filtro de orçamentos por status

  Cenário: filtro registrado na issue
    Dado um orçamento já criado
    Quando procuro pelos status
    Então posso filtrar entre aberto, orçado e aprovado

  @proposta
  Cenário: filtrar por um status
    Dado que existem orçamentos com status aberto, orçado, aprovado e recusado
    Quando seleciono o status "orçado" no filtro
    Então vejo apenas os orçamentos com status orçado

  @proposta
  Cenário: status sem orçamentos
    Dado que nenhum orçamento está com status recusado
    Quando seleciono o status "recusado" no filtro
    Então vejo a mensagem de que não há orçamentos com esse status
```

A issue diz "filtrar as OS", mas se refere a orçamentos, e não cita o status recusado, que o protótipo tem (D-06).

## UC-008 Visualizar lista de veículos cadastrados

### US-011 Listagem de carros cadastrados

**Como** secretária (ACT-01), **quero** visualizar a lista de carros, **para** saber quais carros estão cadastrados e poder realizar ações em cada registro.

- Vínculo: UC-008 · RF: RF-020 · Prioridade: Should · Tamanho: M · Issue: [#18](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/18)
- Regras: Lista os registros de `veiculo`, com modelo, marca e cliente.

```gherkin
Funcionalidade: Listagem de veículos

  Cenário: abrir a lista de carros
    Dado que estou autenticada
    Quando abro a seção de lista de carros
    Então os carros cadastrados são listados na tela
    E tenho acesso à visualização e à atualização das informações de cada carro
```

## UC-009 Mudar o status do orçamento para recusado

### US-017 Registrar a decisão do cliente sobre o orçamento

**Como** secretária (ACT-01), **quero** registrar se o cliente aprovou ou recusou o orçamento, e por qual meio ele respondeu, **para** que nenhum serviço comece sem autorização e a oficina tenha como comprovar depois.

- Vínculo: UC-009 · RF: RF-021, RF-022, RF-023 · Prioridade: Must · Tamanho: M · Issue: [#24](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/24)
- Regras: Só orçamento `orçado` pode ser aprovado ou recusado (`tg_orca_bu_transicao`). Aprovação e recusa exigem o meio da resposta: presencial, telefone ou mensagem (`ck_orca_meio`, `ck_orca_decisao`).

```gherkin
Funcionalidade: Decisão do cliente sobre o orçamento

  @defeito
  Cenário: recusa do cliente
    Dado uma OS "Orçada"
    Quando registro a recusa do cliente com o motivo
    Então a OS passa a "Recusada"
    E o veículo entra na lista de liberação para devolução

  Cenário: aprovação sem orçamento
    Dado uma OS ainda "Aberta", sem orçamento
    Quando tento registrar uma aprovação
    Então a ação é recusada, porque não há valor a aprovar

  @proposta
  Cenário: aprovação do cliente
    Dado um orçamento "orçado"
    Quando registro a aprovação do cliente e o meio da resposta (presencial, telefone ou mensagem)
    Então o orçamento passa a "aprovado"
    E o histórico grava o meio da resposta, o meu nome e a data/hora
    E a OS pode ser criada a partir desse orçamento
```

A issue não tem o cenário de aprovação, que é o caminho principal da história (D-05).

## UC-010 Mudar o status do orçamento para aprovado

A aprovação do orçamento está na [US-017](#us-017-registrar-a-decisão-do-cliente-sobre-o-orçamento), na seção do UC-009, que trata da recusa e da aprovação.

## UC-011 Visualizar perfil do cliente

### US-013 Visualizar perfil do cliente

**Como** vendedora (ACT-01), **quero** visualizar o perfil do cliente, **para** saber as informações cadastradas e os carros vinculados a ele, além de poder atualizar suas informações, caso necessário.

- Vínculo: UC-011 · RF: RF-024 · Prioridade: Should · Tamanho: M · Issue: [#20](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/20)
- Regras: O perfil reúne `pessoa` e os veículos com `veiculo.pess_id` do cliente.

```gherkin
Funcionalidade: Perfil do cliente

  Cenário: abrir o perfil de um cliente
    Dado que estou autenticada
    Quando abro a seção de visualização do perfil do cliente
    Então vejo as informações do cliente
    E vejo os carros vinculados a ele
    E posso atualizar o perfil, se necessário
```

## UC-012 Visualizar informações do veículo

### US-014 Visualização das informações do carro

**Como** vendedora (ACT-01), **quero** visualizar o perfil de um carro, **para** saber as informações cadastradas para ele.

- Vínculo: UC-012 · RF: RF-025 · Prioridade: Should · Tamanho: M · Issue: [#21](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/21)
- Regras: Mostra `veiculo` com modelo e marca.

```gherkin
Funcionalidade: Informações do veículo

  Cenário: abrir as informações de um carro
    Dado que estou autenticada
    Quando abro a seção de visualização do perfil do carro
    Então vejo as informações do carro
    E posso acessar a atualização das informações desse carro, se necessário
```

### US-029 Consultar histórico do veículo por placa

**Como** secretária (ACT-01), **quero** consultar o histórico de um veículo informando a placa, **para** ver rapidamente os atendimentos, a quilometragem e os valores registrados na oficina.

- Vínculo: UC-012 · RF: RF-026, RF-027, RF-028 · Prioridade: Must · Tamanho: M · Issue: [#41](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/41)
- Regras: A placa identifica um único veículo (`uk_veiculo_placa`). O histórico junta `ordem_servico`, `orcamento`, `orcamento_servico`, `ordem_servico_peca`, `box` e o mecânico (`meca_id`).

```gherkin
Funcionalidade: Histórico do veículo por placa

  Cenário: placa cadastrada
    Dado que estou na tela de Histórico do veículo
    Quando informo a placa "RTA4C21" e clico em Consultar
    Então vejo os dados do veículo (modelo, proprietário, cliente desde)
    E vejo a última quilometragem, o total de atendimentos e a data do último atendimento
    E vejo a lista de ordens de serviço vinculadas, das mais recentes para as mais antigas

  Cenário: placa não cadastrada
    Dado que informei uma placa que não está cadastrada no sistema
    Quando clico em Consultar
    Então vejo a mensagem "Placa não encontrada"
    E vejo a indicação para conferir o número ou cadastrar o veículo em Cadastros › Veículos

  Cenário: placa em branco
    Dado que estou na tela de Histórico do veículo
    Quando clico em Consultar sem informar nenhuma placa
    Então a consulta não é realizada
    E recebo a indicação de que o campo placa precisa ser preenchido
```

### US-030 Ver orientação inicial ao abrir a tela de histórico

**Como** secretária (ACT-01), **quero** ver instruções claras de como buscar quando abro a tela de histórico do veículo, **para** saber o que fazer sem precisar perguntar a alguém.

- Vínculo: UC-012 · RF: RF-029 · Prioridade: Could · Tamanho: M · Issue: [#50](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/50)
- Regras: Regra de interface, sem efeito no banco. A issue registra a prioridade como "Desejável (a confirmar com o cliente)".

```gherkin
Funcionalidade: Orientação inicial do histórico do veículo

  Cenário: primeira abertura da tela
    Dado que abro a tela de Histórico do veículo sem ter feito nenhuma consulta nesta sessão
    Quando a tela carrega
    Então vejo o campo de placa vazio, com o exemplo de formato "Ex.: ABC1D23"
    E vejo a mensagem "Nenhuma consulta realizada"

  Cenário: limpar a placa após uma consulta
    Dado que já tenho o resultado de uma consulta anterior na tela
    Quando limpo o campo de placa
    Então a tela volta ao estado inicial, sem os resultados da consulta anterior
```

O texto da issue registra a prioridade como "Desejável (a confirmar com o cliente)".

## UC-013 Mudar status de uma OS para concluída

### US-028 Alterar os status de uma OS

**Como** secretária (ACT-01), **quero** poder alterar o status de uma OS, **para** poder acompanhar o andamento dela.

- Vínculo: UC-013 · RF: RF-030, RF-037 · Prioridade: Must · Tamanho: M · Issue: [#40](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/40)
- Regras: A OS muda na ordem `aberta` → `em execução` → `concluída` (`tg_os_bu_transicao`). Em execução ou concluída, exige box, mecânico e início (`ck_os_execucao`); concluída, exige fim não anterior ao início (`ck_os_conclusao`, `ck_os_periodo`).

```gherkin
Funcionalidade: Alteração de status da OS

  Cenário: critério registrado na issue
    Dado que preciso alterar o status de uma OS
    Quando ela está aprovada, em execução ou concluída
    Então posso alterar o status

  @proposta
  Cenário: iniciar a execução
    Dado uma OS aberta, com box e mecânico designados
    Quando altero o status para "em execução"
    Então a OS passa a "em execução"
    E o histórico grava o novo status, o meu nome e a data/hora de início

  @proposta
  Cenário: iniciar a execução sem box ou mecânico
    Dado uma OS aberta, sem box ou sem mecânico designado
    Quando tento alterar o status para "em execução"
    Então a alteração é recusada
    E vejo o aviso de que é preciso designar box e mecânico

  @proposta
  Cenário: concluir o serviço
    Dado uma OS em execução
    Quando altero o status para "concluída"
    Então a OS passa a "concluída"
    E o histórico grava o novo status, o meu nome e a data/hora de conclusão
    E o box fica livre para uma nova designação
```

### US-027 Consultar o histórico de status da OS

**Como** gestor da oficina (ACT-03), **quero** ver cada transição de status da OS (aberta → em execução → concluída), **para** acompanhar o andamento do serviço.

- Vínculo: UC-013 · RF: RF-031 · Prioridade: Must · Tamanho: M · Issue: [#39](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/39)
- Regras: Cada mudança grava `ordem_servico_historico` com o novo status, o funcionário e a data/hora. O banco não grava o status anterior (N-11).

```gherkin
Funcionalidade: Histórico de status da OS

  Cenário: critério registrado na issue
    Dado uma OS que já passou por aberta, em execução e concluída
    Quando abro o histórico da OS
    Então vejo em que status ela se encontra

  @proposta
  Cenário: transições em ordem
    Dado uma OS que já passou por aberta, em execução e concluída
    Quando abro o histórico da OS
    Então vejo cada transição em ordem, com status anterior, novo status, autor e data/hora
```

A issue não traz o "para" da história. O benefício acima foi completado pela equipe de documentação.

### US-002 Registro de retirada

**Como** secretária (ACT-01), **quero** modificar o status do veículo para retirado, **para** que o veículo seja liberado da oficina para o cliente.

- Vínculo: UC-013 · RF: RF-033 · Prioridade: Should · Tamanho: M · Issue: [#6](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/6)
- Regras: Não há status do veículo nem registro de quem entregou ou retirou (D-08). A regra de retirada apenas por quem entregou vem da ata de 26/08/2026.

```gherkin
Funcionalidade: Registro de retirada do veículo

  @defeito
  Cenário: retirada com dados corretos
    Dado que estou autenticada
    E o cliente que vai retirar o veículo, cadastrado previamente, informou seus dados corretamente
    Quando modifico o status do veículo para retirado
    Então o status do veículo é alterado para retirado
    E o cliente pode se dirigir ao carro e retirá-lo

  Cenário: dados do veículo incorretos
    Dado que estou autenticada
    E o cliente informou os dados do veículo incorretamente
    Quando tento buscar o veículo no sistema
    Então o pedido de retirada é negado

  @proposta
  Cenário: retirada por pessoa diferente da que entregou o veículo
    Dado que estou autenticada
    E o veículo foi entregue na oficina por outra pessoa
    Quando tento registrar a retirada
    Então a retirada é negada
    E vejo o aviso de que o veículo só pode ser retirado por quem o entregou
```

O terceiro cenário vem da regra aprovada na reunião de 26/08. O primeiro depende de um status do veículo que o banco não tem (D-08).

## UC-014 Criar OS

### US-008 Cadastro da OS

**Como** secretária (ACT-01), **quero** registrar uma ordem de serviço, **para** que ela fique guardada no sistema e possa ser visualizada e atualizada pelo mecânico chefe.

- Vínculo: UC-014 · RF: RF-034 · Prioridade: Must · Tamanho: M · Issue: [#12](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/12)
- Regras: A OS só nasce de orçamento `aprovado` (`tg_os_bi_orcamento_aprovado`), com status inicial `aberta` (`tg_os_bi_status_inicial`) e no máximo uma por orçamento (`uk_os_orcamento`) (D-07).

```gherkin
Funcionalidade: Cadastro de ordem de serviço

  @defeito
  Cenário: cadastro com a descrição do problema
    Dado que estou autenticada
    Quando abro a seção de cadastro de OS, preencho a descrição do problema e confirmo
    Então uma nova OS é registrada no sistema
    E o campo situação fica, por padrão, como "em andamento"

  Cenário: descrição do problema em branco
    Dado que estou autenticada
    Quando tento cadastrar uma nova OS sem preencher a descrição do problema
    Então o cadastro não é efetivado
    E é emitido um alerta de campo obrigatório não preenchido
```

Pela regra do grupo, a OS só nasce de um orçamento aprovado, com status inicial `aberta` (D-07).

### #42 Organizar minha agenda de boxes

**Como** mecânico (ACT-02), **quero** saber como será a minha rotina de trabalho, **para** organizar minha agenda de boxes.

- Vínculo: UC-014 · RF: RF-035, RF-036 · Prioridade: Must · Tamanho: M · Issue: [#42](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/42)
- Regras: Um box tem no máximo uma OS `em execução` (coluna gerada `os_box_ativo`, `uk_os_box_ativo`). O banco não verifica se o funcionário designado tem a função Mecânico.

```gherkin
Funcionalidade: Agenda dos boxes

  Cenário: critério registrado na issue
    Dado que preciso saber em quais carros vou trabalhar
    Quando chega uma ordem de serviço
    Então uma ordem de serviço é designada a mim

  @proposta
  Cenário: designar box e mecânico a uma OS
    Dado uma OS aberta, aguardando designação
    E um box livre
    Quando a secretária designa o box e o mecânico para a OS
    Então a OS aparece na agenda do mecânico, com o box designado

  @proposta
  Cenário: box ocupado
    Dado um box com uma OS em execução
    Quando a secretária tenta designar outra OS para esse box
    Então a designação é recusada
    E o box aparece como indisponível
```

### US-012 Listagem de OS

**Como** secretária (ACT-01), **quero** visualizar a lista de OS, **para** saber quais OS estão cadastradas e poder realizar ações em cada registro.

- Vínculo: UC-014 · RF: RF-038 · Prioridade: Should · Tamanho: M · Issue: [#19](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/19)
- Regras: Status da OS: `aberta`, `em execução` e `concluída` (`ck_os_status`).

```gherkin
Funcionalidade: Listagem de ordens de serviço

  Cenário: abrir a lista de OS
    Dado que estou autenticada
    Quando abro a seção de lista de OS
    Então as OS cadastradas são listadas na tela
    E tenho acesso à visualização e à atualização das informações de cada OS
```

### US-015 Visualização das informações de uma OS

**Como** secretária (ACT-01), **quero** visualizar as informações de uma OS cadastrada, **para** saber as informações registradas para ela.

- Vínculo: UC-014 · RF: RF-039 · Prioridade: Should · Tamanho: M · Issue: [#23](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/23)
- Regras: Mostra `ordem_servico` com orçamento, box, mecânico e histórico.

```gherkin
Funcionalidade: Informações da ordem de serviço

  Cenário: abrir as informações de uma OS
    Dado que estou autenticada
    Quando abro a seção de visualização de uma OS cadastrada
    Então vejo as informações da OS
    E posso acessar a atualização dessas informações
```

### US-009 Atualização da OS

**Como** secretária (ACT-01), **quero** atualizar as informações de uma OS, **para** que eventuais erros possam ser corrigidos.

- Vínculo: UC-014 · RF: RF-039 · Prioridade: Should · Tamanho: M · Issue: [#14](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/14)
- Regras: A OS não troca de orçamento (`tg_os_bu_transicao`). A unicidade é por orçamento (`uk_os_orcamento`), e não por carro (D-07).

```gherkin
Funcionalidade: Atualização de ordem de serviço

  Cenário: atualização com campos obrigatórios preenchidos
    Dado que estou autenticada
    E tenho as novas informações a serem registradas
    Quando preencho os campos obrigatórios e confirmo a atualização
    Então as informações da OS são atualizadas

  Cenário: carro que já tem OS registrada
    Dado que estou autenticada
    E o carro já tem uma OS registrada
    Quando tento atualizar as informações da OS
    Então a atualização é negada
    E é emitido um aviso de conflito de mais de uma OS para o mesmo carro

  Cenário: descrição da OS em branco
    Dado que estou autenticada
    Quando tento atualizar a OS sem preencher a descrição
    Então a atualização é negada
    E é emitido um aviso de ausência de campo obrigatório
```

## UC-015 Cadastrar distribuidora

Sem história no GitLab: a issue do caso de uso aponta para `US-000` (D-13). Os requisitos estão em RF-040 e RF-041.

## UC-016 Atualizar informações da distribuidora

Sem história no GitLab: a issue do caso de uso aponta para `US-000` (D-13). O requisito está em RF-042.

## UC-017 Cadastrar peça

### US-019 Cadastrar uma nova peça no estoque

**Como** funcionário de estoque (ACT-04), **quero** cadastrar uma nova peça informando nome, código, quantidade, valor unitário e fornecedor, **para** manter o estoque atualizado com o que a oficina realmente tem disponível.

- Vínculo: UC-017 · RF: RF-043, RF-044 · Prioridade: Must · Tamanho: M · Issue: [#31](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/31)
- Regras: Código único (`uk_peca_codigo`); estoque não negativo (`ck_peca_estoque`); preço e estoque mínimo não negativos (`ck_peca_valores`). O fornecedor fica em `peca_distribuidora`.

```gherkin
Funcionalidade: Cadastro de peça

  @proposta
  Cenário: cadastro com dados válidos
    Dado que estou autenticada
    E tenho o nome, o código, a categoria, a quantidade, o valor unitário e o fornecedor da peça
    Quando preencho o cadastro de peça e confirmo
    Então a peça é cadastrada no estoque
    E passa a aparecer na listagem de peças

  @proposta
  Cenário: código já cadastrado
    Dado que estou autenticada
    E o código informado já pertence a outra peça
    Quando tento cadastrar a peça
    Então o cadastro é recusado
    E vejo o aviso de código já cadastrado

  @proposta
  Cenário: quantidade negativa
    Dado que estou autenticada
    Quando tento cadastrar uma peça com quantidade menor que zero
    Então o cadastro é recusado
    E vejo o aviso de que a quantidade não pode ser negativa
```

## UC-018 Visualizar lista de distribuidoras

Sem história no GitLab: a issue do caso de uso aponta para `US-000` (D-13). O requisito está em RF-045.

## UC-019 Visualizar informações da distribuidora

Sem história no GitLab: a issue do caso de uso aponta para `US-000` (D-13). O requisito está em RF-046.

## UC-020 Visualizar lista de peças

### US-023 Filtrar e buscar peças no estoque

**Como** funcionário de atendimento (ACT-04), **quero** filtrar as peças por nome, código ou categoria, combinando mais de um critério, **para** encontrar rapidamente o item de que preciso sem rolar a lista inteira.

- Vínculo: UC-020 · RF: RF-047, RF-048 · Prioridade: Must · Tamanho: M · Issue: [#35](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/35)
- Regras: Índices `ix_nome_peca` e `ix_cate_peca`; o código tem chave única. A listagem mostra só peças ativas (`peca_ativo`).

```gherkin
Funcionalidade: Filtro de peças

  @proposta
  Cenário: combinar categoria e nome
    Dado que estou autenticada
    E há peças cadastradas em várias categorias
    Quando filtro pela categoria "Freios" e pelo nome "pastilha"
    Então vejo apenas as peças da categoria Freios cujo nome contém "pastilha"

  @proposta
  Cenário: filtro sem resultado
    Dado que estou autenticada
    Quando filtro por um código que não existe no estoque
    Então vejo a mensagem de que nenhuma peça foi encontrada
```

### US-024 Ser alertado quando o estoque de uma peça estiver baixo

**Como** funcionário de atendimento (ACT-04), **quero** ser avisado quando a quantidade de uma peça atingir o nível mínimo definido, **para** providenciar a reposição antes que ela falte numa OS.

- Vínculo: UC-020 · RF: RF-049 · Prioridade: Must · Tamanho: S · Issue: [#36](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/36)
- Regras: O nível mínimo fica em `peca_estoque_minimo`, por peça. O alerta é calculado pela aplicação.

```gherkin
Funcionalidade: Alerta de estoque baixo

  @proposta
  Cenário: quantidade chega ao mínimo
    Dado que estou autenticada
    E a peça tem estoque mínimo de 5 unidades e 6 unidades em estoque
    Quando uma unidade da peça é usada em uma OS
    Então a peça passa a aparecer com o alerta de estoque baixo

  @proposta
  Cenário: quantidade acima do mínimo
    Dado que estou autenticada
    E a peça tem estoque mínimo de 5 unidades e 20 unidades em estoque
    Quando abro a listagem de peças
    Então a peça aparece sem alerta de estoque baixo
```

## UC-021 Visualizar informações da peça

### US-020 Visualizar os detalhes de uma peça

**Como** funcionário de atendimento (ACT-04), **quero** abrir os detalhes de uma peça cadastrada, com seu histórico de alterações, **para** conferir quantidade, valor e fornecedor antes de usá-la numa OS ou informar o cliente.

- Vínculo: UC-021 · RF: RF-050 · Prioridade: Must · Tamanho: S · Issue: [#32](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/32)
- Regras: Mostra `peca` e as distribuidoras de `peca_distribuidora`. O banco não guarda o histórico de alterações da peça (D-09).

```gherkin
Funcionalidade: Detalhes da peça

  @proposta
  Cenário: abrir os detalhes de uma peça
    Dado que estou autenticada
    E a peça está cadastrada no estoque
    Quando abro os detalhes da peça
    Então vejo nome, código, categoria, quantidade, estoque mínimo, valor unitário e fornecedor
    E vejo o histórico de alterações da peça
```

## UC-022 Atualizar informações da peça

### US-021 Editar as informações de uma peça

**Como** funcionário de atendimento (ACT-04), **quero** corrigir ou atualizar os dados de uma peça já cadastrada, mantendo visível o que mudou, **para** manter o estoque condizente com a realidade (preço reajustado, novo fornecedor etc.) sem perder o histórico da peça.

- Vínculo: UC-022 · RF: RF-051 · Prioridade: Must · Tamanho: S · Issue: [#33](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/33)
- Regras: A edição não pode repetir o código de outra peça (`uk_peca_codigo`). O banco guarda só a data da última alteração (`PECA_ATUALIZADO_EM`) (D-09).

```gherkin
Funcionalidade: Edição de peça

  @proposta
  Cenário: reajuste de preço
    Dado que estou autenticada
    E a peça está cadastrada com valor unitário de R$ 80,00
    Quando altero o valor unitário para R$ 92,00 e confirmo
    Então a peça passa a ter o valor de R$ 92,00
    E o histórico da peça registra o valor anterior, o novo valor, o meu nome e a data/hora

  @proposta
  Cenário: código de outra peça
    Dado que estou autenticada
    Quando altero o código da peça para um código que já pertence a outra peça
    Então a alteração é recusada
    E vejo o aviso de código já cadastrado
```

### US-022 Excluir uma peça do estoque

**Como** funcionário de atendimento (ACT-04), **quero** remover do estoque uma peça que a oficina parou de usar, **para** não poluir a listagem com itens que não fazem mais sentido, sem perder o rastro de peças já usadas em OS antigas.

- Vínculo: UC-022 · RF: RF-052 · Prioridade: Must · Tamanho: S · Issue: [#34](https://gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2/-/issues/34)
- Regras: Exclusão lógica (`peca_ativo = FALSE`); as chaves estrangeiras `RESTRICT` impedem apagar peça já usada em orçamento ou OS.

```gherkin
Funcionalidade: Exclusão de peça

  @proposta
  Cenário: excluir peça já usada em OS antiga
    Dado que estou autenticada
    E a peça foi usada em uma OS concluída
    Quando excluo a peça do estoque
    Então a peça deixa de aparecer na listagem de peças
    E a OS concluída continua mostrando a peça utilizada
```

O banco atende a história por exclusão lógica (`peca_ativo`).

## UC-023 Visualizar lista de relatórios

Sem história no GitLab: a RF-07 (#43) e a issue do caso de uso não têm história vinculada (D-13). O requisito está em RF-053.

## Critérios INVEST

- **Independentes:** as dependências estão na coluna "Depende de" do índice, sem ciclos. US-008 e US-009 tratam a OS como se ela nascesse no balcão, sem o orçamento, e dependem da correção em D-07.
- **Negociáveis:** cada história descreve o objetivo do ator; os detalhes de mensagens e validações estão nos cenários, que podem ser revistos sem mudar a história.
- **Valiosas:** cada história tem ator e benefício explícitos. A US-005 tem título que não corresponde ao valor descrito (D-04), e a US-027 teve o benefício completado pela equipe.
- **Estimáveis:** cada história cobre um fluxo de um mesmo UC. US-019 a US-024 e a #42 não têm critério de aceite verificável no GitLab, o que torna a estimativa imprecisa (D-03).
- **Pequenas:** de 1 a 4 cenários por história, todos do mesmo fluxo. A US-001 mistura login, permissão por perfil e redirecionamento e pode ser dividida.
- **Testáveis:** os cenários trazem valores concretos e as mensagens das telas. Os critérios das issues US-026, US-027, US-028 e #42 não descrevem resultado observável; os cenários `@proposta` completam esses casos.

## Divergências

Os itens abaixo são diferenças entre as issues do GitLab, o catálogo de UC, o banco e as decisões do grupo. Como o Bancada ainda não tem código de aplicação, a coluna "Código" descreve o que o banco ([schema.sql](../06-banco-de-dados/schema.sql)) e o protótipo fazem hoje. Quando a regra foi decidida pelo banco, a história segue o banco. Os itens marcados como lacuna exigem decisão do time.

| ID | Assunto | Código | Catálogo ou documentação | Histórias |
|---|---|---|---|---|
| D-01 | Numeração das histórias | A documentação usa US-026, US-027, US-028 e US-030 e cita a agenda de boxes pela issue (#42) | GitLab: US-26, US-27, US-28, "US - 030" e "US -20", que repete o número da US-020. Não existe US-025; sugestão: renomear a #42 para US-025 | US-026, US-027, US-028, US-030, #42 |
| D-02 | Títulos repetidos | Esta documentação usa "Consultar o histórico de status do orçamento" para a US-018 | GitLab: US-018 (RF-02) e US-027 (RF-06) com o mesmo título, "Consultar o histórico de status da OS" | US-018, US-027 |
| D-03 | Histórias sem critério de aceite | Cenários `@proposta` derivados da RF-05 e das restrições de `peca` | GitLab: US-019 a US-024 sem critério de aceite | US-019 a US-024 |
| D-04 | Título incoerente | A história é tratada como busca de clientes (RF-010) | GitLab: "Relatórios e Controle de Acesso"; o relatório está na RF-07 e o controle de acesso na US-001 | US-005 |
| D-05 | Caminho principal ausente | Cenário `@proposta` de aprovação, com o meio da resposta (`ck_orca_decisao`) | GitLab: só a recusa e a aprovação inválida | US-017 |
| D-06 | Status do orçamento tratados como status da OS | `ck_orca_status`: `aberto`, `orçado`, `aprovado`, `recusado`, do orçamento | GitLab: "OS Aberta, Orçada, Aprovada, Recusada"; a US-026 deixa de fora o status recusado | US-016, US-017, US-018, US-026 |
| D-07 | OS criada no balcão | `tg_os_bi_orcamento_aprovado`: OS só de orçamento aprovado, com status inicial `aberta`; unicidade por orçamento (`uk_os_orcamento`) | GitLab: US-008 cria a OS direto, "em andamento"; US-009 recusa uma segunda OS para o mesmo carro | US-008, US-009 |
| D-08 | Status do veículo (`@lacuna`) | Não há status do veículo nem registro de quem entregou ou retirou | GitLab: US-002 muda o "status do veículo para retirado"; ata de 26/08/2026: retirada só por quem entregou | US-002 |
| D-09 | Histórico de alterações da peça (`@lacuna`) | Só a data da última alteração (`PECA_ATUALIZADO_EM`) | GitLab: US-020 e US-021 pedem o histórico de alterações | US-020, US-021 |
| D-10 | Atores das histórias | Perfis com login: secretária (ACT-01), gerente (ACT-03) e estoquista (ACT-04); o mecânico (ACT-02) não tem login | GitLab: "vendedora" (US-013, US-014), "funcionário de estoque" (US-019), "funcionário de atendimento" (US-020 a US-024) e "gestor da oficina" (US-018, US-027) | US-013, US-014, US-018 a US-024, US-027 |
| D-11 | Correções de texto | O primeiro cenário da US-009 foi corrigido para "as informações da OS são atualizadas"; o cenário de login válido da US-001, repetido na issue, aparece uma vez | Texto original das issues #14 e #5 | US-001, US-009 |
| D-12 | Histórias sem caso de uso | Cada história foi ligada ao UC mais próximo, como mostra o índice | GitLab: 16 histórias sem UC (US-001, US-005, US-008, US-009, US-012, US-015, US-017, US-018, US-022, US-023, US-024, US-026, US-027, US-029, US-030 e #42); a autenticação só aparece como `<<include>>` | As 16 citadas |
| D-13 | Casos de uso sem história | UC-015, UC-016, UC-018, UC-019 e UC-023 têm requisitos (RF-040 a RF-042, RF-045, RF-046 e RF-053), mas nenhuma história | GitLab: as issues desses UC apontam para `US-000` | Nenhuma |
| D-14 | Vínculos UC para US no GitLab | Esta documentação liga a US-017 aos UC-009 e UC-010 e a US-008 ao UC-014 | GitLab: UC-009, UC-010 e UC-014 apontam para a US-028, que trata do status da OS | US-008, US-017, US-028 |
| D-15 | Histórico não editável (`@lacuna`) | O banco não impede alterar ou apagar linhas de `orcamento_historico` e `ordem_servico_historico` | GitLab: a US-018 exige que o histórico não seja editável | US-018, US-027 |

## Veja também

- [Requisitos funcionais](requisitos-funcionais.md)
- [Requisitos não funcionais](requisitos-nao-funcionais.md)
- [Backlog](backlog.md)
- [Casos de uso](../05-modelagem/casos-de-uso/README.md)
- [Template de história de usuário](../templates/historia-de-usuario.md)
- [Glossário](../01-visao/glossario.md)
