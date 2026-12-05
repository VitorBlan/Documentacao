# Processo de desenvolvimento: Kanban no Bancada

Contexto: unidade de processo de software · milestones 1, 2 e 3 · quadro de issues no GitLab (`gitlab.fslab.dev/fabrica-de-software-i-2026/projeto2`).

## Por que Kanban

- O trabalho chega em fluxo contínuo: requisitos, histórias de usuário, diagramas (BPMN, UML, IFML, DA, DS, DE), wireframes, protótipos e documentação entram à medida que o escopo é refinado com o cliente. Não há um volume fixo de itens por ciclo, como um sprint exigiria.
- A equipe tem 4 pessoas e uma dependência clara entre a modelagem (requisitos e diagramas) e a prototipação (wireframes no Figma). O que mais atrapalha é trabalho começado e não terminado; limitar o WIP e medir o fluxo ataca isso diretamente.
- O GitLab já concentra issues e milestones. O quadro usa labels de escopo, sem ferramenta extra.
- As métricas (lead time, cycle time, vazão) saem da API do próprio GitLab. Ver [metricas/README.md](metricas/README.md).

## Colunas

| Coluna | Label no GitLab | Entrada | Saída |
|---|---|---|---|
| To Do | `workflow::Opened` | Issue na milestone, com RF ou US vinculada e critério de aceite escrito | Responsável assumido |
| Doing | `workflow::Doing` | Responsável definido e vaga dentro do limite de WIP | Artefato revisado por outro membro |
| Done | `workflow::Closed` | Critério de pronto atendido | Issue fechada |

![Fluxo do quadro Kanban com as labels workflow:: Opened, Doing e Closed](fluxo-processo.svg)

Não há coluna de revisão própria. A revisão acontece dentro de Doing, nos comentários da issue. Uma coluna Review fica como melhoria futura, caso a fila de revisão passe a aparecer nas métricas.

## Políticas

1. **Uma issue, um responsável.** Quem puxa a issue é quem a conclui.
2. **Puxar, não empurrar.** Uma issue sai de To Do somente quando Doing está abaixo do limite de WIP.
3. **Terminar antes de começar.** Issue já em Doing tem prioridade sobre qualquer issue nova.
4. **Critério de pronto.** A issue só vai para Done com o artefato (diagrama, wireframe, documento) revisado por outro membro em comentário na issue, arquivos commitados na pasta correspondente da documentação, RF ou US atualizada quando aplicável e issue fechada.
5. **Escopo registrado.** Mudar RF, US ou critério de aceite de uma issue em Doing exige comentário na issue com o motivo.
6. **Bloqueio explícito.** Issue bloqueada por outra recebe o label `blocked` e um comentário com a dependência. Ela continua em Doing e ocupa o WIP, para que o bloqueio fique visível.
7. **Métrica não é avaliação individual.** Lead time e vazão servem para ajustar o processo. Não são usados para cobrar pessoas.

## WIP

- **Limite: 5 issues em Doing** para a equipe. Uma por pessoa e uma de folga para atender urgências.
- **Por que 5.** Com WIP acima do limite, o tempo de ciclo cresce sem aumento de vazão (ver a Lei de Little em [metricas/README.md](metricas/README.md)). Com WIP muito baixo, a equipe fica ociosa esperando dependência.
- **Medição.** O limite foi ultrapassado em 48 dias da janela analisada, com pico de 36 itens em 12/10 (dia do encerramento da Milestone 1). A leitura e as ações estão em [metricas/README.md](metricas/README.md).

## Contraponto

Kanban não resolve tudo, e para esta disciplina ele tem custos que precisam ser vigiados:

- **Sem cadência.** Não há sprint, planejamento nem retrospectiva obrigatórios, como Scrum oferece. Mitigação: revisão ao fim de cada milestone, registrada em [08-qualidade/monitorias.md](../08-qualidade/monitorias.md).
- **Sem estimativa.** Kanban não exige estimar, então prever datas fica mais difícil. Mitigação: usar o lead time histórico (mediana e média) como base de previsão.
- **Prioridade implícita.** Sem sprint, a fila pode virar lista sem ordem. Mitigação: a ordem das issues em To Do é definida no planejamento da milestone.
- **Prazo de entrega.** A milestone exige escopo e data fixos, enquanto o fluxo é contínuo. Mitigação: a milestone funciona como marco de escopo; o fluxo acontece dentro dela.

## Riscos e mitigação

| Risco | Sinal no quadro | Mitigação |
|---|---|---|
| Dependência do protótipo em relação à modelagem atrasa a prototipação | Espera de issues de wireframe maior que a de diagramas | Fechar primeiro a modelagem do fluxo (BPMN ou DA) antes de abrir a issue de wireframe correspondente |
| WIP acima do limite espalha trabalho sem fechar nada | Mais de 5 issues em Doing | Não puxar com o limite cheio; priorizar o que está em Doing |
| Responsável ausente ou sobrecarregado trava uma issue | Issue sem atualização por vários dias | Comentário diário de status na issue; revisão cruzada na própria issue |
| Escopo muda sem registro | RF ou US alterado sem comentário na issue | Política 5 e revisão do RF/US na própria issue |
| Issue fechada sem revisão ou sem o arquivo versionado | Done sem comentário de revisão | Critério de pronto conferido antes do fechamento |

## Veja também

- [Métricas do quadro Kanban](metricas/README.md)
- [Glossário](../01-visao/glossario.md)
- [Backlog](../03-requisitos/backlog.md)
- [Milestone 2](../09-entregas/milestone-2.md) e [Milestone 3](../09-entregas/milestone-3.md)
- [Monitorias](../08-qualidade/monitorias.md)
