# Requisitos — Triagio

## 1. Objetivo

Este documento transforma as necessidades e o escopo registrados em `DESCOBERTA.md` em itens verificáveis de backlog.

Convenções:

- `HU-xx`: história de usuário;
- `CA-xx.y`: critério de aceitação;
- `RN-xx`: regra de negócio;
- `RQ-xx`: restrição/qualidade.

## 2. Backlog priorizado

| Id | História de usuário | Origem | Prioridade |
|---|---|---|---|
| HU-01 | Como atendente, quero cadastrar cliente e veículo para iniciar o atendimento | Escopo/MVP | Must |
| HU-02 | Como cliente/atendente, quero agendar a recepção do veículo para reduzir conflito de horários | N4 | Must |
| HU-03 | Como atendente, quero preencher a vistoria digital para registrar o estado de entrada do veículo | N1 | Must |
| HU-04 | Como atendente, quero anexar fotos à vistoria para registrar evidências do estado do veículo | N2 | Must |
| HU-05 | Como gerente, quero consultar o histórico de vistorias pela placa para recuperar registros anteriores | N5 | Should |
| HU-06 | Como cliente, quero acompanhar a vistoria por link/token para consultar o status remotamente | N3 | Must |
| HU-07 | Como atendente/cliente, quero gerar e consultar um laudo simplificado da vistoria | Escopo | Must |

## 3. Critérios de aceitação

### HU-01 — Cadastrar cliente e veículo

- **CA-01.1:** o atendente informa, no mínimo, nome do cliente, placa, modelo e ano do veículo.
- **CA-01.2:** a placa identifica unicamente um veículo no cadastro.
- **CA-01.3:** após o cadastro, o veículo fica associado ao cliente.
- **CA-01.4:** se a placa já existir, o sistema não cria um segundo veículo com a mesma placa e informa o conflito.

### HU-02 — Agendar recepção

- **CA-02.1:** é possível selecionar um veículo cadastrado e uma data/hora para a recepção.
- **CA-02.2:** o agendamento fica associado ao veículo.
- **CA-02.3:** o sistema não confirma dois agendamentos incompatíveis para o mesmo horário quando isso gerar conflito na agenda.
- **CA-02.4:** o sistema informa claramente quando o horário escolhido não estiver disponível.

### HU-03 — Preencher vistoria digital

- **CA-03.1:** a vistoria fica associada ao veículo.
- **CA-03.2:** o atendente consegue registrar avarias por região do veículo.
- **CA-03.3:** o atendente consegue registrar o nível de combustível.
- **CA-03.4:** o atendente consegue registrar pertences encontrados no veículo.
- **CA-03.5:** a vistoria permanece em estado de preenchimento até ser finalizada.
- **CA-03.6:** ao finalizar, o sistema registra data/hora da conclusão.

### HU-04 — Anexar fotos

- **CA-04.1:** cada foto fica associada a uma vistoria.
- **CA-04.2:** são aceitas no máximo 4 fotos por vistoria.
- **CA-04.3:** cada arquivo pode ter no máximo 3 MB.
- **CA-04.4:** arquivo que ultrapassar o limite é recusado com mensagem compreensível.

### HU-05 — Consultar histórico pela placa

- **CA-05.1:** o usuário interno pesquisa um veículo pela placa.
- **CA-05.2:** o sistema lista as vistorias anteriores associadas ao veículo.
- **CA-05.3:** cada item do histórico exibe ao menos data, situação e acesso ao respectivo registro/laudo quando existente.

### HU-06 — Acompanhar vistoria por link/token

- **CA-06.1:** uma vistoria disponibilizada ao cliente recebe um token de acesso único.
- **CA-06.2:** o cliente acessa o acompanhamento pelo link/token sem entrar na área administrativa.
- **CA-06.3:** token inexistente ou inválido não exibe dados da vistoria.
- **CA-06.4:** a tela apresenta o status atual e o laudo quando ele estiver disponível.

### HU-07 — Gerar laudo simplificado

- **CA-07.1:** uma vistoria finalizada pode gerar um laudo.
- **CA-07.2:** o laudo reúne os principais dados da vistoria, incluindo veículo, data, avarias e observações.
- **CA-07.3:** o laudo pode ser visualizado e preparado para PDF/impressão.
- **CA-07.4:** o laudo fica associado à vistoria que o originou.

## 4. Regras de negócio

- **RN-01:** a placa do veículo é única no cadastro.
- **RN-02:** uma vistoria pertence a exatamente um veículo.
- **RN-03:** uma vistoria aceita no máximo 4 fotos e cada foto possui limite de 3 MB.
- **RN-04:** apenas vistoria finalizada pode gerar laudo.
- **RN-05:** a consulta externa do cliente usa link/token; a placa é usada para consulta interna de histórico.

## 5. Restrições e qualidade

- **RQ-01:** o MVP não deve armazenar dados pessoais sensíveis.
- **RQ-02:** segredos e configurações locais não devem ser versionados no repositório.
- **RQ-03:** alterações integradas à `main` devem passar por revisão conforme `CONTRIBUTING.md`.

## 6. Rastreabilidade

| Necessidade/Origem | Requisitos derivados |
|---|---|
| N1 | HU-03 |
| N2 | HU-04 |
| N3 | HU-06 |
| N4 | HU-02 |
| N5 | HU-05 |
| Escopo/MVP | HU-01, HU-07 |
| R2 | CA-04.2, CA-04.3, RN-03 |

## 7. Histórico de revisão


## 8. Dependências técnicas para a implementação inicial (proposta)

- HU-03 depende de HU-01: toda vistoria pertence a um veículo previamente cadastrado.
- HU-04 depende de HU-03: uma foto só pode existir vinculada a uma vistoria.
- HU-05 depende de HU-01 e HU-03: o histórico por placa reúne vistorias existentes.
- HU-06 depende de HU-03: o token permite consultar uma vistoria existente.
- HU-07 depende de HU-03 finalizada: só uma vistoria concluída gera laudo (RN-04).
- HU-02 se conecta a HU-03 por `agendamento_id`, quando o atendimento se originar de agendamento.

O detalhamento das rotas, dos campos e das validações do módulo de vistoria está em `contrato/vistorias.md`. Esta seção explicita dependências técnicas sem alterar as prioridades Must/Should já definidas. Estimativas em pontos são decididas em equipe, não individualmente.


- 2026-09-16: primeira versão

## 9. Acompanhamento da implementação

**Data de referência:** 03/12/2026; código selecionado para apresentação: [`0814edb`](https://github.com/Hemillio/triagio/commit/0814edbf1d63b55bd838f5edc8a40b2a56267b3e).

Esta seção registra a situação técnica das histórias de usuário
e as divergências identificadas entre os requisitos originais
e a implementação atual.

Os critérios de aceitação e as prioridades Must/Should
permanecem inalterados.

### 9.1 Situação das histórias de usuário

| História | Situação técnica | Evidências principais |
|---|---|---|
| HU-01 | Implementada | PRs #6, #7 e #9; testes de cadastro |
| HU-02 | Parcialmente atendida | PR #8; antiga Issue #19 (excluída) |
| HU-03 | Implementada | PR #10; testes de vistoria |
| HU-04 | Implementada, com ressalva de unidade de tamanho | PR #14; testes de fotografias |
| HU-05 | Implementada | PR #13; testes de histórico |
| HU-06 | Implementada para demonstração local, com limitações de segurança | PR #11; Issue #17 |
| HU-07 | Implementada | PR #12; testes de laudo |

### 9.2 Divergências e limitações conhecidas

| Critério | Situação observada | Encaminhamento |
|---|---|---|
| CA-02.3 | O sistema permite agendamentos simultâneos sem controle automático de capacidade ou incompatibilidade. | Não atendido; controle de capacidade fora do escopo desta entrega (antiga Issue #19). |
| CA-02.4 | Não há mecanismo de indisponibilidade baseado na capacidade da oficina. | Não atendido; melhoria futura juntamente com o controle de capacidade. |
| CA-04.3 e RN-03 | O requisito utiliza 3 MB; a implementação limita cada arquivo a 3 MiB, equivalentes a 3.145.728 bytes. | Confirmar a unidade pretendida com a equipe antes de alterar o requisito ou o código. |
| CA-06.2 | O acompanhamento utiliza token, mas a interface ainda apresenta o menu da área interna. | Limitação reconhecida na revisão da [Issue #17](https://github.com/Hemillio/triagio/issues/17); uso exclusivamente local. |
| HU-06 | O acompanhamento foi validado localmente; o acesso remoto em ambiente publicado não foi validado. | Manter a restrição de demonstração local até que existam proteções adequadas. |

### 9.3 Restrições de segurança

A versão acadêmica atual deve ser utilizada exclusivamente
em ambiente local, com dados fictícios.

A área interna ainda não possui autenticação e os formulários
não possuem proteção CSRF. Os tokens de acompanhamento
não possuem mecanismos de expiração ou revogação.

Essas limitações estão documentadas no [README.md](README.md)
e no [CD.md](CD.md).

A revisão de segurança foi registrada pela responsável na
[Issue #17](https://github.com/Hemillio/triagio/issues/17),
encerrada em 02/12/2026. Kauane registrou a validação complementar; Hemillio aprovou a revisão via WhatsApp, restrita ao cenário acadêmico local. A aprovação não elimina as limitações de segurança.

### 9.4 Evidências de verificação

- [Relatório de validação funcional do CD](docs/validacao-cd/VALIDACAO_CD.md).
- [Testes automatizados](tests/).
- [Execuções do GitHub Actions](https://github.com/Hemillio/triagio/actions).
- [Histórico das iterações](ITERACOES.md).
- [Registro da priorização do backlog](BACKLOG.md).
- [Validação final do CI/CD](docs/validacao-final/ENTREGA_CICD.md) e [demonstração](docs/validacao-final/DEMONSTRACAO.md).

Os 13 grupos de testes funcionais aprovados no relatório
de validação não representam uma auditoria integral de
segurança nem comprovam automaticamente o atendimento
de todos os critérios de aceitação.

### 9.5 Registro das decisões de escopo

As antigas issues #19 (capacidade da agenda), #20 (entrega do veículo) e #21 (melhorias restantes de interface) foram excluídas do GitHub. Hemillio confirmou via WhatsApp que essas evoluções ficam fora do escopo da entrega acadêmica atual. O controle de capacidade e a entrega do veículo não foram implementados. A aprovação do escopo não equivale ao atendimento integral dos critérios de aceitação; em particular, CA-02.3 e CA-02.4 continuam não atendidos. A divergência MB/MiB permanece registrada, sem mudança da unidade original.

Nenhum requisito original foi removido ou reclassificado
por esta atualização documental.
