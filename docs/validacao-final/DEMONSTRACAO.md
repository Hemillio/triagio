# Validação final e demonstração — Triagio

**Disciplina:** Engenharia de Software — UFT
**Responsável pelo ensaio em Windows:** Hemillio Oliveira Santos
**Datas dos ensaios:** 02 e 03/12/2026 (horário de Palmas/TO)
**Situação deste documento:** validação funcional do pacote definitivo concluída; verificações e anexos complementares identificados como pendentes quando aplicável.

## 1. Objetivo, escopo e ambiente

Validar o fluxo do MVP em ambiente acadêmico local e registrar os resultados da interface, agenda, vistoria, histórico, portal e laudo, além da geração automatizada do pacote de entrega contínua.

- **Sistema:** Triagio, Flask com Python 3.14, SQLite e templates Jinja/Bootstrap.
- **Ambiente do ensaio:** Windows 11, PyCharm e ambiente virtual `.venv`.
- **Servidores usados:** `http://127.0.0.1:5057` no ensaio inicial (02/12) e `http://127.0.0.1:5058` no teste do Artifact extraído (03/12), ambos locais, com debug desativado.
- **Bancos de ensaio:** `TRIAGIO_DATABASE_URL=sqlite:///triagio-ensaio.db` (02/12) e `TRIAGIO_DATABASE_URL=sqlite:///triagio-demonstracao.db` (03/12), com dados fictícios e separados do banco padrão.
- **Commit do ensaio inicial (02/12):** [`4783a08bea89ce3e4f2d744e3d2ff7843a78f8af`](https://github.com/Hemillio/triagio/commit/4783a08bea89ce3e4f2d744e3d2ff7843a78f8af).
- **Versão definitiva escolhida para apresentação e ensaiada em pasta separada (03/12):** [`0814edbf1d63b55bd838f5edc8a40b2a56267b3e`](https://github.com/Hemillio/triagio/commit/0814edbf1d63b55bd838f5edc8a40b2a56267b3e). O commit anterior `4783a08` foi verificado no repositório durante o ensaio inicial; o `0814edb` identifica o Artifact extraído e testado posteriormente.

O ensaio de 02/12 foi realizado na cópia local do repositório. **Em 03/12, o ZIP do Artifact definitivo também foi extraído e executado em uma pasta independente no Windows**, com ambiente virtual e banco próprios; o responsável confirmou o fluxo completo descrito na seção 11. Não foi efetuada hospedagem pública.

## 2. Testes automatizados e CD

| Verificação | Esperado | Observado | Situação | Evidência |
| --- | --- | --- | --- | --- |
| Testes específicos da agenda | Testes sem falhas | `5 passed in 2.15s` | Aprovado | Saída do PyCharm no ensaio |
| Suíte completa | Testes sem falhas | `33 passed in 2.71s` | Aprovado | Saída do PyCharm no ensaio |
| GitHub Actions, commit remoto `4783a08` | CI e validação do pacote concluídos | Jobs **Executar testes do Triagio** e **Validar pacote local para demonstracao** com conclusão `success` | Aprovado | [Execução 46998348371](https://github.com/Hemillio/triagio/actions/runs/46998348371) |
| Artifact do commit remoto | ZIP identificado pelo SHA e publicado após validação | `triagio-4783a08bea89ce3e4f2d744e3d2ff7843a78f8af` publicado (37.404 bytes, no registro da API GitHub) | Aprovado quanto à publicação | [Execução 46998348371](https://github.com/Hemillio/triagio/actions/runs/46998348371) |
| Instalação manual do Artifact antigo `4783a08` em pasta limpa no Windows | Execução independente do ZIP anterior | Não realizada; a equipe adotou para a entrega a versão posterior `0814edb` | Substituído pelo ensaio final | Ver seção 11 |
| CI/CD da versão definitiva `0814edb` | Testes e validação automática do pacote | Ambos os jobs **Executar testes do Triagio** e **Validar pacote local para demonstracao** concluíram com `success` | **Aprovado** | [Execução 47022055003](https://github.com/Hemillio/triagio/actions/runs/47022055003) |
| Artifact da versão definitiva | ZIP disponibilizado pelo GitHub Actions | `triagio-0814edbf1d63b55bd838f5edc8a40b2a56267b3e` gerado (37.328 bytes conforme GitHub) | **Aprovado** | [Execução 47022055003](https://github.com/Hemillio/triagio/actions/runs/47022055003) |
| Execução independente do Artifact definitivo no Windows | Instalação, migrações e fluxo funcional | Pacote extraído, `.venv` criado, dependências instaladas, migrações executadas, servidor em `127.0.0.1:5058` e fluxo funcional confirmado pelo responsável | **Aprovado no ensaio relatado** | Captura do PowerShell de 03/12 e seção 11 |

O Artifact anterior `4783a08`, consultado no ensaio inicial, tinha expiração prevista para 09/12/2026. O Artifact definitivo `0814edb` foi gerado em 03/12/2026 e tem expiração informada pelo GitHub para **10/12/2026 às 02:44 UTC**. A retenção é limitada; conservar uma cópia local autorizada se necessária à apresentação.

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
| **E04 — Evidências** | CI/CD, identificação do pacote e aplicação local; falhas/retestes registrados | CI/CD e Artifact `0814edb` verificados; ZIP extraído em pasta separada no Windows, com instalação e execução local; fluxo integrado confirmado pelo responsável | **Aprovado no ensaio; anexos complementares pendentes** | Captura do terminal, execução 47022055003 e seção 11 |

## 6. Falhas, correções e revalidações

- **Tela de cadastro de veículo:** durante verificações anteriores ocorreu erro HTTP 500 por referência Jinja à rota inexistente `clientes.listar_veiculos`. A referência correta é `clientes.lista_veiculos`. A página voltou a responder 200 no teste de Flask e no navegador após iniciar a instância atualizada; no teste do Artifact `0814edb`, a página de veículos respondeu HTTP 200, sem reprodução desse problema.
- **Porta e instâncias do servidor:** a porta 5056 retornou erro HTTP 500; uma instância antiga foi cogitada, mas não confirmada. A porta 5060 gerou `ERR_UNSAFE_PORT` no navegador; a demonstração continuou em `127.0.0.1:5057` com debug desligado.
- **Teste A02 com HTTP 000:** primeira tentativa ocorreu após interromper o Flask com Ctrl+C; ao manter o Flask no Local (2) e executar o `curl` no Local (1), o servidor retornou HTTP 422. Esse erro foi de execução do ensaio, não evidência de falha funcional.

## 7. Limitações, privacidade e segurança

- Exclusivamente acadêmico e local, com dados fictícios. A área interna ainda não exige autenticação nem oferece proteção CSRF; não utilizar em produção ou expor à internet.
- O portal do cliente herda a navegação interna; ocultar o menu por si só não garante autorização. Tokens não possuem expiração/revogação.
- O botão **Nova vistoria** da agenda não preenche automaticamente o `agendamento_id`; o ID foi consultado e preenchido manualmente no ensaio.
- A agenda permite simultaneidade, sem controle automático de capacidade (antiga Issue #19). Entrega do veículo não implementada (antiga Issue #20). Melhorias visuais adicionais não contempladas nesta entrega (antiga Issue #21). Hemillio confirmou via WhatsApp que essas funcionalidades permanecem fora do escopo acadêmico atual. As antigas issues #19, #20 e #21 foram excluídas do GitHub, sem que isso represente implementação das funcionalidades.
- Bootstrap via CDN requer internet para a apresentação visual completa; preparar contingência offline.
- **Não publicar** capturas com o token integral de acompanhamento, imagens com direitos de terceiros sem autorização, dados de identificação reais, arquivo `.env`, banco de ensaio, PDFs privados ou credenciais.

## 8. Plano alternativo para a demonstração

1. Antes da apresentação, baixar o Artifact aprovado dentro do prazo de retenção; registrar commit, URL do run e, se possível, o SHA-256 do **ZIP interno** da versão escolhida.
2. Separar pasta limpa e um banco SQLite de demonstração; instalar e testar dependências do pacote em Windows conforme `GUIA_CD_LOCAL.md`.
3. Usar `127.0.0.1`, com debug desativado. Manter arquivos necessários e material visual de contingência já testado caso a internet falhe (Bootstrap por CDN pode ser afetado).
4. Caso a aplicação ou a rede falhe na apresentação, mostrar capturas **sanitizadas** dos jobs, Artifact, agenda, vistoria, histórico, portal e PDF e os resultados documentados, deixando claro quais passos não puderam ser reproduzidos ao vivo.

## 9. Pendências antes de declarar encerramento total

- [x] Registrar a confirmação de Hemillio, recebida via WhatsApp, de que as funcionalidades restantes das antigas issues #19, #20 e #21 estão fora desta entrega acadêmica.
- [x] Registrar separadamente o commit `4783a08` do ensaio inicial e o Artifact definitivo `0814edb` executado em 03/12. Os dois ensaios não são apresentados como sendo do mesmo ZIP.
- [ ] Confirmar explicitamente o horário inserido em A01 e, se exigido, contar os agendamentos após o POST inválido de A02.
- [ ] Revisar responsividade/contraste em I05 e percorrer os links principais de I01, guardando evidência resumida.
- [ ] Salvar capturas autorizadas e **ocultar integralmente o token** antes de adicioná-las ao GitHub; não publicar imagem de terceiros sem permissão.
- [x] Baixar e executar o Artifact da versão **definitivamente escolhida** (`0814edb`) em pasta separada no Windows; o responsável confirmou o fluxo crítico no novo ambiente em 03/12.
- [x] Registrar a aprovação da revisão de segurança da Kauane, confirmada por Hemillio via WhatsApp. A confirmação pode ser complementada por comentário na Issue #17, já encerrada.
- [ ] Salvar, se necessário, capturas individuais do fluxo no Artifact final para complementar a confirmação verbal do ensaio.
- [x] Publicar a atualização do ensaio na main, conforme commit `8f9a348`. A revisão da consolidação documental segue pelo PR #33.

## 10. Conclusão dos ensaios

Os testes específicos da agenda e os 33 testes automatizados passaram no ensaio inicial; a execução automatizada do GitHub Actions para o commit definitivo `0814edb` também concluiu os jobs de testes e validação do pacote com sucesso. O ensaio de 02/12 comprovou as regras da agenda, o vínculo da vistoria, o checklist, as fotos, a finalização, o bloqueio de edição, o histórico, o portal e o PDF. **O Artifact definitivo foi extraído e executado em uma pasta separada no Windows em 03/12**, e o responsável confirmou o fluxo funcional completo nesse ambiente. Permanecem as ressalvas de segurança da seção 7 e as verificações/documentações complementares identificadas na seção 9, mas **não há mais pendência de execução do pacote final**.

## 11. Validação complementar — Artifact definitivo (03/12/2026)

**Commit validado:** `0814edbf1d63b55bd838f5edc8a40b2a56267b3e`

**GitHub Actions:** https://github.com/Hemillio/triagio/actions/runs/47022055003

O pacote definitivo do Triagio foi baixado do GitHub Actions, extraído em uma pasta independente do repositório original (`Triagio-Demonstracao`) e executado no Windows, sem realizar alterações funcionais na versão do repositório.

Foi criado um ambiente virtual Python 3.14, com instalação das dependências e aplicação das migrações em um banco SQLite de demonstração separado.

O servidor Flask foi iniciado em `http://127.0.0.1:5058`, com o modo debug desativado, sem debugger e sem reload. As páginas inicial e de veículos responderam com HTTP 200. A ausência de `favicon.ico` produziu uma resposta 404 para o ícone da aba, sem impedir o funcionamento das páginas.

O responsável pelo ensaio confirmou o funcionamento do fluxo completo, incluindo cadastro de cliente e veículo, agendamento, realização e finalização de vistoria, consulta ao histórico e abertura do laudo PDF.

**Resultado:** validação funcional do Artifact definitivo concluída com sucesso no ambiente local de demonstração.

**Observação sobre evidências:** os logs de instalação, migração e inicialização foram registrados em captura de tela. As demais etapas foram confirmadas pelo responsável, mas ainda podem receber capturas adicionais caso sejam exigidas pela equipe ou pela disciplina. O teste foi exclusivamente local, com dados fictícios, e não autoriza uso público do sistema.

### Referências

- [IMPLEMENTACAO.md](../../IMPLEMENTACAO.md)
- [README.md](../../README.md)
- [GUIA_CD_LOCAL.md](../../GUIA_CD_LOCAL.md)
- [ENTREGA_CICD.md](ENTREGA_CICD.md)
- [VALIDACAO_CD.md](../validacao-cd/VALIDACAO_CD.md)
- [GitHub Actions — ensaio inicial (commit 4783a08)](https://github.com/Hemillio/triagio/actions/runs/46998348371)
- [GitHub Actions — Artifact definitivo (commit 0814edb)](https://github.com/Hemillio/triagio/actions/runs/47022055003)