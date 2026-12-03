# Mapa do site

Fábrica de Software I · Protótipo do sistema · Milestones 2 e 3

O mapa do site organiza as telas do Bancada por área, a partir do perfil de acesso de cada ator. Ele descreve o que cada perfil enxerga e a qual caso de uso cada tela responde. Os IDs das telas seguem a convenção `T-<perfil>-NN` definida no [README do protótipo](README.md). O diagrama foi desenhado na página "01 · Site Map" do arquivo do Figma "[Gestão de Oficina Mecânica](https://www.figma.com/design/EHj0Js5KtOJ88TRQd5fTJI/Gest%C3%A3o-de-Oficina-Mec%C3%A2nica?node-id=1108-3313)".

## Níveis da hierarquia

| Nível | Elemento | Exemplo |
|---|---|---|
| Raiz | Sistema | Bancada |
| 1 | Área, uma por perfil de acesso | Secretária (SEC) |
| 2 | Seção, item do menu lateral da área | Clientes |
| 3 | Tela, com ID `T-<perfil>-NN` | `T-SEC-03` Cadastro de cliente |

## Hierarquia

- Bancada
  - Público (PUB)
    - Acesso: Login (`T-PUB-01`)
  - Secretária (SEC)
    - Painel: Painel (`T-SEC-01`)
    - Clientes: Cadastrar cliente (`T-SEC-03` a `T-SEC-05`), Atualizar informações do cliente (`T-SEC-08` a `T-SEC-10`), Ver informações do cliente (`T-SEC-07`), Listar clientes cadastrados (`T-SEC-02`, `T-SEC-06`)
    - Carros: Cadastrar carro (`T-SEC-12`, `T-SEC-13`), Atualizar informações do carro (`T-SEC-16`), Ver informações do carro (`T-SEC-15`), Listar carros cadastrados (`T-SEC-11`, `T-SEC-14`), Consultar histórico do veículo (`T-SEC-17` a `T-SEC-21`)
    - Orçamentos: Criar orçamento (`T-SEC-24` a `T-SEC-26`), Atualizar informações do orçamento (`T-SEC-29` a `T-SEC-32`), Ver informações do orçamento (`T-SEC-28`, `T-SEC-33`), Listar orçamentos cadastrados (`T-SEC-22`, `T-SEC-23`, `T-SEC-27`, `T-SEC-34` a `T-SEC-43`)
    - OS: Criar OS (sem tela própria: ação "Iniciar execução" em `T-SEC-33`), Atualizar informações da OS (`T-SEC-48`, `T-SEC-49`), Ver informações da OS (`T-SEC-48`, `T-SEC-52`), Listar OS cadastradas (`T-SEC-44` a `T-SEC-47`, `T-SEC-50`, `T-SEC-51`)
    - Agenda dos Box: Lista de box (`T-SEC-53`, `T-SEC-55`), Finalizar serviço do box (`T-SEC-54`, `T-SEC-55`), Designar box e mecânico (`T-SEC-56`, `T-SEC-57`)
  - Estoquista (EST)
    - Painel: Painel do estoquista (sem wireframe)
    - Peças e Estoque: Cadastrar peça (`T-EST-04`, `T-EST-05`), Atualizar informações da peça (`T-EST-07`, `T-EST-08`), Ver informações da peça (`T-EST-06`, `T-EST-09`, `T-EST-10`), Listar peças cadastradas (`T-EST-01` a `T-EST-03`), Ver alertas de estoque (`T-EST-11`)
    - Distribuidora: Cadastrar distribuidora (`T-EST-13` a `T-EST-15`), Atualizar informações da distribuidora (`T-EST-17`), Ver informações da distribuidora (`T-EST-16`), Listar distribuidoras cadastradas (`T-EST-12`)
  - Gerente (GER)
    - Relatórios: Lista de relatórios (`T-GER-01`), Ver informações de um relatório (sem wireframe)

No diagrama, a raiz aparece como HOME e a área Público não é desenhada: o Login (`T-PUB-01`) é o estado inicial para quem ainda não entrou no sistema. O Painel do estoquista e a tela "Ver informações de um relatório" estão no mapa, mas ainda não têm wireframe (PN-02 do [README do protótipo](README.md#pendências)). As telas `T-EST-18` a `T-EST-30` são versões anteriores das telas de peças e ficam fora do mapa.

![Diagrama da hierarquia do site](site-map.svg)

## Perfil de acesso por área

Cada célula indica se o perfil da coluna acessa a área. Nenhum perfil tem acesso parcial: cada um enxerga a área Público e a sua própria área.

| Área | Público (sem sessão) | Secretária | Estoquista | Gerente |
|---|---|---|---|---|
| Público (PUB) | sim | sim | sim | sim |
| Secretária (SEC) | não | sim | não | não |
| Estoquista (EST) | não | não | sim | não |
| Gerente (GER) | não | não | não | sim |

Fonte: RF-003 e RF-004 em [requisitos-funcionais.md](../03-requisitos/requisitos-funcionais.md) e a tabela de [atores](../03-requisitos/README.md#atores). A API ainda não foi implementada; quando houver código, e a tabela divergir dele, prevalece o código.

Regras de acesso observadas nos requisitos e refletidas nas telas:

- Só entra no sistema o funcionário com login e senha. O mecânico (ACT-02) não tem login e, por isso, não tem área no mapa (RF-003).
- O perfil vem da função do funcionário, e o menu lateral mostra só as seções da área do perfil (RF-004). Nos wireframes, `T-GER-01` e `T-EST-04` ainda mostram o menu da secretária (PN-03).
- A aprovação e a recusa do orçamento são registradas pela secretária, com o meio da resposta do cliente (RF-021, RF-022).
- A OS não tem formulário de cadastro: ela nasce do orçamento aprovado, pela ação "Iniciar execução" (RF-034).
- A secretária designa o box e o mecânico responsável pela OS. Um box com OS em execução não recebe outra designação (RF-035, RF-036).

## Tabela tela para US

Cada tela aponta para as histórias de [historias-de-usuario.md](../03-requisitos/historias-de-usuario.md) que ela realiza. Onde a célula indica lacuna, nenhuma história cobre a tela, e a pendência PN-01 do README registra o que falta. Os casos de uso vêm da tabela de [requisitos funcionais](../03-requisitos/requisitos-funcionais.md).

| ID | Tela | UC | US | Acesso |
|---|---|---|---|---|
| `T-PUB-01` | Login: entrar no sistema | Autenticar-se | US-001 | Público |
| `T-SEC-01` | Painel: visão geral do atendimento | Autenticar-se | US-002 (parcial: só o bloco "Prontos para retirada") | Secretária |
| `T-SEC-02` | Lista de clientes | UC-003 | US-010, US-005 | Secretária |
| `T-SEC-03` | Cadastro de cliente | UC-001 | US-003 | Secretária |
| `T-SEC-04` | Cadastro de cliente: informações conflitantes | UC-001 | US-003 | Secretária |
| `T-SEC-05` | Cliente cadastrado com sucesso | UC-001 | US-003 | Secretária |
| `T-SEC-06` | Lista de clientes: com o novo cliente | UC-003 | US-010 | Secretária |
| `T-SEC-07` | Perfil do cliente | UC-011 | US-013 | Secretária |
| `T-SEC-08` | Editar cadastro do cliente | UC-002 | US-004 | Secretária |
| `T-SEC-09` | Editar cadastro do cliente: variante | UC-002 | US-004 | Secretária |
| `T-SEC-10` | Cadastro atualizado com sucesso | UC-002 | US-004 | Secretária |
| `T-SEC-11` | Lista de carros | UC-008 | US-011 | Secretária |
| `T-SEC-12` | Cadastro de carro | UC-004 | US-006 | Secretária |
| `T-SEC-13` | Confirmação: carro cadastrado | UC-004 | US-006 | Secretária |
| `T-SEC-14` | Lista de carros: com o novo carro | UC-008 | US-011 | Secretária |
| `T-SEC-15` | Informações do carro | UC-012 | US-014 | Secretária |
| `T-SEC-16` | Atualização cadastral do carro | UC-005 | US-007 | Secretária |
| `T-SEC-17` | Histórico do veículo: estado inicial | UC-012 | US-029, US-030 | Secretária |
| `T-SEC-18` | Histórico do veículo: placa não encontrada | UC-012 | US-029 | Secretária |
| `T-SEC-19` | Histórico do veículo: sem histórico | UC-012 | US-029 | Secretária |
| `T-SEC-20` | Histórico do veículo: veículo encontrado | UC-012 | US-029 | Secretária |
| `T-SEC-21` | Histórico do veículo: detalhe da OS | UC-012 | US-029 | Secretária |
| `T-SEC-22` | Histórico de orçamentos: vazio | UC-007 | US-018 | Secretária |
| `T-SEC-23` | Histórico de orçamentos: listagem | UC-007 | US-018 | Secretária |
| `T-SEC-24` | Novo orçamento: formulário vazio | UC-006 | US-016 | Secretária |
| `T-SEC-25` | Novo orçamento: formulário preenchido | UC-006 | US-016 | Secretária |
| `T-SEC-26` | Orçamento criado com sucesso | UC-006 | US-016 | Secretária |
| `T-SEC-27` | Histórico de orçamentos: com o novo orçamento | UC-007 | US-018 | Secretária |
| `T-SEC-28` | Orçamento ORC-1043: em aberto | UC-006, UC-010 | US-016 | Secretária |
| `T-SEC-29` | Orçamento ORC-1043: adicionar serviços e mecânico | UC-006 | US-016 | Secretária |
| `T-SEC-30` | Confirmação: orçada criada | UC-006 | US-016 | Secretária |
| `T-SEC-31` | Orçamento ORC-1043: orçado: aprovar ou recusar | UC-007, UC-009, UC-010 | US-017 | Secretária |
| `T-SEC-32` | Confirmação: orçamento aprovado | UC-010 | US-017 | Secretária |
| `T-SEC-33` | Orçamento ORC-1043: aprovado: iniciar execução | UC-014 | US-017, US-028 | Secretária |
| `T-SEC-34` | Histórico de orçamentos: após a aprovação | UC-007 | US-018 | Secretária |
| `T-SEC-35` | Filtro por status: menu aberto | UC-007 | US-026 | Secretária |
| `T-SEC-36` | Filtro em aberto: menu aberto | UC-007 | US-026 | Secretária |
| `T-SEC-37` | Filtro em aberto: resultado | UC-007 | US-026 | Secretária |
| `T-SEC-38` | Filtro orçados: menu aberto | UC-007 | US-026 | Secretária |
| `T-SEC-39` | Filtro orçados: resultado | UC-007 | US-026 | Secretária |
| `T-SEC-40` | Filtro aprovados: menu aberto | UC-007 | US-026 | Secretária |
| `T-SEC-41` | Filtro aprovados: resultado | UC-007 | US-026 | Secretária |
| `T-SEC-42` | Filtro recusados: menu aberto | UC-007 | US-026 | Secretária |
| `T-SEC-43` | Filtro recusados: resultado | UC-007 | US-026 | Secretária |
| `T-SEC-44` | Ordens de serviço aprovadas: tela inicial | UC-014 | US-012 | Secretária |
| `T-SEC-45` | Filtro por status: aprovadas: menu aberto | UC-014 | US-012 | Secretária |
| `T-SEC-46` | OS em execução: listagem | UC-014 | US-012 | Secretária |
| `T-SEC-47` | Filtro por status: em execução: menu aberto | UC-014 | US-012 | Secretária |
| `T-SEC-48` | OS em execução: detalhe: finalizar | UC-013, UC-014 | US-015, US-028 | Secretária |
| `T-SEC-49` | Confirmação: OS finalizada | UC-013 | US-028 | Secretária |
| `T-SEC-50` | OS finalizadas: listagem | UC-014 | US-012 | Secretária |
| `T-SEC-51` | Filtro por status: finalizadas: menu aberto | UC-014 | US-012 | Secretária |
| `T-SEC-52` | OS finalizada: detalhe e histórico | UC-013, UC-014 | US-015, US-027 | Secretária |
| `T-SEC-53` | Agenda dos boxes: box em execução | UC-014 | sem US própria; issue #42 (agenda de boxes) | Secretária |
| `T-SEC-54` | Concluir serviço | UC-013 | US-028; issue #42 (agenda de boxes) | Secretária |
| `T-SEC-55` | Agenda dos boxes: serviço concluído: box liberado | UC-013 | sem US própria; issue #42 (agenda de boxes) | Secretária |
| `T-SEC-56` | Designar box e mecânico | UC-014 | sem US própria; issue #42 (agenda de boxes) | Secretária |
| `T-SEC-57` | Confirmação: box designado | UC-014 | sem US própria; issue #42 (agenda de boxes) | Secretária |
| `T-EST-01` | Peças e estoque: listagem | Autenticar-se, UC-020 | US-023, US-024 | Estoquista |
| `T-EST-02` | Peças e estoque: filtro aplicado | UC-020 | US-023 | Estoquista |
| `T-EST-03` | Peças e estoque: sem resultados | UC-020 | US-023 | Estoquista |
| `T-EST-04` | Cadastrar peça: a redesenhar | UC-017 | US-019 | Estoquista |
| `T-EST-05` | Peça cadastrada com sucesso | UC-017 | US-019 | Estoquista |
| `T-EST-06` | Detalhes da peça | UC-021 | US-020, US-024 | Estoquista |
| `T-EST-07` | Editar peça | UC-022 | US-021 | Estoquista |
| `T-EST-08` | Peça atualizada com sucesso | UC-022 | US-021 | Estoquista |
| `T-EST-09` | Excluir peça: confirmação | UC-022 | US-022 | Estoquista |
| `T-EST-10` | Peça excluída com sucesso | UC-022 | US-022 | Estoquista |
| `T-EST-11` | Alertas de estoque | UC-020 | US-024 | Estoquista |
| `T-EST-12` | Distribuidoras: listagem | UC-018 | sem US (lacuna) | Estoquista |
| `T-EST-13` | Distribuidoras: cadastro | UC-015 | sem US (lacuna) | Estoquista |
| `T-EST-14` | Distribuidoras: informações conflitantes | UC-015 | sem US (lacuna) | Estoquista |
| `T-EST-15` | Distribuidoras: cadastrada com sucesso | UC-015 | sem US (lacuna) | Estoquista |
| `T-EST-16` | Distribuidoras: ver informações | UC-019 | sem US (lacuna) | Estoquista |
| `T-EST-17` | Distribuidoras: atualização cadastral | UC-016 | sem US (lacuna) | Estoquista |
| `T-GER-01` | Relatórios: tela principal | Autenticar-se, UC-023 | sem US (lacuna) | Gerente |

## Veja também

- [Protótipo: índice e inventário de telas](README.md)
- [Diagrama do mapa do site](site-map.svg)
- [IFML: fluxos de interação](ifml/README.md)
- [Histórias de usuário](../03-requisitos/historias-de-usuario.md)
- [Requisitos funcionais](../03-requisitos/requisitos-funcionais.md)
