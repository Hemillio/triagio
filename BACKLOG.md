# Backlog — Triagio

**Disciplina:** Engenharia de Software — UFT\
**Responsável pela priorização:** Danilo Feitosa do Carmo, conforme [PROCESSO.md](PROCESSO.md).\
**Data de referência:** 03/12/2026 (consolidação dos registros de encerramento).\
**Base técnica definitiva para apresentação:** commit [`0814edb`](https://github.com/Hemillio/triagio/commit/0814edbf1d63b55bd838f5edc8a40b2a56267b3e).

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
| HU-02 — Agendamento | Must | Hemillio | Implementação básica; controle de conflito/capacidade não implementado e fora do escopo desta entrega | [PR #8](https://github.com/Hemillio/triagio/pull/8), antiga Issue #19 (excluída) |
| HU-03 — Checklist e finalização | Must | Danilo | Implementada | [PR #10](https://github.com/Hemillio/triagio/pull/10) |
| HU-04 — Fotografias | Must | Danilo | Implementada | [PR #14](https://github.com/Hemillio/triagio/pull/14) |
| HU-05 — Histórico | Should | Kauane | Implementada | [PR #13](https://github.com/Hemillio/triagio/pull/13) |
| HU-06 — Acompanhamento por token | Must | João | Implementada para uso local, com limitações de acesso e segurança | [PR #11](https://github.com/Hemillio/triagio/pull/11), [README.md](README.md) |
| HU-07 — Laudo | Must | João | Implementada | [PR #12](https://github.com/Hemillio/triagio/pull/12) |

O estado de implementação não equivale à aprovação de todos os critérios de aceitação. As verificações realizadas no pacote e suas limitações estão em [VALIDACAO_CD.md](docs/validacao-cd/VALIDACAO_CD.md). O registro dos critérios não atendidos está em [REQUISITOS.md](REQUISITOS.md).

## 3. Priorização e decisões de encerramento

| Ordem original | Item | Prioridade registrada/proposta | Responsável original | Situação final | Encaminhamento |
|---:|---|---|---|---|---|
| 1 | [Issue #17 — Segurança e privacidade](https://github.com/Hemillio/triagio/issues/17) | P0 | Kauane | Encerrada em 02/12; revisão aprovada por Hemillio via WhatsApp | Uso exclusivamente local com dados fictícios; limitações mantidas. |
| 2 | [Issue #18 — Documentar implementação](https://github.com/Hemillio/triagio/issues/18) | P0 | Danilo | Encerrada após merge do [PR #30](https://github.com/Hemillio/triagio/pull/30) | Documentação integrada e revisada por Hemillio. |
| 3 | Antiga Issue #21 — Interface e CSS | P1 (proposta) | Hemillio | Issue excluída; melhorias restantes fora do escopo atual | Retomar futuramente, se necessário. |
| 4 | Antiga Issue #19 — Controle de capacidade | P1 | Não definido | Issue excluída; não implementada | CA-02.3 e CA-02.4 continuam não atendidos; evolução futura. |
| 5 | Antiga Issue #20 — Entrega do veículo | P2 | Não definido | Issue excluída; não implementada | Evolução futura do fluxo de atendimento. |

As prioridades acima registram a classificação histórica, não novos compromissos. O PR #30 representava a mesma entrega da Issue #18.

**Decisão de escopo:** Hemillio confirmou via WhatsApp que os itens restantes das antigas issues #19, #20 e #21 não são necessários para a entrega acadêmica atual. A consulta ao GitHub retornou HTTP 410 (issue excluída) para os três números. Exclusão não equivale a conclusão, nem altera os requisitos originais. Não há atribuição nova de responsáveis ou prazos para essas evoluções.

## 4. Trabalho concluído ou registrado

| Item | Estado comprovado | Evidência |
|---|---|---|
| CD — Issue #22 | Encerrada em 01/12/2026 | [Issue #22](https://github.com/Hemillio/triagio/issues/22), [PR #26](https://github.com/Hemillio/triagio/pull/26) |
| Validação funcional do pacote | 13 grupos de testes aprovados no roteiro executado; relatório integrado | [PR #28](https://github.com/Hemillio/triagio/pull/28), [relatório](docs/validacao-cd/VALIDACAO_CD.md) |
| Atualização de setup-python | PR aprovado por Danilo e integrado em 02/12/2026 | [PR #29](https://github.com/Hemillio/triagio/pull/29) |
| CI/CD após PR #29 | Testes e validação do pacote concluídos com sucesso | [Execução 46957563351](https://github.com/Hemillio/triagio/actions/runs/46957563351) |
| Revisão de segurança | Análise registrada em 24/11; Issue #17 encerrada em 02/12; validação complementar registrada e aprovação de Hemillio confirmada via WhatsApp | [Comentário na Issue #17](https://github.com/Hemillio/triagio/issues/17#issuecomment-7149813626) |
| Documentação da implementação | PR aprovado por Hemillio e integrado em 02/12 | [PR #30](https://github.com/Hemillio/triagio/pull/30) |
| Consolidação documental | PR aprovado por Kauane e integrado em 02/12 | [PR #31](https://github.com/Hemillio/triagio/pull/31) |
| Validação final de CI/CD | PR aprovado por Kauane e Hemillio e integrado em 02/12 | [PR #32](https://github.com/Hemillio/triagio/pull/32) |
| Versão selecionada | 33 testes aprovados; pacote publicado; código aprovado por Hemillio | [Execução 47022055003](https://github.com/Hemillio/triagio/actions/runs/47022055003) |

## 5. Evidência da organização do quadro

Na visualização Priority board observada em 02/12/2026 às 16h05 (horário de Palmas), havia 23 cartões: três P0 (#17, #18 e PR #30), um P1 (#19), um P2 (#20) e 18 cartões concluídos sem prioridade atribuída. A Issue #21 não estava visível. Essa contagem é uma fotografia daquele momento, anterior ao merge do PR #29; não representa a quantidade de histórias ou o estado permanente do projeto.

- [Quadro de tarefas](https://github.com/users/Hemillio/projects/1)
- [Visualização por prioridade](https://github.com/users/Hemillio/projects/1/views/2)
- [Issues abertas](https://github.com/Hemillio/triagio/issues?q=is%3Aissue+is%3Aopen)

## 6. Consolidação das responsabilidades

| Responsável | Resultado registrado | Evidência |
|---|---|---|
| Danilo | Vistorias, validação funcional do CD, revisão do PR #29, implementação documentada e priorização | PRs #10, #14, #28, #29, #30 e #31 |
| Kauane | Clientes, veículos e histórico; revisão de segurança e 10 testes complementares aprovados | [Issue #17](https://github.com/Hemillio/triagio/issues/17#issuecomment-7362436460); aprovação de Hemillio via WhatsApp |
| Hemillio | Agenda e interface; ensaio em Windows; instalação e fluxo crítico em Artifact extraído confirmados via WhatsApp | [DEMONSTRACAO.md](docs/validacao-final/DEMONSTRACAO.md) |
| João | Portal, laudo, CI/CD, verificação do pacote e cenários complementares | [PR #32](https://github.com/Hemillio/triagio/pull/32), [ENTREGA_CICD.md](docs/validacao-final/ENTREGA_CICD.md) |

O código selecionado para apresentação é [`0814edb`](https://github.com/Hemillio/triagio/commit/0814edbf1d63b55bd838f5edc8a40b2a56267b3e). Não foram solicitadas novas alterações funcionais. A consolidação documental deve passar por revisão antes do merge. A conferência final dos cartões do GitHub Projects permanece necessária: a consulta de issues e PRs não substitui a observação do quadro. A apresentação e eventual avaliação pelo professor não são declaradas realizadas.

## 7. Histórico de revisão

- 02/12/2026: registro da priorização, das evidências de entrega, das limitações e das decisões ainda pendentes.

- 03/12/2026: consolidação dos resultados e decisões de encerramento; preservação do histórico do quadro e das limitações.
