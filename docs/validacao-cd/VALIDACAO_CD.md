# Validação funcional do pacote de entrega contínua — Triagio

**Disciplina:** Engenharia de Software — UFT\
**Responsável pela validação:** Danilo Feitosa do Carmo (`danilofeitosac`)\
**Data:** 01/12/2026\
**Resultado:** 13 grupos de testes funcionais aprovados, sem falhas funcionais observadas nos cenários executados.

## 1. Objetivo e escopo

Validar, em uma instalação independente, o pacote de entrega contínua (CD) do Triagio, com foco na abertura, no preenchimento, nas fotografias e na finalização de vistorias (HU-03 e HU-04). Complementarmente, verificar a integração com clientes e veículos, histórico, portal por token, geração de laudo e agendamentos (HU-01, HU-02, HU-05, HU-06 e HU-07).

A validação foi realizada localmente, com dados e imagens fictícios, sem necessidade de alterações no código-fonte para executar o roteiro. Não constitui auditoria de segurança nem validação exaustiva de todos os requisitos do sistema.

## 2. Identificação do pacote e ambiente

| Item | Registro |
|---|---|
| Repositório | [Hemillio/triagio](https://github.com/Hemillio/triagio) |
| Commit | `653edc56f5d7cad46fe2777bfba38e00554871c2` |
| Execução de CI/CD | [GitHub Actions — 46697504594](https://github.com/Hemillio/triagio/actions/runs/46697504594) |
| Artifact externo | `triagio-653edc56f5d7cad46fe2777bfba38e00554871c2.zip` |
| SHA-256 calculado localmente (ZIP externo) | `b6681d3c0d83837dbb331dffda3217b64eb64538cb5394d27f65c134ede885f4` |
| Sistema operacional | Fedora 44 (Forty Four) |
| Python | 3.14.10 |
| Flask | 3.1.3 |
| Flask-SQLAlchemy / SQLAlchemy | 3.1.1 / 2.1.9 |
| Flask-Migrate | 4.1.0 |
| Pillow / ReportLab | 12.3.0 / 4.5.1 |
| Banco | SQLite local, criado a partir das migrações |
| Endereço | `127.0.0.1:5000`, debug desativado |

A execução de CI/CD indicada registrou 33 testes automatizados aprovados no GitHub Actions. Essa contagem é evidência da CI, não de uma execução local da suíte de testes nesta validação.

## 3. Preparação e execução local

1. Download do Artifact e cálculo do SHA-256 do ZIP externo para identificação local.
2. Extração do pacote externo e do ZIP interno em pasta independente do ambiente de desenvolvimento original.
3. Inspeção da estrutura: presença de `app/`, `migrations/`, `config.py`, `run.py`, `requirements.txt`, `README.md` e `.env.example`. A busca pelos nomes proibidos selecionados não encontrou `.env`, `.venv`, `instance/`, bancos SQLite, uploads, laudos, logs, PDFs ou chaves com as extensões pesquisadas.
4. Criação de ambiente virtual novo, instalação das dependências e execução de `python -m pip check`, com retorno `No broken requirements found.`
5. Configuração local a partir de `.env.example`, com chave temporária e debug desativado.
6. Aplicação das cinco migrações com `flask --app run.py db upgrade`: `33b8581b3ab5`, `c0e3143be8e8`, `7c79cb676899`, `9d31b8a45f0c` e `d844fde80307`. A consulta da revisão retornou `d844fde80307 (head)` e o arquivo `instance/triagio.db` foi criado.
7. Inicialização com `flask --app run.py run --host 127.0.0.1 --port 5000 --no-debugger --no-reload`. A rota inicial respondeu HTTP 200 e a interface foi exibida no Firefox.

## 4. Resultados funcionais

Os identificadores T01 a T13 representam grupos de testes, alguns com mais de um cenário. O veículo fictício utilizado foi `TESTE001` — Toyota Corolla, ano 2022, associado a Cliente Teste Triagio.

| Teste | Cenário executado | Resultado observado | Situação |
|---|---|---|---|
| T01 | Cadastro de cliente e veículo | Cadastro confirmado no histórico do veículo. | Aprovado |
| T02 | Abertura de vistoria | Vistoria nº 1 criada, associada ao veículo e em preenchimento; início em 01/12/2026, 16h55. | Aprovado |
| T03 | Checklist digital | Combustível 1/2, duas avarias, três pertences e observações registrados e preservados até a finalização. | Aprovado |
| T04 | Avaria sem separador | Mensagem: `Avaria na linha 1: use Região \| descrição.` | Aprovado |
| T05 | Upload de PNG válido | Fotografia exibida, contador 1/4. | Aprovado |
| T06.1 | Arquivo de 6.761.059 bytes, acima de 3 MiB | Mensagem: `A foto deve ter no máximo 3 MB.` | Aprovado |
| T06.2 | GIF não permitido | Mensagem: `Formato inválido. Use JPEG, PNG ou WEBP.` | Aprovado |
| T06.3 | Arquivo textual com extensão PNG | Mensagem: `O arquivo enviado não é uma imagem válida.` | Aprovado |
| T07 | Quatro fotografias válidas | Contador 4/4, quatro imagens exibidas e formulário de upload ocultado. | Aprovado |
| T08 | Envio direto da quinta fotografia via curl | HTTP 422; limite de quatro fotos atingido. | Aprovado |
| T09 | Finalização | Estado `Finalizada`, conclusão em 01/12/2026, 17h32; dados e quatro fotos preservados; interface somente para leitura. | Aprovado |
| T10.1 | Tentativa de edição após finalização | HTTP 422; mensagem de bloqueio e combustível original 1/2 preservado. | Aprovado |
| T10.2 | Tentativa de upload após finalização | HTTP 422; mensagem específica de bloqueio após finalização. | Aprovado |
| T10.3 | Tentativa de segunda finalização | HTTP 422; mensagem de vistoria já finalizada. | Aprovado |
| T11 | Integração com histórico | Histórico exibiu o veículo, cliente, datas e situação `Finalizada`. | Aprovado |
| T12.1 | Portal por token | Acompanhamento exibiu `Vistoria finalizada`. | Aprovado |
| T12.2 | Geração e consulta do laudo | PDF aberto com identificação, datas, combustível, observações, duas avarias e três pertences; estado `LaudoDisponivel` confirmado posteriormente no banco. | Aprovado |
| T13 | Integração com agendamento | Agendamento nº 1 e vistoria nº 2 vinculados ao veículo nº 1; vínculo confirmado por consulta de leitura ao SQLite. | Aprovado |

**Consolidação:** 13 grupos aprovados, 0 reprovados e 0 pendentes no roteiro executado. Os 18 cenários discriminados na tabela incluem os subtestes dos grupos T06, T10 e T12.

## 5. Integração entre os módulos

O agendamento nº 1 foi criado para 02/12/2026 às 14h00 (Palmas), com armazenamento correspondente a `2026-12-02T17:00+00:00` (UTC). A consulta de leitura ao banco confirmou os seguintes registros, na ordem `(id, veiculo_id, agendamento_id, status)`:

```text
(1, 1, None, 'LaudoDisponivel')
(2, 1, 1, 'EmPreenchimento')
```

A primeira vistoria foi preservada com laudo disponível. A segunda foi criada com o vínculo ao agendamento e permaneceu em preenchimento, conforme o objetivo desse cenário.

## 6. Observações e oportunidades de melhoria

- A solicitação de `favicon.ico` retornou HTTP 404, sem impedir a execução da aplicação.
- Os erros de upload são exibidos em páginas de texto simples, sem a identidade visual e a navegação do Triagio. Trata-se de uma oportunidade de melhoria de usabilidade.
- A agenda não apresenta o ID do agendamento nem o preenche automaticamente ao iniciar uma vistoria. O identificador foi obtido por consulta de leitura ao SQLite para comprovar o vínculo.
- A página de acompanhamento exibe o menu geral do sistema. O ponto deve ser considerado na revisão de segurança e na separação entre área interna e portal do cliente. A aplicação continua restrita a demonstração local com dados fictícios.
- O roteiro não incluiu upload positivo de JPEG e WEBP, todos os limites de fronteira, concorrência, auditoria de segurança ou reexecução local da suíte de CI. Não se infere aprovação desses cenários não executados.

## 7. Evidências

O inventário local informado após a validação contém 26 arquivos (14 capturas PNG e 12 registros TXT). Para manter os links abaixo funcionais, a pasta `Evidencias/` deve permanecer ao lado deste documento na publicação. A captura do laudo deve ser substituída pela versão sem o token na barra de endereço, preservando o nome indicado no índice. A listagem local confirma a existência dos arquivos, não uma auditoria integral de seu conteúdo.

| Evidência | Conteúdo |
|---|---|
| [sha256.txt](Evidencias/sha256.txt) | Identificação do ZIP externo (hash calculado localmente) |
| [conteudo-pacote.txt](Evidencias/conteudo-pacote.txt) | Lista de arquivos no ZIP interno |
| [estrutura-pacote.txt](Evidencias/estrutura-pacote.txt) | Estrutura extraída |
| [dependencias.txt](Evidencias/dependencias.txt) | Versões instaladas |
| [ambiente.txt](Evidencias/ambiente.txt) | Ambiente de execução |
| [migracoes.txt](Evidencias/migracoes.txt) | Aplicação das migrações |
| [resposta-http.txt](Evidencias/resposta-http.txt) | Resposta HTTP 200 da rota inicial |
| [04-execucao-local.png](Evidencias/04-execucao-local.png) | Página inicial |
| [07-checklist-salvo.png](Evidencias/07-checklist-salvo.png) | T03 — Checklist |
| [08-avaria-invalida.png](Evidencias/08-avaria-invalida.png) | T04 — Avaria inválida |
| [09-upload-valido.png](Evidencias/09-upload-valido.png) | T05 — Upload válido |
| [10-tamanho-invalido.png](Evidencias/10-tamanho-invalido.png) | T06.1 — Tamanho excessivo |
| [11-formato-invalido.png](Evidencias/11-formato-invalido.png) | T06.2 — Formato não permitido |
| [12-conteudo-invalido.png](Evidencias/12-conteudo-invalido.png) | T06.3 — Conteúdo inválido |
| [13-limite-fotografias.png](Evidencias/13-limite-fotografias.png) | T07 — Quatro fotografias |
| [teste-quinta-foto.txt](Evidencias/teste-quinta-foto.txt) | T08 — Rejeição da quinta fotografia |
| [14-vistoria-finalizada.png](Evidencias/14-vistoria-finalizada.png) | T09 — Finalização e preservação dos dados |
| [teste-edicao-bloqueada.txt](Evidencias/teste-edicao-bloqueada.txt) | T10.1 — Edição bloqueada |
| [teste-upload-bloqueado.txt](Evidencias/teste-upload-bloqueado.txt) | T10.2 — Upload bloqueado |
| [teste-segunda-finalizacao.txt](Evidencias/teste-segunda-finalizacao.txt) | T10.3 — Segunda finalização bloqueada |
| [15-integracao-historico.png](Evidencias/15-integracao-historico.png) | T11 — Histórico e identificação do cliente e veículo (também evidencia T01) |
| [16-portal-cliente.png](Evidencias/16-portal-cliente.png) | T12.1 — Acompanhamento |
| [17-laudo-pdf.png](Evidencias/17-laudo-pdf.png) | T12.2 — Laudo PDF (publicar somente a versão recortada sem token) |
| [18-agendamento-criado.png](Evidencias/18-agendamento-criado.png) | T13 — Agendamento |
| [19-vistoria-agendada.png](Evidencias/19-vistoria-agendada.png) | T13 — Segunda vistoria |
| [teste-integracao-agendamento.txt](Evidencias/teste-integracao-agendamento.txt) | T13 — Vínculos e estados confirmados em consulta de leitura |

As capturas separadas previstas para o GitHub Actions, extração, migrações, cadastro e abertura da primeira vistoria (01, 02, 03, 05 e 06) não constam no inventário local. As evidências disponíveis cobrem a preparação por registros de terminal, a CI pelo link da seção 2, o cadastro pelo histórico e a criação da vistoria pelos registros posteriores. A abertura inicial também foi demonstrada em captura compartilhada durante a validação. Não são necessárias capturas retrospectivas apresentadas como se fossem originais.

Antes de publicar, conferir todas as capturas e registros, remover tokens, credenciais e quaisquer dados pessoais desnecessários. Não publicar `.env`, `.venv`, `instance/`, bancos de dados ou arquivos de execução que contenham segredos.

## 8. Conclusão

O pacote identificado foi executado com sucesso em Fedora Linux em ambiente independente. Os cenários de abertura, checklist, fotografias, finalização e bloqueios do módulo de vistorias foram aprovados, assim como as integrações verificadas com histórico, portal, laudo e agenda. Não foi observado bloqueio funcional às entregas dos demais integrantes nos cenários testados. As observações de usabilidade e segurança podem ser tratadas separadamente pela equipe.

**Referências do projeto:** [CD.md](https://github.com/Hemillio/triagio/blob/653edc56f5d7cad46fe2777bfba38e00554871c2/CD.md), [GUIA_CD_LOCAL.md](https://github.com/Hemillio/triagio/blob/653edc56f5d7cad46fe2777bfba38e00554871c2/GUIA_CD_LOCAL.md), [REQUISITOS.md](https://github.com/Hemillio/triagio/blob/653edc56f5d7cad46fe2777bfba38e00554871c2/REQUISITOS.md), [contrato/vistorias.md](https://github.com/Hemillio/triagio/blob/653edc56f5d7cad46fe2777bfba38e00554871c2/contrato/vistorias.md).
