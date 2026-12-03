# Iterações — Triagio

> **Registro de planejamento, execução e acompanhamento**\
> **Disciplina:** Engenharia de Software — UFT\
> **Equipe:** Hemillio, Kauane, Danilo e João\
> **Atualização documental:** 03/12/2026
>
> **Como ler este documento:** a Seção 1 preserva o planejamento inicial proposto; as seções seguintes registram entregas e evidências posteriores. O planejamento inicial não deve ser interpretado como a situação atual. Datas de sprint, pontos de esforço e resultados de avaliações não registrados não foram inventados.

Este arquivo acompanha o planejamento e os resultados das iterações da equipe. O processo geral está descrito em [PROCESSO.md](PROCESSO.md), as histórias em [REQUISITOS.md](REQUISITOS.md), as decisões técnicas em [PROJETO.md](PROJETO.md) e [ARQUITETURA.md](ARQUITETURA.md). A priorização de encerramento está em [BACKLOG.md](BACKLOG.md).

---

## 1. Planejamento inicial — proposta registrada

> **Registro histórico.** Esta seção mantém as intenções do início do projeto, tal como apresentadas no `ITERACOES.md` inicial. Os estados “Não iniciada” e as pendências de estimativa pertencem àquele momento; a execução posterior está documentada na Seção 2.

### 1.1 Objetivo e limites propostos

- **Situação na elaboração:** proposta para discussão e aprovação dos quatro integrantes; o documento original não registrou a data de aprovação da equipe.
- **Meta proposta:** permitir que um atendente localize um veículo cadastrado, registre sua entrada, preencha uma vistoria básica e a finalize; preparar a integração do acompanhamento por token no módulo do João.
- **Duração prevista:** duas semanas, conforme referência do planejamento inicial ao [PROCESSO.md](PROCESSO.md).
- **Início e encerramento efetivos da iteração inicial:** não registrados no planejamento original.
- **Capacidade da equipe:** o documento previa levantar as horas disponíveis de Kauane, Hemillio, Danilo e João; não apresentou uma capacidade medida.

### 1.2 Backlog inicial, dependências e responsáveis

| Item | Prioridade inicial | Responsável | Dependência prevista | Pontos no planejamento inicial |
|---|---|---|---|---|
| HU-01 — Cadastrar cliente e veículo | Must | Kauane | Estrutura Flask/SQLite | A estimar em equipe |
| HU-02 — Agendar recepção | Must | Hemillio | HU-01 | A estimar em equipe |
| HU-03 — Checklist e finalização | Must | Danilo | HU-01 e estrutura do banco | A estimar em equipe |
| HU-04 — Fotos da vistoria | Must | Danilo | HU-03 | A estimar em equipe |
| HU-06 — Acompanhamento por token | Must | João | HU-03 | A estimar em equipe |
| HU-07 — Laudo simplificado | Must | João | HU-03 finalizada | A estimar em equipe |
| HU-05 — Histórico por placa/veículo | Should | Kauane | HU-01 e HU-03 | A estimar em equipe |

**Método de estimativa proposto originalmente:** cada integrante estimaria as histórias em escala 1, 2, 3, 5, 8 e 13. Divergências seriam discutidas até chegar a uma estimativa consensual. **Não há estimativas finais comprovadas nesse registro**; por isso, não são atribuídos pontos retroativamente.

**Recorte de iteração proposto:** selecionar histórias cuja soma de esforço coubesse na capacidade disponível, sem declarar que todas seriam entregues em uma única iteração antes da estimativa.

### 1.3 Plano técnico e integração propostos

1. Hemillio entregaria a fábrica Flask, a configuração de banco de dados, as migrações e a base HTML.
2. Kauane entregaria o modelo de veículo; Hemillio entregaria a tabela de agendamentos, se a vistoria estivesse ligada à agenda.
3. Danilo integraria modelos de vistoria, checklist, finalização e fotografias em commits menores.
4. João integraria a consulta por token e a geração de laudo após estabilização da vistoria.
5. Cada integrante testaria seus critérios de aceitação; outra pessoa revisaria o Pull Request.

### 1.4 Quadro de acompanhamento — situação inicial (histórico)

| Item | Situação na elaboração do plano | Responsável | Evidência prevista |
|---|---|---|---|
| HU-01 | Não iniciada | Kauane | Issue e PR a registrar |
| HU-02 | Não iniciada | Hemillio | Issue e PR a registrar |
| HU-03 | Não iniciada | Danilo | Issue e PR a registrar |
| HU-04 | Não iniciada | Danilo | Issue e PR a registrar |
| HU-06 | Não iniciada | João | Issue e PR a registrar |
| HU-07 | Não iniciada | João | Issue e PR a registrar |
| HU-05 | Não iniciada | Kauane | Issue e PR a registrar |

As colunas previstas para acompanhamento eram backlog, em andamento, em revisão, bloqueada e concluída. O grupo posteriormente organizou um quadro Kanban no GitHub Projects (Seção 3).

### 1.5 Definição de pronto proposta

Segundo as regras de [PROCESSO.md](PROCESSO.md) e [CONTRIBUTING.md](CONTRIBUTING.md), uma entrega seria considerada pronta após atender aos critérios de aceitação, passar por revisão de outra pessoa, ter o PR integrado à `main` e manter a documentação pertinente atualizada. Sempre que possível, deveria incluir teste executável e demonstração do fluxo.

### 1.6 Roteiro inicial para demonstração (histórico)

Os itens abaixo eram **verificações planejadas**, não registros de que cada demonstração ocorreu nessa época:

- [ ] Utilizar base com dados fictícios, sem fotos ou placas reais identificáveis.
- [ ] Demonstrar cadastro de veículo e associação ao cliente.
- [ ] Demonstrar agendamento, quando integrado.
- [ ] Criar vistoria, registrar avaria, combustível e pertences, e salvar.
- [ ] Anexar foto de demonstração e verificar restrições de upload previstas nos critérios.
- [ ] Finalizar vistoria e conferir data/hora e bloqueio de alterações.
- [ ] Abrir o portal por token, caso HU-06 faça parte do recorte.
- [ ] Abrir o laudo, caso HU-07 faça parte do recorte.
- [ ] Verificar a execução do projeto a partir de uma `main` atualizada e com dependências instaladas.

### 1.7 Fechamento e retrospectiva previstos inicialmente

O arquivo inicial deixava por preencher: histórias planejadas e concluídas, pontos concluídos (velocidade observada), demonstração e comentários, pontos positivos, dificuldades e mudanças para a próxima iteração. As informações comprovadas posteriormente são registradas a seguir; o que depende de avaliação/reunião real continua identificado como pendente.

---

## 2. Execução — situação das histórias de usuário

> Consolidação baseada no histórico de PRs, relatórios e confirmações disponíveis em 03/12/2026, tomando o commit [`0814edb`](https://github.com/Hemillio/triagio/commit/0814edbf1d63b55bd838f5edc8a40b2a56267b3e) como versão de código selecionada para apresentação. Implementação técnica não implica aprovação integral dos requisitos nem avaliação formal pelo professor.

| História | Responsável principal | Situação técnica | Evidências no GitHub |
|---|---|---|---|
| HU-01 — Cadastro de clientes e veículos | Kauane | Implementada | [PR #6](https://github.com/Hemillio/triagio/pull/6), [#7](https://github.com/Hemillio/triagio/pull/7), [#9](https://github.com/Hemillio/triagio/pull/9) |
| HU-02 — Agendamento de recepção | Hemillio | Implementação básica; critérios de conflito/capacidade pendentes | [PR #8](https://github.com/Hemillio/triagio/pull/8), antiga Issue #19 (excluída; fora do escopo atual) |
| HU-03 — Checklist e finalização da vistoria | Danilo | Implementada | [PR #10](https://github.com/Hemillio/triagio/pull/10) |
| HU-04 — Fotografias da vistoria | Danilo | Implementada | [PR #14](https://github.com/Hemillio/triagio/pull/14) |
| HU-05 — Histórico de vistorias | Kauane | Implementada | [PR #13](https://github.com/Hemillio/triagio/pull/13) |
| HU-06 — Acompanhamento por token | João | Implementada localmente; limitações de segurança e acesso externo | [PR #11](https://github.com/Hemillio/triagio/pull/11) |
| HU-07 — Laudo em PDF | João | Implementada | [PR #12](https://github.com/Hemillio/triagio/pull/12) |

As evidências de execução funcional e os limites da cobertura são apresentados na Seção 2.3 e em [REQUISITOS.md](REQUISITOS.md).

### 2.1 Entregas complementares

| Trabalho | Evidências |
|---|---|
| Planejamento e contratos iniciais | [PR #1](https://github.com/Hemillio/triagio/pull/1), [#2](https://github.com/Hemillio/triagio/pull/2), [#3](https://github.com/Hemillio/triagio/pull/3), [#5](https://github.com/Hemillio/triagio/pull/5) |
| Estrutura Flask e banco compartilhado | [PR #4](https://github.com/Hemillio/triagio/pull/4) |
| Correções de cadastro | [PR #9](https://github.com/Hemillio/triagio/pull/9), [commit 653edc5](https://github.com/Hemillio/triagio/commit/653edc56f5d7cad46fe2777bfba38e00554871c2) |
| Interface, navegação e datas | [PR #15](https://github.com/Hemillio/triagio/pull/15), [commit 19b7932](https://github.com/Hemillio/triagio/commit/19b7932) |
| Integração contínua | [PR #16](https://github.com/Hemillio/triagio/pull/16) |
| Atualização do guia e documentação de execução | [PR #23](https://github.com/Hemillio/triagio/pull/23), [#24](https://github.com/Hemillio/triagio/pull/24) |
| Empacotamento e validação segura do CD | [PR #25](https://github.com/Hemillio/triagio/pull/25), [#26](https://github.com/Hemillio/triagio/pull/26); [Issue #22](https://github.com/Hemillio/triagio/issues/22) encerrada |
| Validação funcional e relatório | [PR #28](https://github.com/Hemillio/triagio/pull/28), integrado em 01/12 |
| Atualização da action de configuração do Python | [PR #29](https://github.com/Hemillio/triagio/pull/29), revisado por Danilo e integrado em 02/12 |
| Documentação técnica da implementação | [PR #30](https://github.com/Hemillio/triagio/pull/30), aprovado por Hemillio e integrado em 02/12 |
| Backlog, iterações e requisitos | [PR #31](https://github.com/Hemillio/triagio/pull/31), aprovado por Kauane e integrado em 02/12 |
| Validação final do CI/CD | [PR #32](https://github.com/Hemillio/triagio/pull/32), aprovado por Kauane e Hemillio e integrado em 02/12 |
| Relatório de demonstração e simplificação visual | Commit [`0814edb`](https://github.com/Hemillio/triagio/commit/0814edbf1d63b55bd838f5edc8a40b2a56267b3e) diretamente na `main`; CI/CD aprovada |

O PR #27 foi fechado sem merge e não é contabilizado como contribuição integrada. O histórico de PRs não permite inferir automaticamente a data de conclusão de cada história inteira.

### 2.2 Testes, integração e entrega contínua

- A suíte automatizada contém 33 testes mapeados, abrangendo aplicação, cadastros, agenda, histórico, vistorias e portal.
- O workflow [testes.yml](.github/workflows/testes.yml) executa `python -m pytest -q` em PRs destinados à `main` e em pushes nessa branch.
- A entrega contínua foi implementada: após sucesso dos testes em push para `main`, o job de pacote monta o ZIP de arquivos permitidos do mesmo commit, extrai-o em ambiente limpo, instala as dependências, aplica migrações e verifica a rota inicial com o servidor restrito a `127.0.0.1`, sem debug.
- O Artifact é publicado somente após a validação e tem retenção de sete dias. A inicialização no computador da demonstração continua manual. Não há implantação pública automática.
- A atualização do `actions/setup-python` para `v7.1.0` preservou a versão do Python 3.14 e as condições do pipeline; o PR #29 passou pela CI e pela revisão de outro integrante.

| Evidência | Resultado |
|---|---|
| [Execução 46697504594 — commit 653edc5](https://github.com/Hemillio/triagio/actions/runs/46697504594) | CI e pacote aprovados; 33 testes registrados no relatório de validação |
| [Execução 46957563351 — commit 43b3e8b](https://github.com/Hemillio/triagio/actions/runs/46957563351) | Jobs de testes e validação do pacote concluídos com sucesso; Artifact publicado |

A execução [47022055003](https://github.com/Hemillio/triagio/actions/runs/47022055003) da versão escolhida [`0814edb`](https://github.com/Hemillio/triagio/commit/0814edbf1d63b55bd838f5edc8a40b2a56267b3e) registrou 33 testes aprovados em 2,22 s, sucesso do job de validação e publicação do Artifact `triagio-0814edbf1d63b55bd838f5edc8a40b2a56267b3e`. A expiração informada é 09/12/2026 às 23h44 (horário de Palmas). Hemillio confirmou a seleção dessa versão de código. Ver [CD.md](CD.md) e [ENTREGA_CICD.md](docs/validacao-final/ENTREGA_CICD.md).

### 2.3 Validação funcional do pacote

Em 01/12/2026, Danilo executou uma validação independente em Fedora 44, Python 3.14.10, com SQLite e dados fictícios, usando o pacote referente ao commit `653edc5`.

| Indicador do roteiro executado | Resultado |
|---|---:|
| Grupos de testes funcionais aprovados | 13 |
| Grupos reprovados | 0 |
| Grupos pendentes no roteiro | 0 |
| Cenários discriminados (incluindo subtestes) | 18 |
| Evidências publicadas | 26 |

Foram verificados cadastro, vistoria, checklist, restrições de fotografias, finalização e bloqueios posteriores, integração com histórico, portal por token, laudo e agenda. O [relatório integrado pelo PR #28](docs/validacao-cd/VALIDACAO_CD.md) contém os resultados observados, o ambiente, a identificação do pacote e as evidências.

O relatório não comprova uma auditoria integral de segurança, todos os limites de fronteira, concorrência ou a validação individual de todos os integrantes. O ensaio posterior de um Artifact em Windows foi confirmado por Hemillio via WhatsApp. O relatório atualizado de Hemillio identifica o Artifact ensaiado como correspondente ao commit 0814edb; ver [DEMONSTRACAO.md](docs/validacao-final/DEMONSTRACAO.md).

### 2.4 Revisão de segurança e privacidade

Kauane registrou na [Issue #17](https://github.com/Hemillio/triagio/issues/17#issuecomment-7149813626), em 24/11/2026 às 22h39 (horário de Palmas), que analisou as condições de segurança e considerou desnecessárias proteções adicionais para o cenário acadêmico local com dados fictícios. Solicitou validação de Hemillio para encerrar a issue.

O README e o CD documentam a ausência de login interno e de CSRF; o README também informa a inexistência de expiração e revogação de tokens. A validação posterior identificou a presença do menu administrativo no portal. Em 02/12, a issue foi encerrada pela Kauane; a [validação complementar](https://github.com/Hemillio/triagio/issues/17#issuecomment-7362436460) registrou 10 testes aprovados em 2,72 s e verificações de cadastro e histórico, recomendando manter o menu no escopo local. Hemillio confirmou e aprovou a revisão via WhatsApp. Na consulta de consolidação, a aprovação ainda não constava como comentário dele na issue. Não se deve interpretar a revisão como certificação de segurança ou autorização para implantação pública.

---

## 3. Quadro Kanban do grupo

**Ferramenta:** GitHub Projects.\
**Quadro:** [Triagio — Quadro de Tarefas](https://github.com/users/Hemillio/projects/1).

| Coluna | Significado |
|---|---|
| Backlog | Trabalho ainda não iniciado; pode conter melhorias futuras |
| Ready | Atividade definida e pronta para iniciar |
| In progress | Trabalho em execução |
| In review | Trabalho aguardando revisão ou aprovação |
| Done | Atividade concluída |

### 3.1 Responsabilidades por módulo

| Integrante | Área principal |
|---|---|
| Hemillio | Arquitetura, estrutura Flask, agendamentos, interface e preparação da demonstração |
| Kauane | Clientes, veículos, histórico e revisão de segurança e privacidade |
| Danilo | Checklist, finalização, fotografias, documentação da implementação e priorização do backlog |
| João | Portal, laudos e manutenção do CI/CD |

A divisão de responsabilidades é complementada por revisão cruzada. Conforme [PROCESSO.md](PROCESSO.md), a priorização do backlog é atribuída a Danilo e a revisão deve ser feita por outro integrante.

### 3.2 Registro da priorização de encerramento

Na visualização [Priority board](https://github.com/users/Hemillio/projects/1/views/2), em 02/12/2026 às 16h05 (horário de Palmas), estavam visíveis os seguintes cartões ativos:

| Item | Prioridade | Status observado |
|---|---|---|
| Issue #17 | P0 | In progress |
| Issue #18 | P0 | In review |
| PR #30, vinculado à Issue #18 | P0 | In review |
| Issue #19 | P1 | Backlog |
| Issue #20 | P2 | Backlog |

Também havia 18 cartões em Done, sem prioridade definida. A Issue #21 não aparecia no quadro observado. A contagem de 23 cartões é histórica e não equivale a 23 histórias de usuário. O merge do PR #29 ocorreu posteriormente à captura.

As justificativas, responsáveis e decisões de escopo estão em [BACKLOG.md](BACKLOG.md). Hemillio confirmou via WhatsApp que as funcionalidades restantes das antigas issues #19, #20 e #21 ficam fora do escopo atual. Os três registros foram excluídos do GitHub (HTTP 410), não concluídos por implementação. As issues #17, #18 e #22 estão fechadas. Nenhum PR ou issue estava aberto na consulta anterior a esta consolidação; o estado final do quadro Projects ainda precisa ser conferido. Os critérios originais permanecem válidos.

---

## 4. Registro do Review Parcial (encontro 9)

A versão anterior deste documento registrava que não teria ocorrido uma sessão formal de Review Parcial do Triagio. A presente atualização não dispõe de ata, data, registro de avaliação ou manifestação do professor que permita confirmar a natureza da atividade realizada ou corrigir essa informação de modo conclusivo.

A equipe deverá confirmar se houve apresentação parcial do projeto, reunião interna ou review formal solicitado na disciplina e registrar o que efetivamente ocorreu. Não são atribuídos comentários, notas ou solicitações ao professor sem evidência. Eventuais correções técnicas continuam vinculadas aos PRs correspondentes.

---

## 5. Histórico de entregas e separação em iterações

### 5.1 O que o histórico comprova

Os Pull Requests, commits e registros do GitHub Actions documentam o trabalho entregue e as datas de integração. Os períodos abaixo são agrupamentos retrospectivos das evidências, e não sprints formalmente planejadas, salvo quando houver confirmação específica da equipe. Datas de integração são apresentadas no horário de Palmas (UTC−3).

| Período de referência | Entregas observadas | Evidência |
|---|---|---|
| 28 a 30/10/2026 | Contratos, estrutura e integração dos quatro módulos | PRs #1 a #14 |
| 05 a 10/11/2026 | Recorte de duas entregas usado no Burndown; merges de interface e CI em 10/11 | PRs #15 e #16, Seção 6 |
| 17 a 24/11/2026 | Atualização de documentação e integração do CD seguro | PRs #23, #24, #25 e #26 |
| 01/12/2026 | Correções de cadastro e datas; validação funcional local, relatório integrado e Issue #22 encerrada | Commits 19b7932 e 653edc5; PR #28; Issue #22 |
| 02/12/2026 | Priorização, documentação técnica e de gestão, atualização da CI, revisão de segurança, validações complementares e simplificação da interface | PRs #29–#32; Issue #17; commit [`0814edb`](https://github.com/Hemillio/triagio/commit/0814edbf1d63b55bd838f5edc8a40b2a56267b3e) (datas locais de Palmas) |
| 03/12/2026 | Consolidação das evidências e registro das confirmações de escopo e demonstração | [BACKLOG.md](BACKLOG.md), [DEMONSTRACAO.md](docs/validacao-final/DEMONSTRACAO.md), [ENTREGA_CICD.md](docs/validacao-final/ENTREGA_CICD.md) |

### 5.2 Limites do registro de iterações

O processo prevê iterações de duas semanas, mas o repositório não comprova a capacidade planejada, as estimativas consensuais e todos os limites efetivos de cada sprint. A equipe deve registrar essas informações quando confirmadas. Não se calculam velocidade em pontos ou percentual de conclusão de sprint sem dados de escopo e estimativa.

O recorte de 05 a 10/11 já utilizado no Burndown foi preservado. Não se deve apresentar esse recorte como a última iteração de todo o semestre, pois houve trabalho posterior.

---

## 6. Burndown Chart — acompanhamento histórico e encerramento

O gráfico anteriormente incluído pela equipe utiliza a quantidade de entregas restantes, não pontos de história. Ele representa dois PRs integrados em 10/11: [#15 — Interface](https://github.com/Hemillio/triagio/pull/15) e [#16 — CI](https://github.com/Hemillio/triagio/pull/16).

### 6.1 Critério e limites

A linha ideal representa a distribuição linear de duas entregas durante o recorte. A linha observada considera a conclusão pelo merge de cada PR, ao final do dia. As datas de merge são verificáveis. O escopo comprometido no início e a inexistência de alterações de escopo durante esse período não foram confirmados por um registro independente de planejamento.

### 6.2 Tabela de apuração preservada

| Data | Trabalho restante ideal | Trabalho restante observado | Entregas concluídas no dia |
|---|---:|---:|---:|
| 05/11/2026 | 2,0 | 2 | 0 |
| 06/11/2026 | 1,6 | 2 | 0 |
| 07/11/2026 | 1,2 | 2 | 0 |
| 08/11/2026 | 0,8 | 2 | 0 |
| 09/11/2026 | 0,4 | 2 | 0 |
| 10/11/2026 | 0,0 | 0 | 2 |

No último dia, o PR #15 foi integrado às 16h00 e o PR #16 às 20h01, no horário de Palmas.

### 6.3 Gráfico

```mermaid
xychart-beta
    title "Burndown - Recorte de 05 a 10/11/2026"
    x-axis "Dias" ["05/11", "06/11", "07/11", "08/11", "09/11", "10/11"]
    y-axis "Entregas restantes" 0 --> 2
    line [2, 1.6, 1.2, 0.8, 0.4, 0]
    line [2, 2, 2, 2, 2, 0]
```

A primeira série é a ideal; a segunda é a observada. A observada mantém duas entregas pendentes até o último dia, quando ambas foram integradas. O gráfico preserva os dados do registro anterior; não mede o trabalho parcial dentro de cada PR. A tabela continua sendo a referência caso a renderização Mermaid não esteja disponível.

### 6.4 Burndown complementar — PRs integrados e commits (19/11 a 03/12/2026)

Para representar um conjunto mais amplo do trabalho realizado perto do encerramento, este acompanhamento utiliza o histórico de **Pull Requests integrados à `main`** entre **19/11/2026 e 03/12/2026**, considerando as datas locais de Palmas (UTC−3). O recorte de 05 a 10/11 permanece preservado nas seções 6.1–6.3.

**Resultado do intervalo:** foram integrados **10 PRs** (#24, #25, #26, #28, #29, #30, #31, #32, #33 e #34), além de constarem **29 commits** no histórico da `main` nesse período, **incluindo os commits de merge**. O PR #27 foi fechado sem merge e não é contabilizado como entrega integrada.

Este burndown é uma **reconstrução retrospectiva**: os dez PRs foram selecionados por terem sido integrados no intervalo, e não porque existia um compromisso formal de entregá-los todos já em 19/11. A linha ideal é apenas uma comparação linear hipotética. Não se deve interpretar o gráfico como medição de horas trabalhadas ou de produtividade individual.

#### 6.4.1 Burndown — PRs restantes

- **Unidade:** número de PRs do conjunto de dez que ainda não tinham sido integrados ao fim de cada dia.
- **Linha ideal (primeira):** redução linear hipotética de 10 a 0 entre 19/11 e 03/12, calculada como `10 × (1 − d/14)`, em que `d` é o número de dias transcorridos desde 19/11.
- **Linha observada (segunda):** saldo real após cada merge; não reduz por commits isolados nem por PR fechado sem integração.
- O eixo horizontal apresenta os **15 dias de 19/11 a 03/12**: os rótulos 19–30 são de novembro e 01–03 são de dezembro. Todos os dias estão representados nas duas séries.

```mermaid
xychart-beta
    title "Burndown de PRs integrados - 19/11 a 03/12"
    x-axis "Dia (nov/dez)" ["19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "01", "02", "03"]
    y-axis "PRs restantes" 0 --> 10
    line [10, 9.29, 8.57, 7.86, 7.14, 6.43, 5.71, 5, 4.29, 3.57, 2.86, 2.14, 1.43, 0.71, 0]
    line [10, 10, 10, 10, 8, 7, 7, 7, 7, 7, 7, 7, 6, 2, 0]
```

#### 6.4.2 Registro diário: merges e commits

| Data (Palmas) | PRs integrados no dia | PRs ainda não integrados | Commits na `main` no dia* |
|---|---|---:|---:|
| 19/11 | — | 10 | 0 |
| 20/11 | — | 10 | 0 |
| 21/11 | — | 10 | 0 |
| 22/11 | — | 10 | 0 |
| 23/11 | #24 e #25 | 8 | 5 |
| 24/11 | #26 | 7 | 5 |
| 25/11 | — | 7 | 0 |
| 26/11 | — | 7 | 0 |
| 27/11 | — | 7 | 0 |
| 28/11 | — | 7 | 0 |
| 29/11 | — | 7 | 0 |
| 30/11 | — | 7 | 0 |
| 01/12 | #28 | 6 | 5 |
| 02/12 | #29, #30, #31 e #32 | 2 | 8 |
| 03/12 | #33 e #34 | 0 | 6 |
| **Total** | **10 PRs integrados** | **0** | **29 commits** |

*A contagem considera os commits alcançáveis na `main` cujo registro de data cai no dia local indicado, **incluindo merges**. Não deve ser somada à quantidade de PRs para obter um suposto total de tarefas, pois ambos podem representar o mesmo trabalho. Essas datas não medem necessariamente quando cada alteração foi escrita ou o esforço gasto. O gráfico tampouco inclui trabalho não integrado à `main` no recorte.*

#### 6.4.3 Atividade de commits no mesmo período

Este segundo gráfico complementa o burndown: mostra em quais dias houve integração de commits no histórico da `main` no intervalo analisado. **Não é outro burndown**, porque mostra atividade diária, e não trabalho restante.

```mermaid
xychart-beta
    title "Commits no historico da main - 19/11 a 03/12"
    x-axis "Dia (nov/dez)" ["19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "01", "02", "03"]
    y-axis "Commits no dia" 0 --> 8
    bar [0, 0, 0, 0, 5, 5, 0, 0, 0, 0, 0, 0, 5, 8, 6]
```

**Interpretação:** os PRs foram integrados principalmente em 23–24/11 e 01–03/12, com maior concentração no fechamento do período. Dias com zero commits na `main` não comprovam ausência de desenvolvimento: o trabalho pode ter ocorrido em branches, revisão, testes, documentação ou preparação de entregas antes do merge. **O conjunto histórico das três issues de encerramento (#17, #18 e #22) é diferente do conjunto de PRs aqui representado**; seu fechamento é tratado nas seções de segurança, CD e checklist, e não somado ao burndown.

**Fontes:** [PRs integrados](https://github.com/Hemillio/triagio/pulls?q=is%3Apr+is%3Amerged) e [histórico de commits da `main`](https://github.com/Hemillio/triagio/commits/main/), consultados para o recorte local de 19/11 a 03/12/2026.

### 6.5 Comparação com o cronograma documentado do CD

O [CD.md](CD.md) registra o planejamento de 24 a 26/11, com a meta de integrar o PR revisado e conferir CI, CD, Artifact e demonstração local até **26/11/2026 às 15h**. Esse prazo documentado refere-se ao CD, não às três issues em conjunto.

| Marco | Planejamento registrado | Evidência observada |
|---|---|---|
| Configurar gate da CI e pacote seguro | 24/11 | [PR #26](https://github.com/Hemillio/triagio/pull/26) integrado em 24/11 às 23h02 (Palmas) |
| Revisar e integrar PR do CD | Até 26/11 às 15h | PR #26 integrado antes do prazo |
| Conferir pacote e fluxo funcional | Até 26/11 às 15h | Validação independente de Danilo registrada em 01/12 e integrada no [PR #28](https://github.com/Hemillio/triagio/pull/28); Issue #22 encerrada em 01/12 |
| Ensaio local no computador principal | Até 26/11 às 15h | Ensaio inicial no repositório em 02/12 e ensaio do Artifact definitivo em 03/12, conforme [DEMONSTRACAO.md](docs/validacao-final/DEMONSTRACAO.md) |

O pipeline seguro foi integrado antes da meta de 26/11. As evidências identificadas de validação funcional independente e ensaio definitivo do pacote são posteriores à meta. Não se conclui que nenhum teste anterior tenha ocorrido: o histórico disponível não comprova todas as execuções. A data de fechamento da Issue #22 não equivale à data do merge da implementação do CD.

### 6.6 Mudanças de escopo

As antigas issues #19 (controle de capacidade), #20 (entrega do veículo) e #21 (melhorias restantes de interface) foram excluídas do GitHub. Conforme confirmação de Hemillio via WhatsApp, essas evoluções ficaram fora do escopo acadêmico atual. A decisão está registrada em [BACKLOG.md](BACKLOG.md) e [REQUISITOS.md](REQUISITOS.md).

Como o histórico completo dessas issues não está disponível, sua exclusão não é contada como entrega integrada no burndown de PRs da seção 6.4. Não se atribuem datas de retirada não comprovadas, nem se contabiliza a exclusão como implementação concluída. Os critérios CA-02.3 e CA-02.4 continuam não atendidos; os requisitos originais são preservados.

### 6.7 Análise dos resultados e limites do acompanhamento

- No recorte original (05 a 10/11), os dois PRs acompanhados foram integrados no último dia; esse gráfico foi preservado como registro histórico.
- No recorte complementar (19/11 a 03/12), **10 PRs** foram integrados, além de constarem **29 commits**, incluindo merges, no histórico da `main`. O saldo observado do conjunto de PRs chegou a zero em 03/12.
- Houve merges em 23 e 24/11 e posteriormente entre 01 e 03/12. A concentração de integrações no fim **não significa ausência de trabalho nos demais dias**; commits integrados e datas de merge não equivalem à duração do esforço.
- O acompanhamento dos dez PRs não substitui o registro das issues #17, #18 e #22. As três foram formalmente fechadas em 01–02/12, mas seu fechamento não deve ser somado aos PRs como se fossem outras entregas independentes.
- O PR #27 foi fechado sem merge e não integra a contagem. As antigas issues #19, #20 e #21 foram retiradas do escopo atual, **sem contabilizar sua exclusão como trabalho implementado**.
- Os gráficos não medem produtividade individual, horas trabalhadas, velocidade em pontos de história ou cumprimento integral de todos os critérios de aceitação. Não há registro suficiente de escopo e estimativas previamente acordados para reconstruir um burndown formal de toda a sprint.

Para próximas iterações, recomenda-se registrar antes do início o conjunto de tarefas comprometidas, a data-limite, a unidade de medida e as estimativas consensuais, atualizando o saldo diariamente e documentando adições, retiradas e mudanças de prazo. Esta recomendação não equivale a uma ata de retrospectiva efetivamente realizada pela equipe.

---

## 7. Retrospectiva e próximos passos

### 7.1 Aspectos observáveis nas evidências

- A divisão modular permitiu integrar clientes, agendamentos, vistorias e portal por PRs.
- Testes automatizados e entrega contínua passaram a fazer parte do processo de integração.
- A validação independente do pacote demonstrou o funcionamento dos cenários selecionados em outro ambiente.
- O quadro de tarefas passou a registrar prioridades para o trabalho de encerramento.

### 7.2 Dificuldades e oportunidades de melhoria

- A documentação de acompanhamento não foi atualizada continuamente em todos os momentos do projeto.
- O planejamento de sprints e as estimativas não foram registrados de forma suficiente para calcular velocidade histórica.
- A data prevista no plano de CD para a entrega integrada e a execução do roteiro não deve ser confundida com as datas observadas: a validação individual registrada ocorreu em 01/12.
- A interface do portal, o controle de capacidade da agenda e as limitações de segurança precisam ser considerados conforme os requisitos e a decisão de escopo.

Estas são observações fundamentadas nos registros, não uma ata de retrospectiva efetivamente realizada pelos quatro integrantes. A discussão coletiva e suas decisões devem ser registradas separadamente quando confirmadas.

### 7.3 Checklist de encerramento

| Atividade | Situação na data de referência |
|---|---|
| Implementar CI/CD e encerrar Issue #22 | Concluída |
| Validar o pacote no roteiro individual de Danilo e integrar evidências | Concluída — PR #28 |
| Revisar e integrar a atualização do setup-python | Concluída — PR #29; pipeline posterior aprovado |
| Registrar revisão de segurança | Issue #17 fechada; análise e complementação registradas; aprovada por Hemillio via WhatsApp |
| Documentar implementação | Concluída — PR #30 aprovado e integrado; Issue #18 encerrada |
| Priorizar backlog | Formalizado no PR #31; escopo confirmado por Hemillio via WhatsApp |
| Confirmar validação individual de clientes e histórico | Confirmada no comentário da Kauane na Issue #17; 10 testes aprovados |
| Selecionar pacote aprovado para apresentação e realizar ensaio | Versão 0814edb escolhida; ensaio de Artifact extraído em Windows confirmado por Hemillio; Artifact 0814edb identificado no relatório atualizado |
| Validar portal, laudo e CD | Concluída conforme relatório do PR #32 e CI/CD da versão escolhida |
| Revisar consolidação documental e conferir Kanban final | A realizar após esta contribuição |
| Confirmar Review Parcial e registrar retrospectiva real | A confirmar pela equipe |

A situação deverá ser atualizada conforme novas evidências forem integradas. Não são atribuídos pontos, notas, prazos novos ou conclusões formais de tarefas sem confirmação.

---

## 8. Evidências e links de consulta

- [Repositório](https://github.com/Hemillio/triagio) e [Pull Requests](https://github.com/Hemillio/triagio/pulls?q=is%3Apr)
- [Quadro Kanban](https://github.com/users/Hemillio/projects/1) e [Priority board](https://github.com/users/Hemillio/projects/1/views/2)
- [GitHub Actions](https://github.com/Hemillio/triagio/actions)
- [PROCESSO.md](PROCESSO.md), [REQUISITOS.md](REQUISITOS.md), [BACKLOG.md](BACKLOG.md) e [CONTRIBUTING.md](CONTRIBUTING.md)
- [CD.md](CD.md), [GUIA_CD_LOCAL.md](GUIA_CD_LOCAL.md) e [VALIDACAO_CD.md](docs/validacao-cd/VALIDACAO_CD.md)
- [Documentação técnica integrada — PR #30](https://github.com/Hemillio/triagio/pull/30)
- [Validação final do CI/CD](docs/validacao-final/ENTREGA_CICD.md) e [demonstração](docs/validacao-final/DEMONSTRACAO.md)

**Nota de integridade documental:** este registro consolida as evidências disponíveis até 03/12/2026, incluindo os relatos de encerramento transmitidos por WhatsApp. Preserva o planejamento inicial e o recorte histórico do Burndown, distingue entregas integradas de pendências e não afirma a realização de reuniões ou avaliações sem comprovação.
