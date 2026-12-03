# Validação final e demonstração — Triagio

**Disciplina:** Engenharia de Software — UFT
**Responsável pelo ensaio em Windows:** Hemillio Oliveira Santos
**Data do ensaio:** 02/12/2026 (horário de Palmas/TO)
**Situação deste documento:** rascunho para revisão da equipe; contém verificações pendentes identificadas de forma explícita.

## 1. Objetivo, escopo e ambiente

Validar o fluxo do MVP em ambiente acadêmico local e registrar os resultados da interface, agenda, vistoria, histórico, portal e laudo, além da geração automatizada do pacote de entrega contínua.

- **Sistema:** Triagio, Flask com Python 3.14, SQLite e templates Jinja/Bootstrap.
- **Ambiente do ensaio:** Windows 11, PyCharm e ambiente virtual `.venv`.
- **Servidor usado:** `http://127.0.0.1:5057`, com `--no-debugger --no-reload --without-threads` e debug desativado.
- **Banco de ensaio:** configuração local `TRIAGIO_DATABASE_URL=sqlite:///triagio-ensaio.db`, separada do banco padrão, com dados fictícios.
- **Commit atual consultado na `main` remota:** [`4783a08bea89ce3e4f2d744e3d2ff7843a78f8af`](https://github.com/Hemillio/triagio/commit/4783a08bea89ce3e4f2d744e3d2ff7843a78f8af).
- **Commit efetivamente usado no ensaio Windows:** `4783a08bea89ce3e4f2d744e3d2ff7843a78f8af`, confirmado no terminal pelo comando `git rev-parse HEAD`; coincide com a referência remota e com o SHA do Artifact listado abaixo.

O teste manual foi feito na cópia local do repositório. **Ele ainda não equivale a um ensaio completo do ZIP final extraído em uma pasta limpa.** Não foi efetuada hospedagem pública.

## 2. Testes automatizados e CD

| Verificação | Esperado | Observado | Situação | Evidência |
| --- | --- | --- | --- | --- |
| Testes específicos da agenda | Testes sem falhas | `5 passed in 2.15s` | Aprovado | Saída do PyCharm no ensaio |
| Suíte completa | Testes sem falhas | `33 passed in 2.71s` | Aprovado | Saída do PyCharm no ensaio |
| GitHub Actions, commit remoto `4783a08` | CI e validação do pacote concluídos | Jobs **Executar testes do Triagio** e **Validar pacote local para demonstracao** com conclusão `success` | Aprovado | [Execução 46998348371](https://github.com/Hemillio/triagio/actions/runs/46998348371) |
| Artifact do commit remoto | ZIP identificado pelo SHA e publicado após validação | `triagio-4783a08bea89ce3e4f2d744e3d2ff7843a78f8af` publicado (37.404 bytes, no registro da API GitHub) | Aprovado quanto à publicação | [Execução 46998348371](https://github.com/Hemillio/triagio/actions/runs/46998348371) |
| Instalação manual do Artifact **deste mesmo commit** em pasta limpa no Windows | Migrações, servidor e fluxo completo executados a partir do ZIP | Não executado/registrado neste ensaio | **Pendente** | A realizar conforme `GUIA_CD_LOCAL.md` |

O Artifact mais recente, no momento da consulta, tinha expiração informada pelo GitHub para 09/12/2026 às 23:52 UTC. A versão final deverá ser identificada novamente se houver novos merges.

**Escopo do CD:** entrega contínua de pacote ZIP validado; **não** implantação automática em servidor público. O ZIP exclui banco local, uploads, laudos, segredos e testes. O arquivo `docs/validacao-final/ENTREGA_CICD.md` documenta verificações complementares feitas por João em outro ambiente/commit; não substitui as verificações Windows deste relatório.

## 3. Interface — I01 a I05

| ID | Resultado esperado | Resultado observado | Situação | Evidência |
| --- | --- | --- | --- | --- |
| **I01 — Início e navegação** | Página e acessos aos módulos funcionam | Páginas inicial, veículos, clientes, agendamentos, vistoria, histórico e portal foram acessadas durante o ensaio; não houve varredura individual de todos os links/botões | **Parcial** | Capturas de navegação e respostas 200 nos logs locais; anexos a selecionar |
| **I02 — Cadastros e agenda** | Formulários e listagem funcionam, horários legíveis | Dois veículos fictícios cadastrados/agendados; agenda exibiu 04/12/2026 15:00 e estado `Agendado`; respostas de criação com redirecionamento; entradas inválidas rejeitadas | **Aprovado no fluxo exercitado** | Captura da agenda com dois veículos; teste A02 |
| **I03 — Vistoria e histórico** | Checklist, fotos, finalização, leitura e histórico | Vistoria #1 criada, checklist salvo, foto anexada (1/4), finalização exibida; tentativa de edição após finalização rejeitada (422); histórico mostra uma vistoria com laudo disponível | **Aprovado no fluxo exercitado** | Capturas da vistoria finalizada, fotografia e histórico; HTTP 422 |
| **I04 — Portal e laudo** | Acompanhamento e PDF abrem; limitação de acesso registrada | Link local gerado; portal mostrou `Laudo disponível`; PDF abriu e incluiu placa/modelo/datas/checklist. A página do cliente mostra menu interno, limitação conhecida | **Aprovado no fluxo local, com ressalva** | Capturas do portal e PDF **com token ocultado** |
| **I05 — Apresentação visual** | Contraste, alinhamento, responsividade e textos revisados | Telas apresentadas em navegador de desktop, sem falha visual impeditiva identificada; avaliação sistemática de responsividade e contraste não registrada | **Parcial** | Revisão visual complementar a realizar |

## 4. Agenda — A01 a A04

| ID | Resultado esperado | Resultado observado | Situação | Evidência |
| --- | --- | --- | --- | --- |
| **A01 — Agendamento válido** | Veículo e status `Agendado`, hora local de Palmas | Dois agendamentos criados; agenda exibiu 04/12/2026 às 15:00; banco registrou `2026-12-04T18:00:00+00:00` (equivalente a 15:00 em Palmas). Horário originalmente digitado no formulário não foi registrado em captura | **Aprovado quanto ao registro e conversão; conferir entrada digitada** | Captura da agenda; consulta ao SQLite |
| **A02 — Entrada inválida** | HTTP 422, sem novo agendamento | POST de veículo inexistente retornou **HTTP 422**; suíte automatizada também cobre rejeição sem persistência. Contagem manual imediatamente após este POST não foi registrada | **Aprovado quanto ao HTTP; confirmar contagem se exigido** | Saída do `curl` no terminal Local (1) |
| **A03 — Horários simultâneos** | Dois veículos distintos no mesmo horário | Veículos fictícios ABC123/Civic e 123QWE/Corolla apareceram em 04/12/2026 15:00, ambos `Agendado` | **Aprovado** | Captura da agenda |
| **A04 — Vínculo e proibição de reutilização** | Vistoria do mesmo veículo com agendamento único; segunda tentativa rejeitada | Vistoria #1 com `(id=1, veiculo_id=1, agendamento_id=1, status='EmPreenchimento')`; reutilização retornou **HTTP 422**; contagem vinculada ao agendamento permaneceu **1** | **Aprovado** | Consultas SQLite e saída do `curl` |

## 5. Ensaio integrado — E01 a E04

| ID | Resultado esperado | Resultado observado | Situação | Evidência |
| --- | --- | --- | --- | --- |
| **E01 — Recepção** | Cliente/veículo, agendamento e abertura de vistoria vinculada | Dois clientes/veículos fictícios usados; dois agendamentos; vistoria #1 do Civic vinculada ao agendamento #1 | **Aprovado** | Agenda e consulta ao banco |
| **E02 — Vistoria** | Combustível, avarias, pertences, observações, fotos, finalização e bloqueio | Combustível `1/2`; avaria `Frente | Arranhão leve no para-choque`; pertence `Triângulo`; observação fictícia; 1 JPG anexado; finalização em 02/12/2026 às 23:12; POST de alteração retornou **HTTP 422** | **Aprovado no fluxo exercitado** | Capturas antes/depois, foto e resposta HTTP; falta evidência manual específica de novo upload após finalização se desejada |
| **E03 — Consulta** | Histórico, portal por token e PDF | Histórico exibiu a vistoria #1 e datas; portal mostrou `Laudo disponível`; PDF A4 abriu com identificação, datas e checklist | **Aprovado no fluxo exercitado** | Capturas do histórico, portal e PDF, sem token exposto |
| **E04 — Evidências** | CI/CD, identificação do pacote e aplicação local; falhas/retestes registrados | Jobs e Artifact do commit remoto atual identificados; aplicação local do repositório e 33 testes verificados | **Parcial** | Falta ensaiar e documentar **o ZIP final** em pasta limpa no Windows |

## 6. Falhas, correções e revalidações

- **Tela de cadastro de veículo:** durante verificações anteriores ocorreu erro HTTP 500 por referência Jinja à rota inexistente `clientes.listar_veiculos`. A referência correta é `clientes.lista_veiculos`. A página voltou a responder 200 no teste de Flask e no navegador após iniciar a instância atualizada; verificar que o commit escolhido para o pacote final mantém essa correção.
- **Porta e instâncias do servidor:** a porta 5056 exibia resposta de uma instância antiga; 5060 gerou `ERR_UNSAFE_PORT` no navegador; a demonstração continuou em `127.0.0.1:5057` com debug desligado.
- **Teste A02 com HTTP 000:** primeira tentativa ocorreu após interromper o Flask com Ctrl+C; ao manter o Flask no Local (2) e executar o `curl` no Local (1), o servidor retornou HTTP 422. Esse erro foi de execução do ensaio, não evidência de falha funcional.

## 7. Limitações, privacidade e segurança

- Exclusivamente acadêmico e local, com dados fictícios. A área interna ainda não exige autenticação nem oferece proteção CSRF; não utilizar em produção ou expor à internet.
- O portal do cliente herda a navegação interna; ocultar o menu por si só não garante autorização. Tokens não possuem expiração/revogação.
- O botão **Nova vistoria** da agenda não preenche automaticamente o `agendamento_id`; o ID foi consultado e preenchido manualmente no ensaio.
- A agenda permite simultaneidade, sem controle automático de capacidade (Issue #19). Entrega do veículo não implementada (Issue #20); alterações de interface ampliadas podem ficar na Issue #21 conforme escopo acordado.
- Bootstrap via CDN requer internet para a apresentação visual completa; preparar contingência offline.
- **Não publicar** capturas com o token integral de acompanhamento, imagens com direitos de terceiros sem autorização, dados de identificação reais, arquivo `.env`, banco de ensaio, PDFs privados ou credenciais.

## 8. Plano alternativo para a demonstração

1. Antes da apresentação, baixar o Artifact aprovado dentro do prazo de retenção; registrar commit, URL do run e, se possível, o SHA-256 do **ZIP interno** da versão escolhida.
2. Separar pasta limpa e um banco SQLite de demonstração; instalar e testar dependências do pacote em Windows conforme `GUIA_CD_LOCAL.md`.
3. Usar `127.0.0.1`, com debug desativado. Manter arquivos necessários e material visual de contingência já testado caso a internet falhe (Bootstrap por CDN pode ser afetado).
4. Caso a aplicação ou a rede falhe na apresentação, mostrar capturas **sanitizadas** dos jobs, Artifact, agenda, vistoria, histórico, portal e PDF e os resultados documentados, deixando claro quais passos não puderam ser reproduzidos ao vivo.

## 9. Pendências antes de declarar encerramento total

- [ ] Confirmar com a equipe que #19, #20 e #21 permanecem como melhorias futuras ou registrar nova decisão de escopo.
- [x] Registrar o SHA de `git rev-parse HEAD` do ambiente efetivamente testado (`4783a08`); ele coincide com o Artifact atualmente referenciado. Se a equipe selecionar outra versão definitiva, atualizar essa comparação.
- [ ] Confirmar explicitamente o horário inserido em A01 e, se exigido, contar os agendamentos após o POST inválido de A02.
- [ ] Revisar responsividade/contraste em I05 e percorrer os links principais de I01, guardando evidência resumida.
- [ ] Salvar capturas autorizadas e **ocultar integralmente o token** antes de adicioná-las ao GitHub; não publicar imagem de terceiros sem permissão.
- [ ] Baixar e executar o Artifact da versão **definitivamente aprovada** em ambiente Windows isolado e repetir o fluxo crítico.
- [ ] Revisar este relatório com a equipe; publicar por PR seguindo `CONTRIBUTING.md`, preferencialmente em `docs/demonstracao-final`.

## 10. Conclusão provisória

Os testes específicos da agenda e os 33 testes automatizados passaram. O ensaio manual comprovou criação de agendamentos, simultaneidade, vínculo único com vistoria, checklist, anexo de foto, finalização, bloqueio de edição, histórico, acompanhamento e abertura do laudo PDF. A CI/CD gerou um Artifact aprovado na `main` remota. **A entrega final ainda depende de ensaio do pacote definitivo em pasta limpa no Windows, conferência dos pontos pendentes e revisão deste relatório pela equipe.**

### Referências

- [IMPLEMENTACAO.md](../../IMPLEMENTACAO.md)
- [README.md](../../README.md)
- [GUIA_CD_LOCAL.md](../../GUIA_CD_LOCAL.md)
- [ENTREGA_CICD.md](ENTREGA_CICD.md)
- [VALIDACAO_CD.md](../validacao-cd/VALIDACAO_CD.md)
- [GitHub Actions — 46998348371](https://github.com/Hemillio/triagio/actions/runs/46998348371)
