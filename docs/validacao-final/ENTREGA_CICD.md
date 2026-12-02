# Validação de encerramento do CI/CD — Triagio

**Responsável:** João Mateus Monteiro Batista (jotaaa728)  
**Data da validação:** 02/12/2026  
**Commit validado:** 6651dd10c1902b7f564a49f8d1803adc3b05039f (main)

## 1. Estado atualizado do plano

| Item | Estado observado | Referência |
|---|---|---|
| PR #29 — atualização do setup-python para Node 24 | Integrado em main | [PR #29](https://github.com/Hemillio/triagio/pull/29) |
| PR #30 — documentação da implementação | Integrado em main | [PR #30](https://github.com/Hemillio/triagio/pull/30) |
| PR #31 — backlog e encerramento | Integrado em main | [PR #31](https://github.com/Hemillio/triagio/pull/31) |
| Issue #17 — segurança e privacidade | Fechada no GitHub; falta localizar a confirmação de Hemillio solicitada no comentário de Kauane | [Issue #17](https://github.com/Hemillio/triagio/issues/17#issuecomment-7149813626) |
| Pull requests abertos | Nenhum no momento da consulta | [Pull requests](https://github.com/Hemillio/triagio/pulls) |

A cópia local foi atualizada em fast-forward até 6651dd1. A branch main terminou limpa. O fechamento da Issue #17 não foi tratado como prova da confirmação de Hemillio.

## 2. CI e testes

A execução [46965725600](https://github.com/Hemillio/triagio/actions/runs/46965725600), iniciada após o merge do PR #31, terminou com sucesso no commit acima.

- Executar testes do Triagio: sucesso.
- Validar pacote local para demonstracao: sucesso.
- A suíte local resultou em 33 testes aprovados (33 passed in 4.46s).
- O workflow usa actions/setup-python v7.1.0, fixada pelo SHA do projeto, com Python 3.14.

## 3. Cenários de portal e laudo

Os cenários foram exercitados com cliente de teste Flask, SQLite em memória e registros fictícios. Nenhum dado real foi usado. Para inspecionar o texto do PDF, usei a cópia de pypdf já disponível no ambiente de validação; ela não foi adicionada às dependências do Triagio.

| Cenário | Resultado observado |
|---|---|
| P01 — Criar e abrir link | Geração redirecionou corretamente; painel apresentou o link e o acompanhamento respondeu HTTP 200. |
| P02 — Alteração de estado | A mesma URL mostrou Em preenchimento, Vistoria finalizada e, após emissão, Laudo disponível. |
| P03 — Token inválido | A página e a rota do PDF retornaram HTTP 404. |
| P04 — Tokens distintos | Duas vistorias receberam tokens diferentes. |
| P05 — Repetição do link | A repetição preservou o token e um único registro. |
| P06 — Privacidade | Nome e telefone fictícios não apareceram; Cache-Control private, no-store e Referrer-Policy no-referrer foram confirmados. |
| L01 — Emissão antes da conclusão | Geração retornou HTTP 422; rota do PDF retornou HTTP 404 antes da emissão. |
| L02 — Emissão após a conclusão | A emissão foi aceita e o estado passou a LaudoDisponivel. |
| L03 — Conteúdo do PDF | Texto extraído continha placa, modelo, ano, data/hora local, observações, avaria e pertence de teste; arquivo iniciou com %PDF-. |
| L04 — Consulta pelo portal | Página mostrou estado e link do laudo; endpoint respondeu HTTP 200 com MIME application/pdf. |
| L05 — Emissão repetida | A segunda solicitação não criou outro registro de laudo. |

Esta validação usou cliente de teste, não uma demonstração visual no navegador, e não constitui auditoria de segurança.

## 4. Pacote da entrega contínua

O job do CI extraiu o ZIP em pasta limpa, criou um ambiente virtual, instalou as dependências, aplicou migrações em SQLite temporário, iniciou o servidor em 127.0.0.1 sem debug e confirmou resposta bem-sucedida em /.

O ZIP interno contém somente app/, migrations/, config.py, run.py, requirements.txt, README.md e .env.example. Não inclui banco, .env, instance/, uploads, laudos, PDFs locais, logs ou chaves. Essa exclusão é intencional: os arquivos de execução são criados localmente; o pacote não transporta dados nem segredos.

| Identificação do Artifact | Valor |
|---|---|
| Nome publicado | triagio-6651dd10c1902b7f564a49f8d1803adc3b05039f |
| Execução e download | [GitHub Actions — 46965725600](https://github.com/Hemillio/triagio/actions/runs/46965725600) |
| Retenção indicada pelo GitHub | Até 09/12/2026, aproximadamente 17h40 (horário de Brasília) |
| SHA-256 do ZIP interno do projeto | 50323B1C9E4B66CC007410C8BAFFFF5C8B8DF7586E623ED11B180BB64B91F4C5 |

O Artifact pode ser baixado pela execução do Actions durante o período de retenção. A validação não representa implantação pública.

## 5. Limites e encaminhamentos

- A versão permanece restrita à demonstração local com dados fictícios. O README registra que a área interna não exige login, que os formulários não têm proteção CSRF e que tokens não expiram nem podem ser revogados.
- O relatório funcional anterior registra que o portal herda a navegação geral da aplicação. P06 verificou exposição de dados pessoais e cabeçalhos, mas não avaliou essa navegação. Hemillio deve considerar esse ponto ao confirmar a análise da Issue #17.
- Hemillio deve confirmar a análise registrada por Kauane e receber o link do Artifact para a demonstração no computador principal.
- Não há implantação hospedada nem dados de produção neste fluxo.

**Conclusão:** CI e pacote passaram; a suíte local passou; e os cenários P01–P06 e L01–L05 foram exercitados com dados fictícios. O relatório aguarda revisão da equipe e a confirmação de Hemillio sobre a Issue #17. Não se declara auditoria de segurança nem publicação pública.
