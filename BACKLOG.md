# Backlog — Triagio

**Disciplina:** Engenharia de Software — UFT\
**Responsável pela priorização:** Danilo Feitosa do Carmo, conforme [PROCESSO.md](PROCESSO.md).\
**Data de referência:** 02/12/2026.\
**Base técnica:** commit [`43b3e8b`](https://github.com/Hemillio/triagio/commit/43b3e8bc98edf4145baad71909946f31b1473a4a).

Este documento registra a priorização de encerramento do projeto, as pendências e as justificativas das decisões. Não substitui [REQUISITOS.md](REQUISITOS.md), que conserva as histórias, os critérios de aceitação e as prioridades Must/Should originais. O [GitHub Projects](https://github.com/users/Hemillio/projects/1/views/2) é a referência operacional para o andamento das tarefas; este arquivo registra a situação observada na data de referência.

## 1. Critérios de priorização

A ordem considera a importância para a demonstração acadêmica local, o risco de segurança e privacidade, o cumprimento dos requisitos, as dependências entre módulos e a estabilidade da versão já validada. O objetivo é concluir as entregas existentes antes de ampliar o escopo.

| Prioridade | Critério de classificação |
|---|---|
| P0 — Alta | Trabalho relevante para a conclusão da entrega atual, incluindo validação, segurança e documentação. |
| P1 — Média | Melhoria relevante que pode ser planejada após a estabilização, respeitando requisitos e decisões de escopo. |
| P2 — Baixa | Ampliação de funcionalidade sem bloqueio identificado para a demonstração do fluxo atual. |

Prioridade e status são independentes. Um item P0 pode estar em revisão; um item P1 pode permanecer no backlog. Não foram atribuídos pontos de esforço ou prazos sem estimativas acordadas pela equipe.

## 2. Histórias de usuário e situação técnica

| História | Prioridade original | Responsável principal | Situação observada | Evidência |
|---|---|---|---|---|
| HU-01 — Cadastro | Must | Kauane | Implementada | [PR #6](https://github.com/Hemillio/triagio/pull/6), [#7](https://github.com/Hemillio/triagio/pull/7), [#9](https://github.com/Hemillio/triagio/pull/9) |
| HU-02 — Agendamento | Must | Hemillio | Implementação básica; controle de conflito/capacidade pendente | [PR #8](https://github.com/Hemillio/triagio/pull/8), [Issue #19](https://github.com/Hemillio/triagio/issues/19) |
| HU-03 — Checklist e finalização | Must | Danilo | Implementada | [PR #10](https://github.com/Hemillio/triagio/pull/10) |
| HU-04 — Fotografias | Must | Danilo | Implementada | [PR #14](https://github.com/Hemillio/triagio/pull/14) |
| HU-05 — Histórico | Should | Kauane | Implementada | [PR #13](https://github.com/Hemillio/triagio/pull/13) |
| HU-06 — Acompanhamento por token | Must | João | Implementada para uso local, com limitações de acesso e segurança | [PR #11](https://github.com/Hemillio/triagio/pull/11), [README.md](README.md) |
| HU-07 — Laudo | Must | João | Implementada | [PR #12](https://github.com/Hemillio/triagio/pull/12) |

O estado de implementação não equivale à aprovação de todos os critérios de aceitação. As verificações realizadas no pacote e suas limitações estão em [VALIDACAO_CD.md](docs/validacao-cd/VALIDACAO_CD.md). O registro dos critérios não atendidos está em [REQUISITOS.md](REQUISITOS.md).

## 3. Pendências e decisões de prioridade

| Ordem proposta | Item | Prioridade | Responsável registrado | Situação em 02/12/2026 | Justificativa e encaminhamento |
|---:|---|---|---|---|---|---|
| 1 | [Issue #17 — Revisar segurança e privacidade](https://github.com/Hemillio/triagio/issues/17) | P0 | Kauane | Aberta; In progress no quadro observado | Análise já registrada pela responsável. Falta validar a conclusão com Hemillio e considerar a observação posterior sobre o menu interno no portal. Não implica reimplementar segurança completa para uso local. |
| 2 | [Issue #18 — Documentar implementação](https://github.com/Hemillio/triagio/issues/18) | P0 | Danilo | Aberta; In review | Documento publicado no [PR #30](https://github.com/Hemillio/triagio/pull/30), aguardando revisão e integração. |
| 3 | [Issue #21 — Melhorar interface e CSS](https://github.com/Hemillio/triagio/issues/21) | P1 (proposta) | Hemillio | Aberta; ausente do quadro observado | Priorizar apenas correções que impeçam a demonstração; melhorias estéticas mais amplas ficam condicionadas à decisão de escopo. |
| 4 | [Issue #19 — Controle de capacidade](https://github.com/Hemillio/triagio/issues/19) | P1 | Não definido | Aberta; Backlog | Trata uma lacuna da HU-02, em particular CA-02.3 e CA-02.4. Proposta de evolução; se for requisito obrigatório da entrega, reavaliar a prioridade e definir responsável. |
| 5 | [Issue #20 — Entrega do veículo](https://github.com/Hemillio/triagio/issues/20) | P2 | Não definido | Aberta; Backlog | Ampliação do fluxo atual de triagem de entrada. Proposta de melhoria futura. |

A ordem dentro de uma mesma faixa é uma proposta de trabalho, e não uma nova regra de negócio. O PR #30 também foi classificado como P0 e colocado em In review; ele representa a mesma entrega da Issue #18 e não deve ser contado como uma segunda funcionalidade.

**Situação do escopo:** o histórico de remoção de cartões do projeto e a comunicação inicial com Hemillio não permitem confirmar inequivocamente a exclusão definitiva das issues #19, #20 e #21 da entrega atual. As prioridades P1/P2 não dispensam critérios de aceitação originais. Registrar a decisão do grupo antes de tratar esses itens como fora do escopo final ou encerrar as issues. Não atribuir responsáveis a #19 e #20 sem acordo da equipe.

## 4. Trabalho concluído ou encaminhado

| Item | Estado comprovado | Evidência |
|---|---|---|
| CD — Issue #22 | Encerrada em 01/12/2026 | [Issue #22](https://github.com/Hemillio/triagio/issues/22), [PR #26](https://github.com/Hemillio/triagio/pull/26) |
| Validação funcional do pacote | 13 grupos de testes aprovados no roteiro executado; relatório integrado | [PR #28](https://github.com/Hemillio/triagio/pull/28), [relatório](docs/validacao-cd/VALIDACAO_CD.md) |
| Atualização de setup-python | PR aprovado por Danilo e integrado em 02/12/2026 | [PR #29](https://github.com/Hemillio/triagio/pull/29) |
| CI/CD após PR #29 | Testes e validação do pacote concluídos com sucesso | [Execução 46957563351](https://github.com/Hemillio/triagio/actions/runs/46957563351) |
| Revisão de segurança | Análise registrada em 24/11/2026 (horário de Palmas); validação e fechamento pendentes | [Comentário na Issue #17](https://github.com/Hemillio/triagio/issues/17#issuecomment-7149813626) |
| Documentação da implementação | PR aberto, ainda não integrado na data de referência | [PR #30](https://github.com/Hemillio/triagio/pull/30) |

## 5. Evidência da organização do quadro

Na visualização Priority board observada em 02/12/2026 às 16h05 (horário de Palmas), havia 23 cartões: três P0 (#17, #18 e PR #30), um P1 (#19), um P2 (#20) e 18 cartões concluídos sem prioridade atribuída. A Issue #21 não estava visível. Essa contagem é uma fotografia daquele momento, anterior ao merge do PR #29; não representa a quantidade de histórias ou o estado permanente do projeto.

- [Quadro de tarefas](https://github.com/users/Hemillio/projects/1)
- [Visualização por prioridade](https://github.com/users/Hemillio/projects/1/views/2)
- [Issues abertas](https://github.com/Hemillio/triagio/issues?q=is%3Aissue+is%3Aopen)

## 6. Encaminhamento para encerramento

| Responsável | Próximo passo | Dependência |
|---|---|---|
| Danilo | Consolidar backlog e iterações; acompanhar PR #30; preparar apresentação | Revisão de outro integrante e confirmação de escopo pelo grupo |
| Kauane | Solicitar validação da análise de segurança já realizada; confirmar a validação funcional de clientes e histórico no pacote | Hemillio para validar e encerrar #17; versão aprovada para conferência final |
| Hemillio | Confirmar escopo; revisar PR #30 e análise #17; preparar o computador e ensaiar a demonstração | Pacote final identificado e problemas impeditivos resolvidos |
| João | Conferir CI/CD após integração do PR #29; verificar portal/laudos e disponibilizar o pacote aprovado | Integrações necessárias para selecionar a versão final |

As atividades acima são encaminhamentos de encerramento, não declaração de que foram executadas. O grupo deve atualizar o quadro conforme as entregas forem efetivamente revisadas e concluídas, respeitando a definição de pronto do [PROCESSO.md](PROCESSO.md).

## 7. Histórico de revisão

- 02/12/2026: registro da priorização, das evidências de entrega, das limitações e das decisões ainda pendentes.
