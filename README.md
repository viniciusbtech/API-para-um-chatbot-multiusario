<div align="center">

# 🤖 API Chatbot Multiusuário

### Backend em FastAPI para gerenciamento de conversas independentes e integração com diferentes modelos de linguagem.

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge\&logo=python\&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?style=for-the-badge\&logo=fastapi\&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Banco_de_Dados-003B57?style=for-the-badge\&logo=sqlite\&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-Testes-0A9EDC?style=for-the-badge\&logo=pytest\&logoColor=white)

</div>

---

## 🔗 Links

| Recurso                | Endereço                                                                                                                     |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| 🌐 Aplicação publicada | Não possui                                                                                                                   |
| 📦 Repositório         | [github.com/viniciusbtech/API-para-um-chatbot-multiusario](https://github.com/viniciusbtech/API-para-um-chatbot-multiusario) |
| ⚙️ Backend local       | `http://127.0.0.1:8000`                                                                                                      |
| 📚 Swagger UI          | `http://127.0.0.1:8000/docs`                                                                                                 |
| 📖 ReDoc               | `http://127.0.0.1:8000/redoc`                                                                                                |
| 🖥️ Frontend           | Não está incluído neste repositório                                                                                          |

---

## 📖 Introdução

A **API Chatbot Multiusuário** é um backend acadêmico desenvolvido com FastAPI para gerenciar diferentes conversas com um modelo de linguagem.

Cada conversa possui um `session_id` exclusivo, permitindo que múltiplos usuários criem sessões independentes e mantenham seus históricos separados. O sistema identifica os clientes por meio de um `client_id`, que pode ser enviado pelo cliente, recuperado de um cookie HTTP-only ou gerado automaticamente.

As sessões e mensagens são armazenadas em um banco SQLite. Quando uma mensagem é enviada, a API recupera o histórico da sessão, monta o contexto da conversa, chama o provedor de LLM configurado e armazena a resposta recebida.

O projeto utiliza uma camada de abstração para que a lógica principal da aplicação não dependa diretamente de um fornecedor específico. Dessa forma, o modelo utilizado pode ser alterado por meio das variáveis de ambiente.

```mermaid
flowchart LR
    A[Cliente] --> B[API FastAPI]
    B --> C[Rotas de sessões]
    B --> D[Rota de chat]
    C --> E[(SQLite)]
    D --> F[Serviço de LLM]
    F --> G[Gemini]
    F --> H[OpenAI ou API compatível]
    F --> I[Ollama]
    D --> E
```

A estrutura do backend separa as responsabilidades em:

* **Rotas:** recebem e respondem às requisições HTTP.
* **Schemas:** validam os dados de entrada e saída.
* **Services:** concentram as regras de negócio.
* **Repositories:** executam as operações no banco de dados.
* **Providers:** adaptam a comunicação com diferentes modelos de linguagem.
* **Core:** centraliza as configurações da aplicação.

---

## 🛠️ Tecnologias

### 🎨 Frontend

O projeto atualmente não possui uma aplicação frontend. O repositório contém somente a API backend.

### ⚙️ Backend

| Tecnologia    | Utilização                                        |
| ------------- | ------------------------------------------------- |
| Python        | Linguagem principal do projeto                    |
| FastAPI       | Criação das rotas e da API REST                   |
| Uvicorn       | Servidor ASGI utilizado para executar a aplicação |
| Pydantic      | Validação dos dados de entrada e saída            |
| Starlette     | Componentes internos utilizados pelo FastAPI      |
| HTTPX         | Requisições HTTP e suporte aos testes da API      |
| Python Dotenv | Carregamento das variáveis do arquivo `.env`      |

### 🤖 Inteligência Artificial

| Tecnologia            | Utilização                                                             |
| --------------------- | ---------------------------------------------------------------------- |
| Google GenAI SDK      | Comunicação com os modelos Gemini                                      |
| OpenAI Compatible API | Comunicação com a OpenAI e servidores que seguem o mesmo padrão de API |
| Ollama                | Execução e utilização de modelos de linguagem locais                   |
| Camada de providers   | Permite trocar o fornecedor do modelo sem alterar as rotas principais  |

### 🗄️ Banco de dados

| Tecnologia | Utilização                                             |
| ---------- | ------------------------------------------------------ |
| SQLite     | Persistência das sessões e mensagens                   |
| SQL        | Criação e consulta das tabelas `sessions` e `messages` |

### 🧪 Testes

| Tecnologia             | Utilização                                                       |
| ---------------------- | ---------------------------------------------------------------- |
| Pytest                 | Execução dos testes automatizados                                |
| HTTPX                  | Simulação de requisições para a API                              |
| Testes de concorrência | Validação de requisições simultâneas ao chat                     |
| Mocks                  | Testes do serviço de LLM sem depender de chamadas externas reais |

### 🧰 Desenvolvimento e versionamento

| Tecnologia            | Utilização                                      |
| --------------------- | ----------------------------------------------- |
| Git                   | Controle de versão                              |
| GitHub                | Hospedagem e documentação do código             |
| Variáveis de ambiente | Proteção de chaves e configuração dos providers |
| Swagger UI            | Teste e documentação interativa dos endpoints   |
| ReDoc                 | Visualização alternativa da documentação da API |

### 📦 Build e deploy

O repositório possui arquivos `Dockerfile` e `docker-compose.yml`. Entretanto, o estado atual do projeto informa que a execução por Docker ainda não foi validada como funcional.

A aplicação também não possui um ambiente público de deploy configurado.

---

## ✨ Features

### 👥 Gerenciamento de múltiplos usuários

* Identificação de clientes por meio de `client_id`.
* Geração automática de identificadores utilizando UUID.
* Armazenamento do `client_id` em cookie HTTP-only.
* Recuperação das conversas antigas do mesmo cliente.
* Separação do histórico de cada usuário e sessão.

### 💬 Gerenciamento de conversas

* Criação de novas sessões de conversa.
* Geração de um `session_id` exclusivo para cada chat.
* Envio de mensagens para uma sessão específica.
* Persistência das mensagens do usuário.
* Persistência das respostas do assistente.
* Recuperação do histórico completo de uma sessão.
* Listagem das conversas associadas a um cliente.

### 🤖 Integração com modelos de linguagem

* Integração com modelos Gemini.
* Integração com a API da OpenAI.
* Integração com APIs compatíveis com o padrão da OpenAI.
* Integração com modelos locais executados pelo Ollama.
* Escolha do provider por meio do arquivo `.env`.
* Escolha do modelo sem necessidade de alterar o código.
* Montagem do prompt com o histórico da conversa.
* Tratamento amigável de erros durante chamadas externas.
* Registro do tempo gasto nas chamadas ao modelo.

### 🗄️ Persistência

* Banco SQLite criado automaticamente na inicialização.
* Tabela para armazenamento das sessões.
* Tabela para armazenamento das mensagens.
* Recuperação das mensagens por `session_id`.
* Controle de acesso concorrente ao banco.
* Configuração do caminho do banco por variável de ambiente.

### 🧪 Qualidade

* Testes do serviço de LLM.
* Testes das rotas de chat.
* Testes das rotas do backend.
* Testes com mensagens simultâneas.
* Testes de tempo com requisições sequenciais e concorrentes.

### 📚 Documentação automática

* Swagger UI disponibilizado pelo FastAPI.
* ReDoc disponibilizado pelo FastAPI.
* Schemas de entrada e saída documentados automaticamente.

### 🛣️ Endpoints disponíveis

| Método | Endpoint                              | Descrição                                            |
| ------ | ------------------------------------- | ---------------------------------------------------- |
| `GET`  | `/health`                             | Verifica se a API está funcionando                   |
| `POST` | `/api/sessions`                       | Cria uma nova sessão de conversa                     |
| `GET`  | `/api/sessions/me`                    | Lista as sessões do cliente identificado pelo cookie |
| `GET`  | `/api/sessions/clients/{client_id}`   | Lista as sessões de um cliente específico            |
| `GET`  | `/api/sessions/{session_id}/history`  | Recupera o histórico de uma sessão                   |
| `GET`  | `/api/sessions/{session_id}/chat`     | Recupera o chat completo de uma sessão               |
| `POST` | `/api/sessions/{session_id}/messages` | Envia uma mensagem para uma sessão                   |
| `POST` | `/api/chat`                           | Endpoint legado para envio de mensagens              |

---

## ⌨️ Keyboard Shortcuts

Como o projeto atualmente é uma API backend e não possui interface gráfica, não existem atalhos próprios para navegação ou envio de mensagens.

O principal atalho utilizado durante a execução é:

| Atalho     | Ação                                   |
| ---------- | -------------------------------------- |
| `Ctrl + C` | Encerra o servidor Uvicorn no terminal |

Caso um frontend seja desenvolvido futuramente, os seguintes atalhos podem ser implementados:

| Atalho sugerido         | Ação futura                       |
| ----------------------- | --------------------------------- |
| `Ctrl + Enter`          | Enviar uma mensagem               |
| `Ctrl + N`              | Criar uma nova conversa           |
| `Ctrl + K`              | Pesquisar conversas               |
| `Esc`                   | Fechar menus ou caixas de diálogo |
| `Ctrl + Shift + Delete` | Limpar a conversa atual           |

> Os atalhos da segunda tabela são apenas sugestões e ainda não estão implementados.

---

## 🧭 O Processo

### 1. Planejamento

O desenvolvimento começou com a definição do objetivo principal: criar uma API que permitisse gerenciar diferentes usuários, sessões e históricos de conversa.

Também foram definidas as principais responsabilidades do sistema:

* Criar sessões.
* Identificar clientes.
* Armazenar mensagens.
* Recuperar históricos.
* Integrar a API com modelos de linguagem.
* Permitir a troca do fornecedor de IA por configuração.

### 2. Desenvolvimento

A aplicação foi organizada em camadas para evitar que toda a lógica ficasse concentrada nas rotas.

As rotas recebem as requisições, os schemas validam os dados, os serviços executam as regras de negócio e os repositórios realizam as operações no SQLite.

Também foi criada uma camada de providers. Essa camada permite que o serviço de chat utilize Gemini, OpenAI, APIs compatíveis ou Ollama sem precisar conhecer os detalhes de implementação de cada fornecedor.

### 3. Persistência

Foram criadas duas tabelas principais:

* `sessions`: armazena os identificadores dos clientes e das conversas.
* `messages`: armazena as mensagens enviadas pelo usuário e as respostas do assistente.

O banco é inicializado automaticamente quando a aplicação é iniciada.

### 4. Testes

Os testes foram desenvolvidos com Pytest e incluem:

* Validação das rotas do backend.
* Testes do serviço responsável pela comunicação com o LLM.
* Simulação de respostas dos providers.
* Validação do tratamento de erros.
* Requisições simultâneas.
* Medição do comportamento em chamadas sequenciais e concorrentes.

### 5. Versionamento

O código foi versionado com Git e publicado no GitHub, permitindo acompanhar as alterações e manter o projeto disponível para consulta.

### 6. Revisão

Nesta versão, a revisão foi concentrada na organização das responsabilidades, na validação dos endpoints, na documentação automática do FastAPI e na execução dos testes.

O repositório ainda não apresenta um fluxo documentado de revisão utilizando Pull Requests.

### 7. Deploy

A aplicação ainda não foi publicada em um servidor externo.

Os arquivos para utilização do Docker estão presentes, mas ainda precisam ser revisados e validados antes de serem considerados uma opção oficial de execução e deploy.

---

## 🎓 O Que Eu Aprendi

Durante o desenvolvimento deste projeto, pude aprender e praticar:

* Criação de APIs REST utilizando FastAPI.
* Organização de um backend em rotas, schemas, services e repositories.
* Validação de dados com Pydantic.
* Criação e gerenciamento de sessões com UUID.
* Utilização de cookies HTTP-only para identificar clientes.
* Persistência de dados com Python e SQLite.
* Criação de tabelas e consultas SQL.
* Armazenamento e recuperação do histórico de conversas.
* Integração com APIs de modelos de linguagem.
* Utilização do Google GenAI SDK.
* Comunicação com APIs compatíveis com a OpenAI.
* Integração com modelos locais executados pelo Ollama.
* Aplicação do padrão de abstração por meio de providers.
* Configuração de aplicações com variáveis de ambiente.
* Proteção de chaves de API utilizando arquivos `.env`.
* Tratamento de erros em serviços externos.
* Registro de métricas de tempo das chamadas ao LLM.
* Criação de testes automatizados com Pytest.
* Utilização de mocks para testar integrações externas.
* Teste de requisições concorrentes.
* Documentação automática com Swagger UI e ReDoc.
* Versionamento de código com Git e GitHub.
* Estruturação do código para facilitar manutenção, revisão e colaboração com outros desenvolvedores.

O projeto também reforçou a importância de separar responsabilidades. Essa organização permite que diferentes partes do sistema sejam alteradas sem causar grandes impactos nas demais.

---

## 🚀 Como Ele Pode Ser Melhorado

### 🔐 Autenticação e segurança

* Implementar autenticação com JWT.
* Associar as sessões a usuários autenticados.
* Impedir que um cliente consulte sessões pertencentes a outro usuário.
* Adicionar autorização aos endpoints.
* Restringir as origens permitidas pelo CORS em produção.
* Implementar rate limiting.
* Validar e limitar o tamanho das mensagens.
* Adicionar proteção contra abuso da API.

### 🧠 Inteligência Artificial

* Implementar um pipeline RAG.
* Permitir o envio e processamento de documentos.
* Criar prompts de sistema configuráveis.
* Adicionar parâmetros de inferência, como temperatura e limite de tokens.
* Permitir streaming das respostas.
* Criar fallback automático entre diferentes providers.
* Registrar o consumo estimado de tokens.
* Adicionar limites de uso por cliente.

### 🗄️ Banco de dados

* Migrar do SQLite para PostgreSQL em produção.
* Adicionar uma ferramenta de migrations.
* Criar relacionamentos e restrições adicionais entre sessões e mensagens.
* Implementar paginação do histórico.
* Adicionar exclusão e renomeação de conversas.
* Armazenar a data e a hora de cada mensagem.
* Criar índices para melhorar o desempenho das consultas.

### 🖥️ Interface

* Desenvolver uma aplicação frontend.
* Criar uma tela de listagem das conversas.
* Permitir iniciar, renomear e excluir chats.
* Exibir respostas em streaming.
* Implementar os atalhos sugeridos.
* Adicionar suporte a Markdown nas respostas.

### 🧪 Testes e qualidade

* Aumentar a cobertura dos testes.
* Criar testes de integração para cada provider.
* Adicionar análise estática e formatação automática.
* Criar testes de carga.
* Adicionar validação automática em cada Pull Request.

### 📦 Infraestrutura

* Corrigir e validar o Dockerfile e o Docker Compose.
* Criar um pipeline de CI/CD.
* Publicar a API em um ambiente de homologação.
* Configurar logs estruturados.
* Adicionar monitoramento de erros e desempenho.
* Criar ambientes separados para desenvolvimento, testes e produção.

---

## ▶️ Como Iniciar o Projeto

### Pré-requisitos

Antes de iniciar, tenha instalado:

* Git.
* Python 3.12 ou uma versão compatível.
* `pip`.
* Uma chave de API para o provider escolhido, quando necessária.
* Ollama, caso deseje utilizar um modelo local.

Não é necessário instalar Node.js, pois o projeto não possui frontend.

### 1. Clonar o repositório

```bash
git clone https://github.com/viniciusbtech/API-para-um-chatbot-multiusario.git
cd API-para-um-chatbot-multiusario
```

### 2. Criar o ambiente virtual

#### Windows — PowerShell

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

Caso o PowerShell bloqueie a execução do script de ativação:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.venv\Scripts\Activate.ps1
```

#### Windows — Prompt de Comando

```bat
python -m venv .venv
.venv\Scripts\activate.bat
```

#### Linux e macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Instalar as dependências

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Criar o arquivo de variáveis de ambiente

#### Windows — PowerShell

```powershell
Copy-Item .env.example .env
```

#### Windows — Prompt de Comando

```bat
copy .env.example .env
```

#### Linux e macOS

```bash
cp .env.example .env
```

Depois, abra o arquivo `.env` e configure as variáveis:

```env
LLM_PROVIDER=gemini
LLM_MODEL=gemini-3.5-flash
LLM_API_KEY=sua_chave_real
LLM_BASE_URL=
DATABASE_URL=sqlite:///./data/app.sqlite3
```

> Nunca envie o arquivo `.env` com uma chave real para o GitHub.

### 5. Configurar o provider

#### Gemini

```env
LLM_PROVIDER=gemini
LLM_MODEL=gemini-3.5-flash
LLM_API_KEY=sua_chave_real
LLM_BASE_URL=
```

#### Ollama

Certifique-se de que o Ollama esteja instalado e em execução.

```env
LLM_PROVIDER=ollama
LLM_MODEL=llama3.1
LLM_API_KEY=
LLM_BASE_URL=http://localhost:11434
```

O projeto também reconhece os providers `openai` e `openai_compatible`. Nesses casos, informe uma chave, um modelo e, quando necessário, a URL-base compatível com o provider utilizado.

### 6. Configurar o banco de dados

Não existe um comando separado de migrations no estado atual do projeto.

O SQLite é criado automaticamente quando a aplicação é iniciada. Por padrão, o arquivo será armazenado em:

```text
data/app.sqlite3
```

A localização pode ser alterada pela variável:

```env
DATABASE_URL=sqlite:///./data/app.sqlite3
```

### 7. Executar a API

```bash
uvicorn app.main:app --reload
```

A API ficará disponível em:

```text
http://127.0.0.1:8000
```

### 8. Verificar se a API está funcionando

Abra no navegador:

```text
http://127.0.0.1:8000/health
```

Ou utilize o terminal:

```bash
curl http://127.0.0.1:8000/health
```

Resposta esperada:

```json
{
  "status": "ok",
  "message": "Api funcionando corretamente"
}
```

### 9. Acessar a documentação

Swagger UI:

```text
http://127.0.0.1:8000/docs
```

ReDoc:

```text
http://127.0.0.1:8000/redoc
```

### 10. Executar os testes

Para executar todos os testes:

```bash
python -m pytest
```

Para executar os testes exibindo mais detalhes:

```bash
python -m pytest -v
```

Para executar somente os testes do serviço de LLM:

```bash
python -m pytest tests/test_llm_service.py -v
```

Para executar somente os testes da rota de chat:

```bash
python -m pytest tests/test_chat_route.py -v
```

Para executar somente os testes de concorrência:

```bash
python -m pytest tests/test_chat_concurrency.py -v
```

### 11. Encerrar a aplicação

No terminal em que o Uvicorn está sendo executado, utilize:

```text
Ctrl + C
```



