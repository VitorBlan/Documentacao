# Visão do produto

Fábrica de Software I · Milestone 1 · visão, problema, objetivos e partes interessadas

Esta pasta parte da RFP 2 da disciplina (Gestão de Oficinas Mecânicas, cliente Antônio Júnior) e chega à visão do Bancada. Ela define o problema, os objetivos, o escopo e quem participa. Não traz requisitos: esses estão registrados como issues no GitLab do projeto e são detalhados em [03-requisitos](../03-requisitos/README.md).

## Problema

Uma oficina controla clientes, veículos, orçamentos e ordens de serviço em papel e em planilhas soltas. Não há registro confiável de quem aprovou um orçamento, nem de quando e por qual meio a aprovação chegou. Consultar o histórico de um veículo que já passou pela oficina é difícil. Também falta controle sobre a ocupação dos boxes, a ociosidade dos mecânicos e o estoque de peças.

## Visão do produto

O Bancada é um sistema web de gestão de oficina mecânica de carros. Cada funcionário que usa o sistema entra com login e senha próprios, e o perfil dele define as áreas que acessa. A secretária recebe o cliente no balcão, verifica se ele veio trazer ou buscar um veículo e mantém o cadastro de clientes e veículos. O mecânico analisa o veículo e monta o orçamento; somente depois da aprovação do dono do veículo o orçamento vira uma ordem de serviço (OS), designada a um box e a um mecânico. Cada mudança de status do orçamento e da OS fica registrada com data, hora e autor, o que forma o histórico do veículo. O estoquista cuida das peças e das distribuidoras, e o estoque avisa quando uma peça atinge o nível mínimo definido pela oficina. O gerente consulta os relatórios das ordens de serviço.

## Objetivos

Os objetivos são qualitativos. As metas numéricas (tempo de resposta, volume de atendimentos, horário de disponibilidade) ainda estão na lista de perguntas da [RFP](rfp.md), seção 12.

| Código | Objetivo                                                                                        | Casos de uso                                                                                 |
| ------ | ----------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| OBJ-01 | Controlar o acesso ao sistema, com login e senha próprios para cada funcionário (RF-01, RNF-02) | Sem UC no catálogo; "Autenticar-se" é incluído por todos (ver [Divergências](#divergências)) |
| OBJ-02 | Atender no balcão e manter o cadastro de clientes e veículos (RF-01)                            | UC-001 a UC-005, UC-008, UC-011, UC-012                                                      |
| OBJ-03 | Orçar o serviço e registrar a decisão do cliente antes da execução (RF-02)                      | UC-006, UC-007, UC-009, UC-010                                                               |
| OBJ-04 | Acompanhar a OS e o histórico de status (RF-06)                                                 | UC-013, UC-014                                                                               |
| OBJ-05 | Distribuir o trabalho entre boxes e mecânicos (RF-03)                                           | Sem UC no catálogo                                                                           |
| OBJ-06 | Controlar o estoque de peças e seus fornecedores (RF-05)                                        | UC-015 a UC-022                                                                              |
| OBJ-07 | Manter o histórico do veículo, consultado pela placa (RF-04)                                    | Sem UC no catálogo                                                                           |
| OBJ-08 | Emitir o relatório da ordem de serviço (RF-07)                                                  | UC-023                                                                                       |

## Escopo

**Dentro do escopo:** os requisitos RF-01 a RF-07 e RNF-01 a RNF-05 registrados no GitLab, o catálogo de casos de uso (UC-001 a UC-023), os três perfis de acesso (secretária, estoquista e gerente) e os objetivos acima.

**Fora do escopo:** nenhuma exclusão foi formalizada com o cliente até esta versão. O banco ([06-banco-de-dados](../06-banco-de-dados/README.md)) traz as tabelas `pagamento` e `pagamento_parcelas`, que não correspondem a nenhum requisito; a decisão sobre elas está na [RFP](rfp.md), seção 12.

## Partes interessadas

| Quem                      | Código | Papel no sistema                                                                                                                                       | Interesse principal                                                          |
| ------------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------- |
| Secretária                | ACT-01 | Perfil com login e senha próprios; áreas Painel, Clientes, Carros, Orçamentos, OS e Agenda dos Box                                                     | Atender no balcão e registrar orçamentos e OS sem papel                      |
| Mecânico                  | ACT-02 | Sem login; é designado à OS (`ordem_servico.meca_id`). Aparece nas histórias US-016 e #42                                                              | Saber qual OS e qual box estão designados a ele                              |
| Gerente                   | ACT-03 | Perfil com login e senha próprios; área Relatórios (UC-023). Nas histórias, aparece como gestor da oficina (US-018 e US-027)                           | Acompanhar o status das OS, o uso dos boxes e os relatórios                  |
| Estoquista                | ACT-04 | Perfil com login e senha próprios; áreas Painel, Peças e Estoque e Distribuidora (UC-015 a UC-022). Nas histórias, aparece como funcionário de estoque | Manter o estoque de peças e o cadastro das distribuidoras                    |
| Antônio Júnior            |        |                                                                                                                                                        | Cliente do projeto; define as regras de negócio e valida as entregas         |
| Clientes da oficina       |        |                                                                                                                                                        | Donos dos veículos; aprovam ou recusam o orçamento                           |
| Equipe de desenvolvimento |        |                                                                                                                                                        | Hugo Brandão, Vitor Blan, Cauã Rodrigo e João Andrade; produzem os artefatos |
| Professor avaliador       |        |                                                                                                                                                        | Valida os artefatos a cada milestone                                         |

## Casos de uso do catálogo

| Código | Caso de uso                               | Ator principal |
| ------ | ----------------------------------------- | -------------- |
| UC-001 | Cadastro de cliente                       | ACT-01         |
| UC-002 | Atualizar informações do cliente          | ACT-01         |
| UC-003 | Visualizar lista de clientes cadastrados  | ACT-01         |
| UC-004 | Cadastro de um veículo                    | ACT-01         |
| UC-005 | Atualizar informações do veículo          | ACT-01         |
| UC-006 | Cadastrar orçamento                       | ACT-01         |
| UC-007 | Visualizar lista de orçamentos feitos     | ACT-01         |
| UC-008 | Visualizar lista de veículos cadastrados  | ACT-01         |
| UC-009 | Mudar o status do orçamento para recusado | ACT-01         |
| UC-010 | Mudar o status do orçamento para aprovado | ACT-01         |
| UC-011 | Visualizar perfil do cliente              | ACT-01         |
| UC-012 | Visualizar informações do veículo         | ACT-01         |
| UC-013 | Mudar status de uma OS para concluída     | ACT-01         |
| UC-014 | Criar OS                                  | ACT-01         |
| UC-015 | Cadastrar distribuidora                   | ACT-04         |
| UC-016 | Atualizar informações da distribuidora    | ACT-04         |
| UC-017 | Cadastrar peça                            | ACT-04         |
| UC-018 | Visualizar lista de distribuidoras        | ACT-04         |
| UC-019 | Visualizar informações da distribuidora   | ACT-04         |
| UC-020 | Visualizar lista de peças                 | ACT-04         |
| UC-021 | Visualizar informações da peça            | ACT-04         |
| UC-022 | Atualizar informações da peça             | ACT-04         |
| UC-023 | Visualizar lista de relatórios            | ACT-03         |

Os atores de cada caso de uso seguem o [diagrama de casos de uso](../05-modelagem/casos-de-uso/README.md), onde também está a história de origem de cada um. Quando o catálogo e os demais documentos divergem, a seção [Divergências](#divergências) registra.

## Documentos desta pasta

- [PM Canvas](pm-canvas.md), com o desenho em grade em [pm-canvas.svg](pm-canvas.svg).
- [RFP do cliente](rfp.md), ponto de partida, sem requisitos prontos.
- [Glossário](glossario.md), termos do domínio em ordem alfabética.

## Divergências

Diferenças entre os requisitos registrados no GitLab, os demais documentos e o banco ([06-banco-de-dados](../06-banco-de-dados/README.md)). A frente responsável deve decidir o ajuste.

1. **Ciclo de status da OS.** A issue RF-06 descreve o ciclo `Aprovada → em execução → concluída`. O banco (`ck_os_status`) usa `aberta`, `em execução` e `concluída`, e a regra decidida pelo grupo é que `aprovado` pertence ao orçamento, não à OS. O texto da RF-06 precisa ser atualizado.
2. **Meio da resposta do cliente.** A RF-02 exige registrar o meio pelo qual a aprovação chegou (presencial, telefone ou mensagem). O banco ajustado tem a coluna `orca_meio_resposta`, com as restrições `ck_orca_meio` e `ck_orca_decisao`. Continua em aberto o significado de `orca_formato` (divergência 1 do [banco](../06-banco-de-dados/README.md#divergências)), e a tabela da RF-02 em [requisitos funcionais](../03-requisitos/requisitos-funcionais.md) ainda aponta `orca_formato` como evidência.
3. **Distribuidora e pagamento sem requisito.** O banco tem `distribuidora`, `peca_distribuidora`, `pagamento` e `pagamento_parcelas`. A RF-05 cita apenas "fornecedor" da peça, e os casos de uso de distribuidora (UC-015, UC-016, UC-018 e UC-019) apontam para `US-000`. Pagamento não aparece em nenhum requisito.
4. **Autenticação sem caso de uso.** A RF-01 e a US-001 tratam da autenticação, mas o catálogo não tem UC de login: "Autenticar-se" aparece só como `<<include>>` nos diagramas. A RNF-02 fala em "matrícula e senha", e o banco guarda o acesso em `func_login` (único) e `func_senha`.
5. **Perfis de acesso.** A premissa do Milestone 1 era que só a secretária tinha login. O site map, os casos de uso e os modelos IFML passaram a três perfis, e esta pasta adota a decisão do grupo: secretária (ACT-01), gerente (ACT-03) e estoquista (ACT-04), cada funcionário com login e senha próprios; o mecânico (ACT-02) não tem login. Os atores de [03-requisitos](../03-requisitos/README.md#atores) e dos [casos de uso](../05-modelagem/casos-de-uso/README.md#atores) ainda descrevem a premissa antiga e o ACT-03 como "Gestor da oficina", e a lacuna L-14 de [lacunas.md](../07-rastreabilidade/lacunas.md) pode ser encerrada com esta decisão. O banco não tem coluna de perfil: o perfil sai da função do funcionário (`funcao.funo_funcao`).
6. **Numeração das histórias.** As issues do GitLab escrevem US-26, US-27, US-28 e "US - 030"; a documentação usa US-026, US-027, US-028 e US-030. A história da agenda de boxes (#42, RF-03) está na issue como "US -20", número que repete a US-020 (detalhes da peça). A sugestão de [histórias de usuário](../03-requisitos/historias-de-usuario.md#divergências) é renomeá-la para US-025.

## Veja também

- [PM Canvas](pm-canvas.md)
- [RFP do cliente](rfp.md)
- [Glossário](glossario.md)
- [Processo](../02-processo/README.md)
- [Requisitos](../03-requisitos/README.md)
- [Modelagem](../05-modelagem/README.md)
