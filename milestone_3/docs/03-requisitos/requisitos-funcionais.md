# Requisitos funcionais

Milestone 1 · Fábrica de Software I · Unidade de requisitos

Derivados das issues do GitLab do projeto (RF-01 a RF-07 e as histórias de usuário), do catálogo de casos de uso, do banco ([schema.sql](../06-banco-de-dados/schema.sql)) e do protótipo. Cada RF tem ator, prioridade MoSCoW, caso de uso de origem, endpoint(s) e milestone. Como o Bancada ainda não tem código, a coluna Endpoint(s) indica a tela do protótipo onde a operação acontece (identificadores `T-<perfil>-NN` do [índice das telas](../04-prototipo/wireframes/indice-das-telas.md)). Quando a regra existe no banco, a descrição cita a restrição. No fim de cada descrição, entre parênteses, está a origem no GitLab. A milestone é M1 em todos, porque os requisitos e as histórias estão no Milestone 1 do GitLab.

## Autenticar-se (incluído por todos os UC)

| ID | Nome | Descrição verificável | Ator | Prioridade | UC | Endpoint(s) | Milestone |
|---|---|---|---|---|---|---|---|
| RF-001 | Entrar com login e senha | Funcionário com login e senha cadastrados entra no sistema e é levado à área do seu perfil. O login é único (`uk_funcionario_login`), e login e senha existem juntos (`ck_func_acesso`) (RF-01, US-001) | ACT-01, ACT-03, ACT-04 | Must | Autenticar-se | T-PUB-01 | M1 |
| RF-002 | Recusar credencial ausente ou incorreta | Login ou senha em branco ou incorreto não abre sessão: o login falha e nenhuma área do sistema é exibida (RF-01, US-001) | ACT-01, ACT-03, ACT-04 | Must | Autenticar-se | T-PUB-01 | M1 |
| RF-003 | Recusar quem não tem acesso | Funcionário sem login cadastrado, como o mecânico (ACT-02), ou pessoa que não é funcionária não entra no sistema (RF-01, US-001) | Visitante (sem login) | Must | Autenticar-se | T-PUB-01 | M1 |
| RF-004 | Restringir as áreas pelo perfil | Cada perfil acessa só as áreas do site map: secretária (Painel, Clientes, Carros, Orçamentos, OS e Agenda dos Box), estoquista (Painel, Peças e Estoque e Distribuidora) e gerente (Relatórios). O perfil vem da função do funcionário (`funcao.funo_funcao`) (RNF-02) | ACT-01, ACT-03, ACT-04 | Must | Autenticar-se | T-SEC-01; T-EST-01; T-GER-01 | M1 |

## UC-001 Cadastro de cliente

| ID | Nome | Descrição verificável | Ator | Prioridade | UC | Endpoint(s) | Milestone |
|---|---|---|---|---|---|---|---|
| RF-005 | Cadastrar cliente | Com nome, CPF, data de nascimento, telefone, e-mail, contato preferencial e endereço (logradouro, número e bairro; CEP e complemento opcionais), cria o cliente (RF-01, US-003) | ACT-01 | Must | UC-001 | T-SEC-03; T-SEC-05 | M1 |
| RF-006 | Impedir CPF ou e-mail duplicado | CPF ou e-mail já cadastrado recusa o cadastro, mostra o conflito e não cria cliente (`uk_pessoa_cpf`, `uk_pessoa_email`) (RF-01, US-003) | ACT-01 | Must | UC-001 | T-SEC-04 | M1 |

## UC-002 Atualizar informações do cliente

| ID | Nome | Descrição verificável | Ator | Prioridade | UC | Endpoint(s) | Milestone |
|---|---|---|---|---|---|---|---|
| RF-007 | Atualizar dados do cliente | Altera os dados cadastrais do cliente e confirma a atualização (RF-01, US-004) | ACT-01 | Should | UC-002 | T-SEC-08; T-SEC-09; T-SEC-10 | M1 |
| RF-008 | Impedir CPF duplicado na atualização | Novo CPF já cadastrado para outro cliente recusa a atualização e emite aviso de conflito de CPF (`uk_pessoa_cpf`) (RF-01, US-004) | ACT-01 | Should | UC-002 | T-SEC-09 | M1 |

## UC-003 Visualizar lista de clientes cadastrados

| ID | Nome | Descrição verificável | Ator | Prioridade | UC | Endpoint(s) | Milestone |
|---|---|---|---|---|---|---|---|
| RF-009 | Listar clientes | Lista os clientes cadastrados, com acesso ao perfil e à edição de cada um (RF-01, US-010) | ACT-01 | Should | UC-003 | T-SEC-02; T-SEC-06 | M1 |
| RF-010 | Buscar cliente pelo nome | A busca pelo nome mostra os clientes cadastrados que correspondem ao termo (RF-01, US-005) | ACT-01 | Should | UC-003 | T-SEC-02 | M1 |

## UC-004 Cadastro de um veículo

| ID | Nome | Descrição verificável | Ator | Prioridade | UC | Endpoint(s) | Milestone |
|---|---|---|---|---|---|---|---|
| RF-011 | Cadastrar veículo | Com placa, cor, ano (opcional), modelo (ligado a uma marca) e cliente já cadastrado, cria o veículo (RF-01, US-006) | ACT-01 | Must | UC-004 | T-SEC-12; T-SEC-13 | M1 |
| RF-012 | Impedir placa duplicada | Placa já cadastrada recusa o cadastro e emite alerta de placa já cadastrada (`uk_veiculo_placa`) (RF-01, US-006) | ACT-01 | Must | UC-004 | T-SEC-12 | M1 |

## UC-005 Atualizar informações do veículo

| ID | Nome | Descrição verificável | Ator | Prioridade | UC | Endpoint(s) | Milestone |
|---|---|---|---|---|---|---|---|
| RF-013 | Atualizar dados do veículo | Altera os dados do veículo e confirma a atualização (RF-01, US-007) | ACT-01 | Should | UC-005 | T-SEC-16 | M1 |
| RF-014 | Impedir placa duplicada na atualização | Placa que já pertence a outro veículo recusa a atualização e emite alerta de placa já cadastrada (`uk_veiculo_placa`) (RF-01, US-007) | ACT-01 | Should | UC-005 | T-SEC-16 | M1 |

## UC-006 Cadastrar orçamento

| ID | Nome | Descrição verificável | Ator | Prioridade | UC | Endpoint(s) | Milestone |
|---|---|---|---|---|---|---|---|
| RF-015 | Abrir orçamento para um veículo | Cria o orçamento com veículo, quilometragem, formato e funcionário que o elaborou. Todo orçamento nasce `aberto` (`tg_orca_bi_status_inicial`) (RF-02, US-016) | ACT-01 | Must | UC-006 | T-SEC-24; T-SEC-25; T-SEC-26 | M1 |
| RF-016 | Lançar peças e serviços item a item | Peças entram com quantidade maior que zero e preço unitário; serviços (mão de obra) entram com valor. A mesma peça ou o mesmo serviço não se repete no orçamento (chave composta). O orçamento mostra o total e a divisão entre peças e mão de obra e passa a `orçado` (RF-02, US-016) | ACT-02, ACT-01 | Must | UC-006 | T-SEC-28; T-SEC-29; T-SEC-30 | M1 |

## UC-007 Visualizar lista de orçamentos feitos

| ID | Nome | Descrição verificável | Ator | Prioridade | UC | Endpoint(s) | Milestone |
|---|---|---|---|---|---|---|---|
| RF-017 | Listar orçamentos | Lista os orçamentos com status, veículo, cliente e valor, com acesso ao detalhe de cada um (RF-02, US-018) | ACT-01 | Should | UC-007 | T-SEC-22; T-SEC-23; T-SEC-27; T-SEC-34 | M1 |
| RF-018 | Filtrar orçamentos por status | Filtra por `aberto`, `orçado`, `aprovado` ou `recusado`. Status sem orçamentos mostra mensagem de lista vazia (RF-02, US-026) | ACT-01 | Should | UC-007 | T-SEC-35 a T-SEC-43 | M1 |
| RF-019 | Consultar o histórico de status do orçamento | Mostra cada transição em ordem, com novo status, funcionário e data/hora (`orcamento_historico`); a aprovação mostra também o meio da resposta. O histórico não é editável (RF-02, US-018) | ACT-03, ACT-01 | Should | UC-007 | T-SEC-31 | M1 |

## UC-008 Visualizar lista de veículos cadastrados

| ID | Nome | Descrição verificável | Ator | Prioridade | UC | Endpoint(s) | Milestone |
|---|---|---|---|---|---|---|---|
| RF-020 | Listar veículos | Lista os veículos cadastrados, com acesso às informações e à edição de cada um (RF-01, US-011) | ACT-01 | Should | UC-008 | T-SEC-11; T-SEC-14 | M1 |

## UC-009 Mudar o status do orçamento para recusado

| ID | Nome | Descrição verificável | Ator | Prioridade | UC | Endpoint(s) | Milestone |
|---|---|---|---|---|---|---|---|
| RF-021 | Registrar a recusa do cliente | Só orçamento `orçado` pode ser recusado (`tg_orca_bu_transicao`). A recusa exige o meio da resposta (`ck_orca_decisao`) e grava no histórico o status, o funcionário e a data/hora (RF-02, US-017) | ACT-01 | Must | UC-009 | T-SEC-31 | M1 |

## UC-010 Mudar o status do orçamento para aprovado

| ID | Nome | Descrição verificável | Ator | Prioridade | UC | Endpoint(s) | Milestone |
|---|---|---|---|---|---|---|---|
| RF-022 | Registrar a aprovação do cliente | Orçamento `orçado` passa a `aprovado` com o meio da resposta: presencial, telefone ou mensagem (`ck_orca_meio`, `ck_orca_decisao`). O histórico grava o status, o funcionário e a data/hora (RF-02, US-017) | ACT-01 | Must | UC-010 | T-SEC-31; T-SEC-32 | M1 |
| RF-023 | Impedir aprovação sem orçamento | Orçamento ainda `aberto`, sem valor orçado, não pode ser aprovado: a transição é recusada (`tg_orca_bu_transicao`) (RF-02, US-017) | ACT-01 | Must | UC-010 | T-SEC-28 | M1 |

## UC-011 Visualizar perfil do cliente

| ID | Nome | Descrição verificável | Ator | Prioridade | UC | Endpoint(s) | Milestone |
|---|---|---|---|---|---|---|---|
| RF-024 | Ver perfil do cliente | Mostra os dados do cliente e os veículos vinculados a ele, com acesso à atualização do perfil (RF-01, US-013) | ACT-01 | Should | UC-011 | T-SEC-07 | M1 |

## UC-012 Visualizar informações do veículo

| ID | Nome | Descrição verificável | Ator | Prioridade | UC | Endpoint(s) | Milestone |
|---|---|---|---|---|---|---|---|
| RF-025 | Ver informações do veículo | Mostra os dados do veículo, com acesso à atualização (RF-01, US-014) | ACT-01 | Should | UC-012 | T-SEC-15 | M1 |
| RF-026 | Consultar o histórico do veículo pela placa | Com a placa, mostra modelo, proprietário, cliente desde, última quilometragem, total de atendimentos, data do último atendimento e as OS vinculadas, das mais recentes para as mais antigas. Cada OS traz datas, quilometragem, serviços, peças, valores, mecânico e box (RF-04, US-029) | ACT-01 | Must | UC-012 | T-SEC-20; T-SEC-21 | M1 |
| RF-027 | Tratar placa não encontrada ou em branco | Placa não cadastrada mostra "Placa não encontrada" e indica conferir o número ou cadastrar o veículo. Placa em branco não consulta e indica o preenchimento obrigatório (RF-04, US-029) | ACT-01 | Must | UC-012 | T-SEC-18 | M1 |
| RF-028 | Indicar veículo sem histórico | Veículo cadastrado sem OS mostra que é a primeira visita, em vez de uma lista vazia (RF-04; critério geral da RFP) | ACT-01 | Must | UC-012 | T-SEC-19 | M1 |
| RF-029 | Orientar a primeira consulta | Ao abrir a tela sem consulta na sessão, mostra o campo de placa vazio com o exemplo "Ex.: ABC1D23" e a mensagem "Nenhuma consulta realizada". Limpar a placa volta a tela ao estado inicial (RF-04, US-030) | ACT-01 | Could | UC-012 | T-SEC-17 | M1 |

## UC-013 Mudar status de uma OS para concluída

| ID | Nome | Descrição verificável | Ator | Prioridade | UC | Endpoint(s) | Milestone |
|---|---|---|---|---|---|---|---|
| RF-030 | Concluir o serviço | OS `em execução` passa a `concluída` com data/hora de fim, que não vem antes do início (`ck_os_conclusao`, `ck_os_periodo`). O box designado fica livre (`os_box_ativo`) (RF-03, RF-06, US-028) | ACT-01 | Must | UC-013 | T-SEC-48; T-SEC-49; T-SEC-54; T-SEC-55 | M1 |
| RF-031 | Consultar o histórico de status da OS | Mostra cada transição da OS em ordem (`aberta`, `em execução`, `concluída`), com funcionário e data/hora (`ordem_servico_historico`) (RF-06, US-027) | ACT-03, ACT-01 | Must | UC-013 | T-SEC-52 | M1 |
| RF-032 | Calcular o tempo de permanência do veículo | O tempo de permanência é a diferença entre o início e a conclusão do serviço (`os_inicio`, `os_fim`) (RF-03) | ACT-01, ACT-03 | Must | UC-013 | T-SEC-52 | M1 |
| RF-033 | Registrar a retirada do veículo | Com a OS concluída, a secretária registra a retirada. Dados do veículo incorretos negam a retirada. Só a pessoa que entregou o veículo pode retirá-lo (RF-01, US-002; ata de 26/08/2026) | ACT-01 | Should | UC-013 | Sem tela | M1 |

## UC-014 Criar OS

| ID | Nome | Descrição verificável | Ator | Prioridade | UC | Endpoint(s) | Milestone |
|---|---|---|---|---|---|---|---|
| RF-034 | Criar OS a partir de orçamento aprovado | A OS só nasce de orçamento `aprovado` (`tg_os_bi_orcamento_aprovado`), com status inicial `aberta` e no máximo uma por orçamento (`uk_os_orcamento`). Grava o funcionário que a registrou (RF-02, RF-06, US-008) | ACT-01 | Must | UC-014 | T-SEC-33 | M1 |
| RF-035 | Designar box e mecânico | A OS recebe um box e um mecânico responsável antes de entrar em execução, e passa a aparecer na agenda do mecânico (RF-03, #42) | ACT-01 | Must | UC-014 | T-SEC-56; T-SEC-57 | M1 |
| RF-036 | Impedir box ocupado | Box com OS `em execução` não recebe outra designação e aparece como indisponível (`uk_os_box_ativo`) (RF-03, #42) | ACT-01 | Must | UC-014 | T-SEC-53; T-SEC-56 | M1 |
| RF-037 | Iniciar a execução | OS `aberta` passa a `em execução` somente com box, mecânico e data/hora de início (`ck_os_execucao`). O histórico grava o status, o funcionário e a data/hora (RF-03, RF-06, US-028) | ACT-01 | Must | UC-014 | T-SEC-33; T-SEC-46 | M1 |
| RF-038 | Listar e filtrar OS por status | Lista as OS e filtra por `aberta`, `em execução` e `concluída`, com acesso ao detalhe de cada uma (RF-01, US-012) | ACT-01 | Should | UC-014 | T-SEC-44 a T-SEC-47; T-SEC-50; T-SEC-51 | M1 |
| RF-039 | Ver e corrigir as informações da OS | Mostra os dados da OS e permite corrigir a descrição, que é obrigatória. Não troca o orçamento de origem (`tg_os_bu_transicao`) (RF-01, US-009, US-015) | ACT-01 | Should | UC-014 | T-SEC-48; T-SEC-52 | M1 |

## UC-015 Cadastrar distribuidora

| ID | Nome | Descrição verificável | Ator | Prioridade | UC | Endpoint(s) | Milestone |
|---|---|---|---|---|---|---|---|
| RF-040 | Cadastrar distribuidora | Com nome, CNPJ, telefone, e-mail e endereço (logradouro, número e bairro; CEP e complemento opcionais), cria a distribuidora (RF-05) | ACT-04 | Must | UC-015 | T-EST-13; T-EST-15 | M1 |
| RF-041 | Impedir CNPJ, telefone ou e-mail duplicado | Dado já cadastrado para outra distribuidora recusa o cadastro e mostra o conflito (`uk_distribuidora_cnpj`, `uk_distribuidora_telefone`, `uk_distribuidora_email`) (RF-05) | ACT-04 | Must | UC-015 | T-EST-14 | M1 |

## UC-016 Atualizar informações da distribuidora

| ID | Nome | Descrição verificável | Ator | Prioridade | UC | Endpoint(s) | Milestone |
|---|---|---|---|---|---|---|---|
| RF-042 | Atualizar dados da distribuidora | Altera os dados da distribuidora, sem repetir CNPJ, telefone ou e-mail de outra (RF-05) | ACT-04 | Must | UC-016 | T-EST-17 | M1 |

## UC-017 Cadastrar peça

| ID | Nome | Descrição verificável | Ator | Prioridade | UC | Endpoint(s) | Milestone |
|---|---|---|---|---|---|---|---|
| RF-043 | Cadastrar peça | Com código, nome, categoria, descrição, quantidade, estoque mínimo, valor unitário e fornecedor, cria a peça ativa no estoque (RF-05, US-019) | ACT-04 | Must | UC-017 | T-EST-04; T-EST-05 | M1 |
| RF-044 | Impedir código duplicado e quantidade negativa | Código já cadastrado ou quantidade menor que zero recusa o cadastro (`uk_peca_codigo`, `ck_peca_estoque`, `ck_peca_valores`) (RF-05, US-019) | ACT-04 | Must | UC-017 | T-EST-04 | M1 |

## UC-018 Visualizar lista de distribuidoras

| ID | Nome | Descrição verificável | Ator | Prioridade | UC | Endpoint(s) | Milestone |
|---|---|---|---|---|---|---|---|
| RF-045 | Listar distribuidoras | Lista as distribuidoras cadastradas, com acesso às informações e à edição de cada uma (RF-05) | ACT-04 | Must | UC-018 | T-EST-12 | M1 |

## UC-019 Visualizar informações da distribuidora

| ID | Nome | Descrição verificável | Ator | Prioridade | UC | Endpoint(s) | Milestone |
|---|---|---|---|---|---|---|---|
| RF-046 | Ver informações da distribuidora | Mostra os dados da distribuidora e as peças que ela fornece (`peca_distribuidora`) (RF-05) | ACT-04 | Must | UC-019 | T-EST-16 | M1 |

## UC-020 Visualizar lista de peças

| ID | Nome | Descrição verificável | Ator | Prioridade | UC | Endpoint(s) | Milestone |
|---|---|---|---|---|---|---|---|
| RF-047 | Listar peças | Lista as peças ativas (`peca_ativo`), com quantidade, estoque mínimo e valor (RF-05, US-023) | ACT-04 | Must | UC-020 | T-EST-01 | M1 |
| RF-048 | Filtrar e buscar peças | Filtra por nome, código ou categoria, combinando mais de um critério. Filtro sem resultado mostra a mensagem de que nenhuma peça foi encontrada (RF-05, US-023) | ACT-04 | Must | UC-020 | T-EST-02; T-EST-03 | M1 |
| RF-049 | Alertar estoque baixo | Peça com quantidade igual ou menor que o estoque mínimo aparece com o alerta de estoque baixo (`peca_estoque_minimo`) (RF-05, US-024) | ACT-04 | Must | UC-020 | T-EST-11 | M1 |

## UC-021 Visualizar informações da peça

| ID | Nome | Descrição verificável | Ator | Prioridade | UC | Endpoint(s) | Milestone |
|---|---|---|---|---|---|---|---|
| RF-050 | Ver detalhes da peça | Mostra código, nome, categoria, descrição, quantidade, estoque mínimo, valor unitário, fornecedor e o histórico de alterações da peça (RF-05, US-020) | ACT-04 | Must | UC-021 | T-EST-06 | M1 |

## UC-022 Atualizar informações da peça

| ID | Nome | Descrição verificável | Ator | Prioridade | UC | Endpoint(s) | Milestone |
|---|---|---|---|---|---|---|---|
| RF-051 | Editar peça | Altera os dados da peça, sem repetir o código de outra (`uk_peca_codigo`), e mantém visível o que mudou (RF-05, US-021) | ACT-04 | Must | UC-022 | T-EST-07; T-EST-08 | M1 |
| RF-052 | Excluir peça sem perder o rastro | A exclusão desativa a peça (`peca_ativo = FALSE`): ela some da listagem, e as OS antigas continuam mostrando a peça usada (RF-05, US-022) | ACT-04 | Must | UC-022 | T-EST-09; T-EST-10 | M1 |

## UC-023 Visualizar lista de relatórios

| ID | Nome | Descrição verificável | Ator | Prioridade | UC | Endpoint(s) | Milestone |
|---|---|---|---|---|---|---|---|
| RF-053 | Listar relatórios das OS | Para cada OS, mostra o nome do cliente, o nome do funcionário, o nome do mecânico, o orçamento ou valor total e as datas de abertura e de fechamento (RF-07) | ACT-03 | Must | UC-023 | T-GER-01 | M1 |

## Mapeamento UC para RF

Tabela consumida pelas demais frentes. Cada RF aparece em um único UC de origem.

| UC | Nome | RF (IDs) | Quantidade | Must | Should | Could |
|---|---|---|---|---|---|---|
| Autenticar-se | Autenticar-se (incluído por todos os UC) | RF-001 a RF-004 | 4 | 4 | 0 | 0 |
| UC-001 | Cadastro de cliente | RF-005 a RF-006 | 2 | 2 | 0 | 0 |
| UC-002 | Atualizar informações do cliente | RF-007 a RF-008 | 2 | 0 | 2 | 0 |
| UC-003 | Visualizar lista de clientes cadastrados | RF-009 a RF-010 | 2 | 0 | 2 | 0 |
| UC-004 | Cadastro de um veículo | RF-011 a RF-012 | 2 | 2 | 0 | 0 |
| UC-005 | Atualizar informações do veículo | RF-013 a RF-014 | 2 | 0 | 2 | 0 |
| UC-006 | Cadastrar orçamento | RF-015 a RF-016 | 2 | 2 | 0 | 0 |
| UC-007 | Visualizar lista de orçamentos feitos | RF-017 a RF-019 | 3 | 0 | 3 | 0 |
| UC-008 | Visualizar lista de veículos cadastrados | RF-020 | 1 | 0 | 1 | 0 |
| UC-009 | Mudar o status do orçamento para recusado | RF-021 | 1 | 1 | 0 | 0 |
| UC-010 | Mudar o status do orçamento para aprovado | RF-022 a RF-023 | 2 | 2 | 0 | 0 |
| UC-011 | Visualizar perfil do cliente | RF-024 | 1 | 0 | 1 | 0 |
| UC-012 | Visualizar informações do veículo | RF-025 a RF-029 | 5 | 3 | 1 | 1 |
| UC-013 | Mudar status de uma OS para concluída | RF-030 a RF-033 | 4 | 3 | 1 | 0 |
| UC-014 | Criar OS | RF-034 a RF-039 | 6 | 4 | 2 | 0 |
| UC-015 | Cadastrar distribuidora | RF-040 a RF-041 | 2 | 2 | 0 | 0 |
| UC-016 | Atualizar informações da distribuidora | RF-042 | 1 | 1 | 0 | 0 |
| UC-017 | Cadastrar peça | RF-043 a RF-044 | 2 | 2 | 0 | 0 |
| UC-018 | Visualizar lista de distribuidoras | RF-045 | 1 | 1 | 0 | 0 |
| UC-019 | Visualizar informações da distribuidora | RF-046 | 1 | 1 | 0 | 0 |
| UC-020 | Visualizar lista de peças | RF-047 a RF-049 | 3 | 3 | 0 | 0 |
| UC-021 | Visualizar informações da peça | RF-050 | 1 | 1 | 0 | 0 |
| UC-022 | Atualizar informações da peça | RF-051 a RF-052 | 2 | 2 | 0 | 0 |
| UC-023 | Visualizar lista de relatórios | RF-053 | 1 | 1 | 0 | 0 |

Total: 53 RF. Must 37, Should 15, Could 1.

## Divergências

Itens em que as issues do GitLab, a ata da reunião com o cliente, o catálogo de casos de uso e o banco divergem. Os RF seguem o banco e as decisões do grupo; as issues devem ser corrigidas ou a divergência decidida pela equipe.

1. **Ciclo de status da OS.** A RF-06 (#38) descreve `Aprovada → em execução → concluída`. O banco usa `aberta`, `em execução` e `concluída`, e a regra decidida pelo grupo é que `aprovado` pertence ao orçamento. RF-030, RF-034 e RF-037 seguem o banco. O texto da RF-06 precisa ser atualizado.
2. **Status do orçamento escritos como status da OS.** A RF-02 (#13) e as histórias US-016, US-017, US-018 e US-026 falam em "OS Aberta, Orçada, Aprovada, Recusada". No banco, esses status são do orçamento (`aberto`, `orçado`, `aprovado`, `recusado`). RF-015 a RF-023 seguem o banco.
3. **Meio da resposta e formato do orçamento.** A RF-02 exige registrar o meio da resposta (presencial, telefone ou mensagem). O banco ajustado tem a coluna `orca_meio_resposta`, usada por RF-021 e RF-022. O significado de `orca_formato`, usada em RF-015, continua sem confirmação (divergência 1 do [banco](../06-banco-de-dados/README.md#divergências)).
4. **Itens sem UC próprio no catálogo.** Autenticação (RF-001 a RF-004), histórico do veículo pela placa (RF-026 a RF-029), distribuição entre boxes e mecânicos (RF-032, RF-035 a RF-037), retirada do veículo (RF-033), busca de clientes (RF-010) e alerta de estoque baixo (RF-049) não têm caso de uso próprio. Foram mapeados ao UC mais próximo. Sugestão para a equipe: criar UC próprio para o histórico do veículo e para a agenda dos boxes.
5. **Achados da reunião sem requisito.** A ata de 26/08/2026 (issue #2) traz regras que não viraram issue: peças trazidas pelo cliente, com cobrança só da mão de obra; pagamento antes da entrega; e tabela de preços alterada só pela gerência e pelo financeiro. A regra de retirada apenas pela pessoa que entregou o veículo foi incluída em RF-033. O banco tem `pagamento` e `pagamento_parcelas`, sem RF correspondente.
6. **Entrada e retirada sem registro no banco.** A RF-01 pede verificar se o cliente veio trazer ou buscar o veículo, e a US-002 muda o "status do veículo para retirado". O banco não tem status do veículo nem registro de quem entregou ou retirou; RF-033 não tem como ser cumprido sem uma tabela ou coluna nova.
7. **Distribuidora sem história.** Os casos de uso UC-015, UC-016, UC-018 e UC-019 apontam para `US-000`, e a RF-05 cita apenas "fornecedor". RF-040 a RF-042, RF-045 e RF-046 herdam a prioridade da RF-05 (`prio::P1`).
8. **Vínculos UC para US no GitLab.** UC-009 e UC-010 (recusar e aprovar orçamento) apontam para a US-028, que trata do status da OS; a história correspondente é a US-017. UC-014 (criar OS) também aponta para a US-028. UC-007 e UC-020 apontam para `US-000`, embora a US-026 e a US-023 tratem dessas listas. Este documento usa os vínculos revisados.
9. **RF-04 sem classificação.** A issue #17 não tem labels de prioridade, tamanho e tipo, nem milestone. RF-026 a RF-029 usam a prioridade das histórias US-029 (`prio::P1`) e US-030 (`prio::P3`).
10. **RF-07 classificado como documentação.** A issue #43 tem `type::Documentation`, embora descreva funcionalidade, e não tem história vinculada. RF-053 segue o texto da issue.
11. **OS criada no balcão.** A US-008 cadastra a OS direto no balcão, com situação padrão "em andamento". O banco exige orçamento aprovado (`tg_os_bi_orcamento_aprovado`) e usa `aberta` como status inicial. RF-034 segue o banco.
12. **Histórico de alterações da peça.** A US-020 e a US-021 pedem o histórico de alterações da peça (RF-050, RF-051). O banco não tem tabela de histórico de peças; guarda só a data da última alteração (`PECA_ATUALIZADO_EM`).
13. **Histórico de status não editável.** A US-018 exige que o histórico não seja editável (RF-019). O banco não impede alterar ou apagar uma linha de `orcamento_historico` ou de `ordem_servico_historico`.
14. **Atores das histórias.** As histórias citam "funcionário de estoque", "funcionário de atendimento", "vendedora" e "gestor da oficina". Pela decisão registrada na [visão do produto](../01-visao/README.md#divergências), os perfis com login são secretária (ACT-01), gerente (ACT-03) e estoquista (ACT-04), e os RF usam esses atores.

## Veja também

- [Levantamento e método](README.md)
- [Requisitos não funcionais](requisitos-nao-funcionais.md)
- [Histórias de usuário](historias-de-usuario.md)
- [Backlog](backlog.md)
- [Casos de uso](../05-modelagem/casos-de-uso/README.md)
- [Matriz de rastreabilidade](../07-rastreabilidade/matriz.md)
- [Rastreabilidade de requisitos (diagrama)](rastreabilidade-requisitos.svg)
