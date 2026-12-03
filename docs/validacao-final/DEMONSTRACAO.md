# Validação final e demonstração — Triagio

**Disciplina:** Engenharia de Software — UFT
**Responsável pelo ensaio em Windows:** Hemillio Oliveira Santos
**Data do ensaio:** 02/12/2026 (horário de Palmas/TO)
**Situação deste documento:** registro do ensaio original, complementado em 03/12/2026 pelas confirmações de Hemillio via WhatsApp. Os resultados das seções 1–8 correspondem ao ensaio original; as confirmações posteriores estão nas seções 9–10. A consolidação documental segue para revisão por PR.

## 1. Objetivo, escopo e ambiente

Validar o fluxo do MVP em ambiente acadêmico local e registrar os resultados da interface, agenda, vistoria, histórico, portal e laudo, além da geração automatizada do pacote de entrega contínua.

- **Sistema:** Triagio, Flask com Python 3.14, SQLite e templates Jinja/Bootstrap.
- **Ambiente do ensaio:** Windows 11, PyCharm e ambiente virtual `.venv`.
- **Servidor usado:** `http://127.0.0.1:5057`, com `--no-debugger --no-reload --without-threads` e debug desativado.
- **Banco de ensaio:** configuração local `TRIAGIO_DATABASE_URL=sqlite:///triagio-ensaio.db`, separada do banco padrão, com dados fictícios.
- **Commit consultado na `main` remota no ensaio original:** [`4783a08bea89ce3e4f2d744e3d2ff7843a78f8af`](https://github.com/Hemillio/triagio/commit/4783a08bea89ce3e4f2d744e3d2ff7843a78f8af).
- **Commit efetivamente usado no ensaio Windows:** `4783a08bea89ce3e4f2d744e3d2ff7843a78f8af`, confirmado no terminal pelo comando `git rev-parse HEAD`; coincide com a referência remota e com o SHA do Artifact listado abaixo.

O teste manual foi feito na cópia local do repositório. **Esse primeiro ensaio não equivale à execução do ZIP final; o ensaio posterior do Artifact é registrado na seção 9.** Não foi efetuada hospedagem pública.

## 2. Testes automatizados e CD

| Verificação | Esperado | Observado | Situação | Evidência |
| --- | --- | --- | --- | --- |
| Testes específicos da agenda | Testes sem falhas | `5 passed in 2.15s` | Aprovado | Saída do PyCharm no ensaio |
| Suíte completa | Testes sem falhas | `33 passed in 2.71s` | Aprovado | Saída do PyCharm no ensaio |
| GitHub Actions, commit remoto `4783a08` | CI e validação do pacote concluídos | Jobs **Executar testes do Triagio** e **Validar pacote local para demonstracao** com conclusão `success` | Aprovado | [Execução 46998348371](https://github.com/Hemillio/triagio/actions/runs/46998348371) |
| Artifact do commit remoto | ZIP identificado pelo SHA e publicado após validação | `triagio-4783a08bea89ce3e4f2d744e3d2ff7843a78f8af` publicado (37.404 bytes, no registro da API GitHub) | Aprovado quanto à publicação | [Execução 46998348371](https://github.com/Hemillio/triagio/actions/runs/46998348371) |
| Instalação manual do Artifact **deste mesmo commit** em pasta limpa no Windows | Migrações, servidor e fluxo completo executados a partir do ZIP | Não executado/registrado no ensaio original | **Não verificado naquele ensaio** | Ver confirmação posterior na seção 9 |

O Artifact mais recente, no momento da consulta, tinha expiração informada pelo GitHub para 09/12/2026 às 23:52 UTC. A versão selecionada posteriormente consta na seção 9.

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
| **E04 — Evidências** | CI/CD, identificação do pacote e aplicação local; falhas/retestes registrados | Jobs e Artifact do commit remoto atual identificados; aplicação local do repositório e 33 testes verificados | **Parcial** | Não verificado no ensaio original; ver confirmação posterior na seção 9 |

## 6. Falhas, correções e revalidações

- **Tela de cadastro de veículo:** durante verificações anteriores ocorreu erro HTTP 500 por referência Jinja à rota inexistente `clientes.listar_veiculos`. A referência correta é `clientes.lista_veiculos`. A página voltou a responder 200 no teste de Flask e no navegador após iniciar a instância atualizada; verificar que o commit escolhido para o pacote final mantém essa correção.
- **Porta e instâncias do servidor:** a porta 5056 exibia resposta de uma instância antiga; 5060 gerou `ERR_UNSAFE_PORT` no navegador; a demonstração continuou em `127.0.0.1:5057` com debug desligado.
- **Teste A02 com HTTP 000:** primeira tentativa ocorreu após interromper o Flask com Ctrl+C; ao manter o Flask no Local (2) e executar o `curl` no Local (1), o servidor retornou HTTP 422. Esse erro foi de execução do ensaio, não evidência de falha funcional.

## 7. Limitações, privacidade e segurança

- Exclusivamente acadêmico e local, com dados fictícios. A área interna ainda não exige autenticação nem oferece proteção CSRF; não utilizar em produção ou expor à internet.
- O portal do cliente herda a navegação interna; ocultar o menu por si só não garante autorização. Tokens não possuem expiração/revogação.
- O botão **Nova vistoria** da agenda não preenche automaticamente o `agendamento_id`; o ID foi consultado e preenchido manualmente no ensaio.
- A agenda permite simultaneidade, sem controle automático de capacidade (antiga Issue #19). Entrega do veículo não implementada (antiga Issue #20); melhorias ampliadas de interface (antiga Issue #21) também ficam fora do escopo atual, conforme confirmação posterior de Hemillio. As três issues foram excluídas do GitHub.
- Bootstrap via CDN requer internet para a apresentação visual completa; preparar contingência offline.
- **Não publicar** capturas com o token integral de acompanhamento, imagens com direitos de terceiros sem autorização, dados de identificação reais, arquivo `.env`, banco de ensaio, PDFs privados ou credenciais.

## 8. Plano alternativo para a demonstração

1. Antes da apresentação, baixar o Artifact aprovado dentro do prazo de retenção; registrar commit, URL do run e, se possível, o SHA-256 do **ZIP interno** da versão escolhida.
2. Separar pasta limpa e um banco SQLite de demonstração; instalar e testar dependências do pacote em Windows conforme `GUIA_CD_LOCAL.md`.
3. Usar `127.0.0.1`, com debug desativado. Manter arquivos necessários e material visual de contingência já testado caso a internet falhe (Bootstrap por CDN pode ser afetado).
4. Caso a aplicação ou a rede falhe na apresentação, mostrar capturas **sanitizadas** dos jobs, Artifact, agenda, vistoria, histórico, portal e PDF e os resultados documentados, deixando claro quais passos não puderam ser reproduzidos ao vivo.

## 9. Confirmações de encerramento — complemento de 03/12/2026

**Fonte:** mensagem de Hemillio via WhatsApp, repassada por Danilo para esta consolidação. O responsável confirmou:

- A aprovação da revisão de segurança da Kauane (Issue #17), considerando o uso local com dados fictícios e as limitações de autenticação, CSRF e gerenciamento de tokens.
- A retirada do escopo atual das funcionalidades restantes das antigas issues #19, #20 e #21, passíveis de evolução futura.
- O download e a extração de um Artifact do GitHub Actions em pasta separada do repositório no Windows, criação de ambiente virtual, instalação de dependências, migrações e inicialização do Flask com SQLite independente.
- O sucesso do fluxo de cadastro de cliente e veículo, agendamento, vistoria, finalização, histórico e geração do laudo PDF nesse ensaio posterior.
- A seleção do commit [`0814edb`](https://github.com/Hemillio/triagio/commit/0814edbf1d63b55bd838f5edc8a40b2a56267b3e) como versão definitiva do código para apresentação, sem novas alterações funcionais necessárias.

### 9.1 Identificação do pacote selecionado

| Campo | Registro |
|---|---|
| Commit do código escolhido | `0814edbf1d63b55bd838f5edc8a40b2a56267b3e` |
| Execução de CI/CD | [47022055003](https://github.com/Hemillio/triagio/actions/runs/47022055003) |
| Resultado | 33 testes aprovados em 2,22 s; validação automatizada do pacote com sucesso |
| Artifact publicado | `triagio-0814edbf1d63b55bd838f5edc8a40b2a56267b3e` |
| ID do Artifact | `15679886210` |
| Expiração informada | 09/12/2026 às 23h44 (Palmas), equivalente a 10/12 às 02h44 UTC |

O ensaio posterior no Windows está confirmado por relato do responsável. Não foram fornecidos o SHA do ZIP efetivamente extraído, seu hash interno, capturas adicionais, contagens ou tempos de execução nesse relato. Assim, a seleção do código e a publicação do Artifact acima são verificáveis no GitHub, mas não se comprova independentemente a identidade exata do ZIP ensaiado no Windows. Conferir a identificação do pacote antes da apresentação e preservar a cópia local enquanto estiver disponível.

### 9.2 Limites remanescentes

- O ensaio original não registrou uma revisão sistemática de contraste/responsividade (I05) ou de todos os links (I01), nem capturas específicas da entrada em A01 e contagem posterior a A02. A confirmação posterior do fluxo crítico não transforma essas verificações específicas em aprovadas.
- A demonstração deve permanecer local, com debug desativado e dados fictícios. Capturas complementares, quando utilizadas, precisam ocultar tokens e dados pessoais.
- Este relatório foi inicialmente publicado por commit direto na main (`0814edb`); a presente consolidação está sujeita à revisão de outro integrante. A entrega acadêmica não equivale a uma auditoria de segurança ou validação integral de todos os requisitos.

## 10. Conclusão consolidada

Os testes e o fluxo integrado do ensaio original foram registrados nas seções anteriores. Hemillio confirmou posteriormente que executou um Artifact em ambiente Windows separado e que o fluxo crítico funcionou corretamente. A versão de código escolhida é `0814edb`, com CI/CD e publicação do pacote comprovadas. Não foram solicitadas novas funcionalidades para esta entrega. A apresentação ao professor, a conferência final do quadro e a revisão da consolidação ainda não são declaradas realizadas.

### Referências

- [IMPLEMENTACAO.md](../../IMPLEMENTACAO.md)
- [README.md](../../README.md)
- [GUIA_CD_LOCAL.md](../../GUIA_CD_LOCAL.md)
- [ENTREGA_CICD.md](ENTREGA_CICD.md)
- [VALIDACAO_CD.md](../validacao-cd/VALIDACAO_CD.md)
- [GitHub Actions — 46998348371](https://github.com/Hemillio/triagio/actions/runs/46998348371)
