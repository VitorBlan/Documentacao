# Processo AS-IS: atendimento presencial na oficina

Milestone 3 · Unidade de processo (Fábrica de Software I)

Descreve como a oficina atende o cliente hoje, antes de qualquer sistema, do ponto de vista do cliente, da secretária, do mecânico e do estoquista. O diagrama não propõe solução. Os passos que dependem de decisão do grupo estão marcados como "(a confirmar)".

![Processo AS-IS do atendimento presencial na oficina](processo-as-is.svg)

O arquivo editável está em [processo-as-is.bpmn](processo-as-is.bpmn), no padrão BPMN 2.0, e abre no Camunda Modeler ou no bpmn.io. Ele reproduz os mesmos participantes, raias, atividades, gateways, eventos e fluxos de mensagem da figura acima. Os passos marcados "(a confirmar)" continuam pendentes de decisão do grupo (ver a seção Divergências).

## Legenda

| Elemento | Representação | Significado |
|---|---|---|
| Pool | Retângulo com rótulo lateral | Participante: Cliente ou Oficina |
| Raia | Faixa dentro da pool da oficina | Papel dentro da oficina: Secretária, Mecânico ou Estoquista |
| Evento de início | Círculo fino | Onde o fluxo começa (chegada do veículo, resposta do cliente, início do conserto) |
| Evento de início de mensagem | Círculo fino com envelope | Início disparado por mensagem (resposta do cliente, veículo recebido) |
| Evento intermediário de mensagem | Círculo duplo com envelope | Espera por uma mensagem (orçamento recebido, consulta sobre a peça, veículo e chave recebidos) |
| Evento de fim | Círculo grosso | Onde o fluxo termina |
| Atividade manual | Retângulo arredondado | Trabalho feito por pessoa, sem apoio de sistema |
| Gateway exclusivo | Losango com X | Decisão: apenas um caminho é seguido, com condição em cada saída |
| Fluxo de sequência | Seta cheia | Ordem de execução dentro de uma pool |
| Fluxo de mensagem | Seta tracejada | Troca de mensagem entre pools (cliente e oficina) |

## Atividades: classificação

No estado atual não existe sistema. Todas as atividades são executadas por pessoas, com apoio apenas de papel e de contato direto com o cliente.

| Atividade (raia) | Classificação | Entrada | Saída |
|---|---|---|---|
| Entregar o veículo na oficina (Cliente) | Manual | Veículo e motivo do serviço | Veículo na oficina |
| Receber orçamento (Cliente) | Evento de mensagem | Orçamento enviado pelo mecânico | Orçamento apresentado ao cliente |
| Aprovar por telefone, mensagem ou pessoalmente (Cliente) | Manual | Orçamento recebido | Aprovação ou recusa comunicada à oficina |
| Pagar taxa de R$ 100,00 e retirar o veículo (Cliente) | Manual (a confirmar) | Recusa do orçamento | Veículo devolvido ao cliente |
| Receber a taxa e devolver o veículo (Secretária) | Manual (a confirmar) | Recusa do orçamento | Veículo devolvido e taxa recebida |
| Converter o orçamento em OS (Secretária) | Manual, candidata a automação (a confirmar) | Orçamento aprovado | Ordem de serviço aberta |
| Encaminhar o veículo ao box com mecânico (Secretária) | Manual, candidata a automação | Box livre e mecânico disponível | Veículo no box com mecânico |
| Aguardar box livre na oficina (Secretária) | Manual | Box ocupado | Box liberado para o veículo |
| Revisar o veículo e identificar o problema (Mecânico) | Manual | Veículo recebido | Diagnóstico do problema |
| Gerar o orçamento (Mecânico) | Manual, candidata a automação | Diagnóstico do problema | Orçamento enviado à secretária |
| Executar o conserto e entregar a chave (Mecânico) | Manual | Peças disponíveis e OS | Veículo consertado e chave entregue |
| Verificar fisicamente as peças (Estoquista) | Manual, candidata a automação | Peças solicitadas pelo mecânico | Peças disponíveis ou não |
| Separar as peças e entregá-las ao mecânico (Estoquista) | Manual | Peças disponíveis | Peças com o mecânico |
| Consultar o cliente sobre a espera (Estoquista) | Manual | Peça indisponível | Aceite ou recusa do cliente |
| Aguardar a chegada da peça (Estoquista) | Manual | Cliente aceitou esperar | Peça chegada à oficina |

Resumo: 14 atividades manuais; 0 apoiadas por sistema; 4 candidatas a automação (gerar o orçamento, converter o orçamento em OS, encaminhar o veículo ao box e verificar fisicamente as peças), por terem entrada e saída estruturadas e se repetirem em todo atendimento. Três passos dependem de confirmação do grupo, sinalizados com "(a confirmar)".

Os passos de lançamento no estoque, de atualização de status para "Concluído" e de geração de relatórios gerenciais não aparecem neste diagrama, porque dependem do sistema. Eles serão tratados no documento to-be.

## Requisitos de processo verificáveis

Os IDs RP-nn são requisitos do processo atual e não se confundem com RF-0xx. Cada um cita o caso de uso (UC) do catálogo do projeto que trata a mesma etapa, quando existe.

- **RP-01 (UC-006, cadastrar orçamento).** Nenhum serviço é executado sem orçamento apresentado ao cliente. Trecho: "Gerar o orçamento" leva a "Receber orçamento" e a "Aprova?"; a execução só é alcançada pelo ramo "[sim]". Verificação: todo caminho que chega a "Executar o conserto e entregar a chave" passa pelo gateway "Aprovado?" com a saída "[sim]".
- **RP-02 (UC-009 e UC-010, mudar status do orçamento).** Toda resposta do cliente é tratada antes de qualquer outro passo. Trecho: "Resposta do cliente" dispara o gateway "Aprovado?", que tem as saídas "[sim]" e "[não]". Verificação: o gateway "Aprovado?" tem exatamente duas saídas, ambas com condição.
- **RP-03 (sem caso de uso no catálogo).** Peça indisponível gera consulta ao cliente antes de qualquer cancelamento ou espera. Trecho: "Peças disponíveis?" com saída "[não]" leva a "Consultar o cliente sobre a espera", que leva a "Aceita esperar?". Verificação: nenhum caminho com peça indisponível termina em "Serviço cancelado" sem passar por essa consulta.

## Dores do processo

Cada dor indica se tem evidência na RFP ou se é hipótese a validar.

1. **Aprovação sem comprovação.** A aprovação pode chegar por telefone, mensagem ou pessoalmente, e a secretária a registra por conta própria. Evidência: a RFP informa que a oficina não consegue comprovar quem aprovou cada serviço.
2. **Ocupação dos boxes sem visibilidade.** O veículo pode aguardar box livre sem que a oficina tenha um painel de ocupação. Evidência: a RFP informa que a oficina não acompanha a ocupação dos boxes.
3. **Estoque sem registro.** A verificação das peças é feita fisicamente, sem consulta a um registro de estoque. Evidência: a RFP informa que a oficina não acompanha o estoque de peças.
4. **Espera do cliente sem informação formal.** Quando a peça não está disponível, a consulta ao cliente depende do estoquista. Hipótese: o cliente pode não receber informação de prazo de forma padronizada. A validar com a oficina.
5. **Taxa sem destinação definida.** A taxa de R$ 100,00 é recebida no balcão, mas o diagrama não define se ela é cobrada também em caso de recusa por falta de peça. Hipótese: a regra pode variar conforme o atendente. A validar com a oficina.

## Divergências

Decisões em aberto e diferenças entre as fontes, que afetam este diagrama.

- **Quem converte o orçamento em OS.** Adotado neste diagrama: a secretária. A confirmar pelo grupo.
- **Quem recebe a taxa de R$ 100,00 e quando.** Adotado: a secretária, no balcão. A confirmar.
- **Quem registra a aprovação recebida por telefone ou mensagem.** Adotado: a secretária. A confirmar.
- **Cobrança da taxa em caso de peça indisponível.** Não definida. A confirmar.
- **Registro da conclusão do serviço.** O diagrama não mostra onde a conclusão fica registrada. A tratar no to-be.
- **Ator Estoquista.** O papel aparece neste diagrama, mas não consta na tabela de atores do índice da documentação (lacuna L-14 de [07-rastreabilidade/lacunas.md](../../07-rastreabilidade/lacunas.md)).

## Veja também

- [Processo: visão geral](../README.md)
- [Glossário](../../01-visao/glossario.md)
- [Casos de uso](../../05-modelagem/casos-de-uso/README.md)
- [Requisitos funcionais](../../03-requisitos/requisitos-funcionais.md)
- [Modelagem de atividades](../../05-modelagem/atividades/README.md)
- [Milestone 3](../../09-entregas/milestone-3.md)
