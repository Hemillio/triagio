# Implementação do sistema — Triagio

Este documento descreve a implementação efetiva do MVP do Triagio, sistema web acadêmico de atendimento e triagem de veículos em oficinas. Complementa os requisitos, a arquitetura, os contratos dos módulos e o relatório de validação, sem substituir esses documentos.

- Disciplina: Engenharia de Software — UFT.
- Referência: [Issue #18 — Documentar implementação do sistema](https://github.com/Hemillio/triagio/issues/18).
- Versão analisada: [`c32ca33`](https://github.com/Hemillio/triagio/commit/c32ca33), após a integração do PR #28.
- Data da documentação inicial: 02/12/2026.
- Consolidação de 03/12/2026: versão de código selecionada [`0814edb`](https://github.com/Hemillio/triagio/commit/0814edbf1d63b55bd838f5edc8a40b2a56267b3e). A descrição técnica original foi preservada; desde a base analisada, houve atualização da action de Python e simplificação do rodapé e da página inicial, sem novas funcionalidades. O commit de interface e relatório foi integrado diretamente à `main`; a CI/CD passou.

> O MVP destina-se à demonstração local com dados fictícios. A área interna não possui autenticação ou proteção CSRF. Não deve ser exposta à internet nem utilizada com dados reais nesta versão.

## 1. Visão geral

O sistema permite cadastrar clientes e veículos, agendar a recepção, registrar uma vistoria de entrada com checklist e fotografias, consultar o histórico por placa e disponibilizar ao cliente o acompanhamento e o laudo simplificado em PDF por meio de um link com token.

A aplicação é um monólito modular Flask: os quatro módulos executam no mesmo processo e compartilham a configuração, a sessão de persistência e o banco de dados. As páginas HTML são renderizadas no servidor com Jinja; não há frontend independente nem API REST separada. As ações dos usuários são recebidas por rotas HTTP, validadas no servidor e persistidas quando válidas.

A implementação segue a [arquitetura definida pela equipe](ARQUITETURA.md) e os [contratos dos módulos](contrato/). O controle de capacidade de atendimento, a entrega do veículo e a implantação pública não fazem parte das funcionalidades efetivamente entregues nesta versão.

## 2. Tecnologias utilizadas

| Tecnologia | Utilização |
| --- | --- |
| Python 3.14 | Linguagem e versão utilizada na CI |
| Flask 3.x | Fábrica da aplicação, rotas, Blueprints e requisições HTTP |
| Jinja e Bootstrap 5.3.3 | Templates HTML e componentes da interface |
| Flask-SQLAlchemy | Modelos, relacionamentos, consultas e transações |
| Flask-Migrate e Alembic | Evolução versionada da estrutura do banco |
| SQLite | Banco padrão para desenvolvimento e demonstração |
| Pillow | Identificação do formato e verificação do conteúdo de imagens |
| ReportLab | Geração dos laudos em PDF |
| python-dotenv e tzdata | Configuração local via Flask CLI e suporte a fusos horários |
| pytest | Testes automatizados |
| Git, GitHub e GitHub Actions | Versionamento, revisão, CI e empacotamento para CD |

As dependências estão em [`requirements.txt`](requirements.txt). O arquivo define faixas de versões para a maioria das bibliotecas; não é um lockfile. A interface utiliza Bootstrap carregado por CDN, portanto sua apresentação completa depende do acesso a esse recurso externo.

## 3. Organização do código

```text
triagio/
├── app/
│   ├── __init__.py          # Fábrica da aplicação e registro dos módulos
│   ├── extensions.py        # Instâncias compartilhadas de db e migrate
│   ├── filtros.py           # Formatação de datas
│   ├── clientes/            # Clientes, veículos e histórico
│   ├── agendamentos/        # Agenda de recepção
│   ├── vistorias/           # Checklist, avarias, pertences, fotos e finalização
│   ├── portal/              # Tokens, acompanhamento e laudos
│   └── templates/           # Layout, página inicial e telas compartilhadas
├── migrations/              # Configuração e revisões Alembic
├── tests/                   # Suíte de testes automatizados
├── contrato/                # Contratos técnicos entre módulos
├── diagrams/                # Diagramas de projeto
├── docs/validacao-cd/       # Relatório e evidências da validação
├── .github/workflows/       # Workflow de testes e pacote de CD
├── config.py                # Configurações da aplicação
├── run.py                   # Ponto de entrada
├── requirements.txt        # Dependências
└── .env.example             # Modelo de configuração local
```

A função `create_app(test_config=None)`, em [`app/__init__.py`](app/__init__.py), cria a aplicação, carrega `Config`, permite substituir configurações nos testes, prepara o diretório `instance/`, inicializa SQLAlchemy e Flask-Migrate e registra os Blueprints disponíveis. Também registra o filtro Jinja `data_br` e a rota inicial `GET /`.

O arquivo [`run.py`](run.py) instancia a aplicação. Para a demonstração, a inicialização deve seguir o [guia de CD local](GUIA_CD_LOCAL.md), com o servidor limitado ao endereço de loopback e debug desativado. A execução direta de `run.py` ativa debug; não é a forma recomendada para a demonstração do pacote.

## 4. Implementação dos módulos

### 4.1. Clientes, veículos e histórico — HU-01 e HU-05

**Responsável:** Kauane Coimbra Sousa. Código em [`app/clientes/`](app/clientes/); contrato em [`contrato/clientes.md`](contrato/clientes.md).

- `models.py`: entidades `Cliente` e `Veiculo`; um veículo pertence a um cliente e possui placa única.
- `routes.py`: cadastro conjunto de cliente e veículo, inclusão de veículo para cliente existente e pesquisa por placa.
- `servicos.py`: normalização de placa (remove espaços e hífens, converte para maiúsculas), validação dos campos e formatação de datas. Aceita placas alfanuméricas de até dez caracteres; não aplica um validador específico de padrões veiculares brasileiros. O telefone é opcional.
- `historico.py`: recupera as vistorias do veículo, ordenadas da mais recente para a mais antiga, e apresenta o histórico com datas, situação e acesso ao registro.

O cadastro valida os dados antes de persistir. A placa duplicada é rejeitada, inclusive quando já pertence a um veículo inativo. O cadastro conjunto utiliza a mesma transação para cliente e veículo; uma falha de integridade provoca rollback. A consulta por placa aceita correspondência parcial da placa normalizada.

| Método | Rota | Operação |
| --- | --- | --- |
| GET / POST | `/clientes/novo` | Formulário e cadastro de cliente com veículo |
| GET / POST | `/veiculos/novo` | Adicionar veículo a cliente ativo |
| GET | `/veiculos` | Listar e pesquisar veículos (`placa` na query string) |
| GET | `/veiculos/<veiculo_id>/historico` | Consultar vistorias do veículo |

### 4.2. Agendamentos — HU-02

**Responsável:** Hemillio Oliveira Santos. Código em [`app/agendamentos/`](app/agendamentos/); contrato em [`contrato/agendamentos.md`](contrato/agendamentos.md).

O Blueprint utiliza o prefixo `/agendamentos`. O modelo `Agendamento` associa um veículo a uma data/hora e utiliza o estado `Agendado`. A criação exige um veículo existente e ativo e uma data/hora válida. O serviço converte a entrada de horário local para ISO 8601 em UTC, e a agenda converte o valor de volta ao fuso configurado para exibição. A listagem é ordenada pela data/hora.

| Método | Rota | Operação |
| --- | --- | --- |
| GET | `/agendamentos` ou `/agendamentos/` | Listar recepções agendadas |
| GET / POST | `/agendamentos/novo` | Formulário e criação de agendamento |

A agenda oferece acesso à criação de vistoria e ao histórico do veículo. Na versão analisada, o botão **Nova vistoria** encaminha apenas o identificador do veículo; a vinculação ao agendamento exige preencher manualmente o campo opcional `agendamento_id` na tela de criação da vistoria. O identificador não é exibido na listagem da agenda.

Agendamentos simultâneos são permitidos, conforme a decisão A-06 de `ARQUITETURA.md`. Não existe controle automático de capacidade por baias ou mecânicos, detecção de indisponibilidade baseada nessa capacidade ou transição do estado do agendamento após a vistoria. Os critérios CA-02.3 e CA-02.4, quando entendidos como controle de conflitos de capacidade, não estão plenamente atendidos.

### 4.3. Vistorias, checklist e fotografias — HU-03 e HU-04

**Responsável:** Danilo Feitosa do Carmo. Código em [`app/vistorias/`](app/vistorias/); contrato em [`contrato/vistorias.md`](contrato/vistorias.md).

O módulo é composto por `models.py`, `views.py`, `servicos.py`, `finalizacao.py`, `fotos.py` e templates próprios. Seu Blueprint possui o prefixo `/vistorias`.

**Abertura e preenchimento:** `views.py` verifica se o veículo existe e está ativo, cria a vistoria no estado `EmPreenchimento`, registra a data/hora de início em UTC e admite um agendamento opcional. Quando informado, o agendamento deve existir, pertencer ao mesmo veículo e ainda não possuir vistoria. Uma restrição de unicidade em `agendamento_id` complementa essa validação.

O checklist é salvo em uma transação com atualização do combustível e das observações, substituição dos registros anteriores de avarias e pertences pelos valores válidos enviados e preservação das fotos existentes. A edição só é aceita em `EmPreenchimento`.

| Campo | Validação implementada |
| --- | --- |
| Combustível | `nao_informado`, `vazio`, `1/4`, `1/2`, `3/4` ou `cheio` |
| Observações | Até 3.000 caracteres |
| Avarias | Uma por linha, formato `Região \| descrição`; região até 80 e descrição até 500 caracteres |
| Pertences | Um por linha, descrição de até 250 caracteres |

Linhas vazias são ignoradas; entradas inválidas provocam HTTP 422 sem salvar as alterações do checklist. A validação de texto está em `servicos.py`.

**Fotografias:** `fotos.py` aceita até quatro arquivos por vistoria, com limite individual de 3 MiB (3.145.728 bytes). O requisito utiliza a expressão 3 MB; o código utiliza 3 × 1024 × 1024 bytes. O servidor rejeita arquivo ausente, vazio, excessivo, inválido ou em formato diferente de JPEG, PNG e WEBP. Pillow identifica o formato e verifica o conteúdo, sem confiar somente na extensão informada.

Cada arquivo recebe um nome UUID e é armazenado em `instance/uploads/vistorias/<id>/`. O banco registra caminho relativo e tamanho. Se a gravação ou persistência falhar, o tratamento de exceção executa rollback e remove o arquivo criado. A rota de visualização confere se a foto pertence à vistoria solicitada.

**Finalização:** `finalizacao.py` realiza a transição para `Finalizada` e registra a data/hora de conclusão. Após essa transição, edição do checklist, novos uploads e nova tentativa de finalização são rejeitados no servidor. A interface passa a exibir os dados sem os controles de edição. A implementação atual não exige uma quantidade mínima de fotografias nem todos os campos preenchidos para finalizar.

| Método | Rota | Operação |
| --- | --- | --- |
| GET | `/vistorias/nova/<veiculo_id>` | Exibir formulário de abertura |
| POST | `/vistorias/iniciar/<veiculo_id>` | Criar vistoria |
| GET / POST | `/vistorias/<vistoria_id>` | Consultar e salvar checklist |
| POST | `/vistorias/<vistoria_id>/fotos` | Anexar fotografia |
| GET | `/vistorias/<vistoria_id>/fotos/<foto_id>` | Exibir fotografia vinculada |
| POST | `/vistorias/<vistoria_id>/finalizar` | Finalizar vistoria |

### 4.4. Portal do cliente e laudos — HU-06 e HU-07

**Responsável:** João Mateus Monteiro Batista. Código em [`app/portal/`](app/portal/); contrato em [`contrato/portal.md`](contrato/portal.md).

`servicos.py` gera tokens aleatórios com `secrets.token_urlsafe(32)`, mantendo um token único por vistoria. A operação é idempotente: se já existir um token para a vistoria, o registro é reutilizado. Tokens inexistentes ou inválidos não permitem consultar o registro (HTTP 404). A geração pode ocorrer antes ou depois da finalização.

`routes.py` apresenta o gerenciamento do link e a tela de acompanhamento. O portal exibe o estado atual e, quando disponível, o acesso ao PDF. As respostas válidas de acompanhamento, gerenciamento e consulta de PDF incluem `Cache-Control: private, no-store`, `Referrer-Policy: no-referrer` e `X-Robots-Tag: noindex, nofollow`. Essas medidas não substituem autenticação ou autorização da área interna.

`laudos.py` só permite gerar um novo laudo quando a vistoria está `Finalizada` e possui data de finalização. `pdf.py` utiliza ReportLab para produzir um PDF A4 contendo identificação do veículo e da vistoria, datas, combustível, observações, avarias e pertences. Fotografias não são incorporadas ao laudo simplificado. A emissão cria um registro `Laudo`, salva o arquivo em `instance/laudos/` e altera o estado da vistoria para `LaudoDisponivel` na mesma transação de banco. Em caso de falha, o código desfaz a transação e remove o arquivo produzido. Uma emissão repetida em estado consistente reutiliza o laudo existente; inconsistências ou conflitos de integridade tratados retornam HTTP 409.

| Método | Rota | Operação |
| --- | --- | --- |
| GET | `/portal/vistorias/<vistoria_id>/acesso` | Gerenciar link e laudo |
| POST | `/portal/vistorias/<vistoria_id>/token` | Obter ou criar token |
| GET | `/acompanhar/<token>` | Consultar situação pelo token |
| POST | `/portal/vistorias/<vistoria_id>/laudo` | Emitir laudo |
| GET | `/acompanhar/<token>/laudo.pdf` | Visualizar PDF associado ao token |

O acesso ao PDF exige token válido, estado `LaudoDisponivel` e registro de laudo correspondente. Na execução local, o endereço gerado não disponibiliza o sistema pela internet. A página de acompanhamento compartilha o template base, incluindo o menu interno, situação que exige revisão antes de qualquer uso externo.

## 5. Persistência e migrações

A aplicação compartilha a instância `db` de [`app/extensions.py`](app/extensions.py). O banco padrão é SQLite, criado em `instance/triagio.db`. Os modelos SQLAlchemy representam nove tabelas de negócio, além dos metadados de migração mantidos pelo Alembic.

| Entidade / tabela | Principais dados e vínculos |
| --- | --- |
| Cliente / `clientes` | Nome, telefone opcional, ativo |
| Veiculo / `veiculos` | Cliente obrigatório, placa única, modelo, ano, ativo |
| Agendamento / `agendamentos` | Veículo obrigatório, data/hora, estado |
| Vistoria / `vistorias` | Veículo obrigatório, agendamento opcional e único, datas, estado, combustível e observações |
| Avaria / `avarias` | Vistoria obrigatória, região e descrição |
| Pertence / `pertences` | Vistoria obrigatória e descrição |
| Foto / `fotos` | Vistoria obrigatória, caminho único e tamanho |
| TokenAcesso / `tokens_acesso` | Vistoria única, token único, data de criação |
| Laudo / `laudos` | Vistoria única, data de emissão, caminho único |

### 5.1. Relacionamentos efetivamente modelados

```mermaid
erDiagram
    CLIENTE ||--o{ VEICULO : possui
    VEICULO ||--o{ AGENDAMENTO : recebe
    VEICULO ||--o{ VISTORIA : possui
    AGENDAMENTO o|--o| VISTORIA : vincula
    VISTORIA ||--o{ AVARIA : registra
    VISTORIA ||--o{ PERTENCE : registra
    VISTORIA ||--o{ FOTO : anexa
    VISTORIA ||--o| TOKEN_ACESSO : disponibiliza
    VISTORIA ||--o| LAUDO : origina
```

O modelo permite várias vistorias por veículo; um agendamento pode não possuir vistoria ou possuir uma única vistoria. A relação com o agendamento é opcional para a vistoria. Os vínculos são declarados por chaves estrangeiras e restrições nos modelos e migrações. As rotas também validam vínculos; esta documentação não pressupõe uma configuração adicional de fiscalização de chaves estrangeiras pelo SQLite.

### 5.2. Histórico de migrações

| Revisão Alembic | Alteração |
| --- | --- |
| `33b8581b3ab5` | Criação das tabelas de clientes e veículos |
| `c0e3143be8e8` | Criação da tabela de agendamentos |
| `7c79cb676899` | Criação de vistorias, avarias, fotos e pertences |
| `9d31b8a45f0c` | Criação dos tokens de acesso |
| `d844fde80307` | Criação dos laudos vinculados às vistorias (head na versão analisada) |

As revisões estão em [`migrations/versions/`](migrations/versions/) e são aplicadas com `flask --app run.py db upgrade`. Não é necessário criar as tabelas manualmente. O banco e os arquivos de fotos e PDFs não são versionados; uma cópia de segurança dos dados locais deve considerar ambos.

### 5.3. Configuração e datas

[`config.py`](config.py) utiliza `TRIAGIO_SECRET_KEY`, `TRIAGIO_DATABASE_URL` e `TRIAGIO_TIMEZONE`, com fuso padrão `America/Araguaina`. O limite global de conteúdo de uma requisição é 16 MiB, distinto do limite individual de fotos. Não utilizar a chave de desenvolvimento como segredo de produção.

As datas de agenda, abertura, finalização, emissão e criação do token são persistidas como texto ISO 8601 em UTC. Agenda e histórico usam o fuso configurado; o filtro `data_br` e o formatador de PDF utilizam especificamente `America/Araguaina`. Portanto, a configuração de fuso não é aplicada uniformemente a todas as telas e documentos.

## 6. Integração e fluxo de atendimento

```mermaid
flowchart TD
    A[Cadastro ou busca de veículo] --> B{Existe agendamento?}
    B -->|Sim| C[Informar ID do agendamento]
    B -->|Não| D[Abrir vistoria]
    C --> D
    D --> E[Preencher e salvar checklist]
    E --> F[Anexar fotos, se necessário]
    F --> G[Finalizar vistoria]
    G --> H[Gerar laudo PDF]
    H --> I[Laudo disponível]
    D -.-> J[Histórico do veículo]
    D -.-> K[Gerar ou obter token]
    K --> L[Portal: consultar situação]
    I -.-> L
```

O histórico pode consultar as vistorias em qualquer estado; o token também pode ser disponibilizado antes da conclusão. O fluxo representa o atendimento principal, não uma obrigação de gerar o token em um momento específico.

```mermaid
stateDiagram-v2
    [*] --> EmPreenchimento : abertura
    EmPreenchimento --> EmPreenchimento : salvar checklist ou anexar foto
    EmPreenchimento --> Finalizada : finalizar
    Finalizada --> LaudoDisponivel : emitir PDF
```

Os módulos integram-se por meio dos modelos compartilhados e dos identificadores persistidos, sem copiar entidades ou manter bancos independentes. Clientes disponibiliza o veículo; agendamentos oferece uma referência opcional; vistorias mantém os dados e o estado do atendimento; portal consulta esse estado e emite o documento; histórico recupera as vistorias associadas ao veículo.

## 7. Rastreabilidade dos requisitos

A tabela relaciona a implementação observada ao backlog de [`REQUISITOS.md`](REQUISITOS.md). A existência de código e evidência para os fluxos principais não significa que todos os critérios de aceitação tenham sido testados manualmente.

| História / critérios | Implementação | Verificação e situação |
| --- | --- | --- |
| HU-01 / CA-01.1 a CA-01.4 | Cadastro, associação, validação e placa única (`clientes`) | Fluxo implementado; testes de clientes e T01 |
| HU-02 / CA-02.1 e CA-02.2 | Seleção de veículo, horário e vínculo (`agendamentos`) | Implementado; testes de agenda e T13 |
| HU-02 / CA-02.3 e CA-02.4 | Validação de data/hora; simultaneidade permitida | Controle de conflitos por capacidade não implementado; decisão A-06 e antiga Issue #19 (excluída, fora do escopo atual) |
| HU-03 / CA-03.1 a CA-03.6 | Abertura, checklist e finalização (`vistorias`) | Implementado; testes de vistorias e T02–T04, T09–T10 |
| HU-04 / CA-04.1 a CA-04.4 | Associação e validação de fotografias (`fotos.py`) | Implementado com limite de 3 MiB; testes de vistorias e T05–T08, T10.2 |
| HU-05 / CA-05.1 a CA-05.3 | Busca por placa e histórico (`clientes`) | Implementado; testes de clientes/histórico e T11; laudo acessível a partir da vistoria/portal |
| HU-06 / CA-06.1 a CA-06.4 | Token e acompanhamento (`portal`) | Fluxo implementado; testes de portal e T12.1; área interna desprotegida e menu compartilhado limitam o isolamento pretendido |
| HU-07 / CA-07.1 a CA-07.4 | Emissão, associação e consulta do PDF (`portal`) | Implementado; testes de portal e T12.2 |

As regras RN-01 a RN-05 possuem correspondência nas validações e nos modelos descritos nas seções 4 e 5, com a ressalva de que a separação entre área interna e consulta por token não constitui proteção da área interna. As restrições RQ-01 e RQ-02 orientam o uso de dados fictícios e a exclusão de arquivos privados; RQ-03 é tratada no processo de revisão por PR.

## 8. Testes e validação funcional

A suíte utiliza pytest e o cliente de testes do Flask. Os testes de persistência utilizam SQLite em memória; os módulos de vistorias e portal redirecionam a pasta de instância para um diretório temporário em suas fixtures. A execução da suíte no repositório é realizada com `python -m pytest -q`.

| Arquivo | Quantidade de funções de teste | Cenários principais |
| --- | ---: | --- |
| [`test_app.py`](tests/test_app.py) | 2 | Página inicial e configuração de teste |
| [`test_clientes.py`](tests/test_clientes.py) | 7 | Cadastro, duplicidade, pesquisa, validações e associação |
| [`test_agendamentos.py`](tests/test_agendamentos.py) | 5 | Agenda, criação, horários simultâneos, dados inválidos |
| [`test_historico.py`](tests/test_historico.py) | 3 | Histórico vazio, registros e veículo inexistente |
| [`test_vistorias.py`](tests/test_vistorias.py) | 8 | Abertura, checklist, finalização e restrições de upload |
| [`test_portal.py`](tests/test_portal.py) | 8 | Tokens, estados, emissão e consulta do PDF |
| **Total** | **33** | |

Na execução de CI/CD de 01/12/2026 para o commit `653edc56f5d7cad46fe2777bfba38e00554871c2`, foram registrados 33 testes automatizados aprovados ([GitHub Actions](https://github.com/Hemillio/triagio/actions/runs/46697504594)). A validação manual do pacote desse commit foi realizada no Fedora Linux 44, com Python 3.14.10, SQLite novo e dados fictícios. Foram aprovados os 13 grupos do roteiro T01–T13, incluindo a integração dos módulos e os bloqueios de edição, upload e segunda finalização.

O [relatório de validação](docs/validacao-cd/VALIDACAO_CD.md), integrado pelo [PR #28](https://github.com/Hemillio/triagio/pull/28), contém os resultados detalhados e 26 evidências. Os testes manuais de upload válido utilizaram PNG; JPEG e WEBP são formatos aceitos pelo código, mas não foram individualmente validados nesse roteiro.

Esses resultados referem-se à execução documentada, não a uma nova execução local realizada para escrever este documento. Não representam cobertura integral de requisitos, teste de carga ou auditoria de segurança.

## 9. Integração e entrega contínua

O workflow [`testes.yml`](.github/workflows/testes.yml) contém dois jobs:

1. `testes`: executado em pull requests destinados à `main` e pushes na `main`, em runner Ubuntu hospedado pelo GitHub. Configura Python 3.14, instala as dependências e executa pytest.
2. `pacote`: executado somente após sucesso de `testes` em push para `main`. Utiliza o mesmo commit para montar um ZIP contendo `app/`, `migrations/`, `config.py`, `run.py`, `requirements.txt`, `README.md` e `.env.example`.

O segundo job verifica os caminhos do ZIP, extrai em uma pasta limpa, cria ambiente virtual e banco temporário, aplica migrações, inicia Flask em `127.0.0.1` com debug desativado e verifica a resposta da rota inicial. O Artifact é publicado apenas após sucesso dessa validação, identificado pelo SHA do commit e com retenção de sete dias. O workflow utiliza permissão `contents: read`, checkout sem persistência de credenciais e ações fixadas por SHA.

O pacote não inclui os testes, a documentação técnica completa ou os registros locais de validação: eles permanecem no repositório. Também não inclui banco de dados de uso, fotos, laudos, `.env` ou ambiente virtual. A verificação de nomes e caminhos no ZIP não equivale a uma auditoria completa do conteúdo.

O CD automatiza a preparação e validação do pacote de demonstração; a instalação e inicialização no computador da equipe são manuais. Não existe implantação automática em servidor público. Ver [`CD.md`](CD.md) e [`GUIA_CD_LOCAL.md`](GUIA_CD_LOCAL.md).

## 10. Limitações e evolução

| Limitação observada | Impacto / encaminhamento |
| --- | --- |
| Área interna sem autenticação/autorização e formulários sem CSRF | Uso exclusivamente local; proteção antes de qualquer exposição externa. Ver [Issue #17](https://github.com/Hemillio/triagio/issues/17). |
| Portal compartilha menu da área interna | Revisar isolamento da interface e acesso; ocultar menu por si só não substitui proteção das rotas. |
| Token sem expiração ou revogação | Revisar ciclo de vida e proteção do link; não publicar tokens nas evidências. |
| Agenda sem controle automático de capacidade | Permite horários simultâneos; definir critérios de conflito e capacidade. Evolução fora do escopo atual, antiga Issue #19 excluída. |
| Associação manual da vistoria ao agendamento | Melhorar a navegação para encaminhar o identificador correto e permitir seleção sem consulta ao banco. |
| Entrega do veículo não implementada | Evolução do fluxo posterior à triagem. Evolução fora do escopo atual, antiga Issue #20 excluída. |
| Mensagens de upload em respostas textuais e ajustes visuais | Uniformizar a apresentação das mensagens e melhorar a interface. Melhorias restantes fora do escopo atual, antiga Issue #21 excluída. |
| SQLite e arquivos em disco local | Definir hospedagem, armazenamento e backup antes de uso operacional. |
| Configuração de fuso aplicada de modo desigual | Unificar o tratamento de datas se houver necessidade de suportar outros fusos. |
| Dependências sem lockfile e Bootstrap via CDN | Considerar maior reprodutibilidade e recursos locais conforme necessidade futura. |

As referências às issues indicam temas relacionados, não atribuição de novas tarefas ou alteração de seu estado. As limitações devem ser avaliadas e priorizadas pela equipe conforme o processo registrado em [`PROCESSO.md`](PROCESSO.md).

## 11. Conclusão

O Triagio possui os quatro módulos integrados em uma aplicação Flask, com persistência compartilhada, fluxo de vistoria, fotografias, histórico, acompanhamento e emissão de laudos. O código, as migrações, os testes e o pacote de entrega contínua sustentam a demonstração acadêmica local. A implementação deve ser distinguida dos requisitos ainda incompletos e das melhorias de segurança e capacidade necessárias para uma futura utilização operacional.

### Consolidação da versão selecionada

A versão [`0814edb`](https://github.com/Hemillio/triagio/commit/0814edbf1d63b55bd838f5edc8a40b2a56267b3e) foi escolhida por Hemillio via WhatsApp para a apresentação. A [execução 47022055003](https://github.com/Hemillio/triagio/actions/runs/47022055003) registrou 33 testes aprovados em 2,22 s, validação do pacote e publicação do Artifact `triagio-0814edbf1d63b55bd838f5edc8a40b2a56267b3e`. Os resultados específicos das validações anteriores continuam associados aos respectivos commits; não são reatribuídos à versão atual.

A revisão de segurança da Kauane foi aprovada por Hemillio para uso local com dados fictícios. Os itens restantes das antigas issues #19, #20 e #21 foram retirados do escopo atual, não declarados implementados. Consulte [BACKLOG.md](BACKLOG.md), [REQUISITOS.md](REQUISITOS.md), [DEMONSTRACAO.md](docs/validacao-final/DEMONSTRACAO.md) e [ENTREGA_CICD.md](docs/validacao-final/ENTREGA_CICD.md).

### Documentos complementares

- [README — instalação, uso e equipe](README.md).
- [Requisitos e critérios de aceitação](REQUISITOS.md).
- [Arquitetura e decisões técnicas](ARQUITETURA.md).
- [Projeto e modelagem](PROJETO.md).
- [Contratos dos módulos](contrato/).
- [Processo de desenvolvimento](PROCESSO.md) e [contribuições](CONTRIBUTING.md).
- [Iterações](ITERACOES.md).
- [CI/CD](CD.md), [guia local](GUIA_CD_LOCAL.md) e [relatório de validação](docs/validacao-cd/VALIDACAO_CD.md).

### Histórico de revisão

- 02/12/2026 — Primeira versão, documentando a implementação existente após o PR #28.

- 03/12/2026 — Consolidação da versão de apresentação, das evidências e das decisões de escopo.
