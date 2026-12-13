# BNCC Backend API

API em FastAPI e MongoDB para questões alinhadas à BNCC, com login, registro de resultados e log de consumo.

![Python 3.11+](https://img.shields.io/badge/Python-3.11+-3776ab?logo=python&logoColor=white)
![FastAPI 0.104](https://img.shields.io/badge/FastAPI-0.104-009688?logo=fastapi&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47a248?logo=mongodb&logoColor=white)

![Documentação Swagger da API com as rotas de questões, autenticação, logs e resultados](docs/images/swagger.png)

[Ver outros projetos no hub](https://skti-dev.github.io/portfolio-vue-3/)

## Sobre

É o backend do app [bncc-frontend](https://github.com/skti-dev/bncc-frontend). Para rodar, você precisa de um cluster MongoDB (o código conecta por `mongodb+srv`, como no MongoDB Atlas) e de uma chave para assinar os tokens.

| Facilidade de uso | Status |
|---|---|
| Baixa e instala | Funcional |

## Funcionalidades

- Login com e-mail e senha (hash bcrypt) e token JWT.
- Cadastro e consulta de questões, com paginação, filtro por disciplina e ano e ordem embaralhada.
- Registro e consulta de resultados, com cálculo do percentual de acerto.
- Log de cada consumo na coleção `LOGS`, com rota de consulta.
- Documentação interativa em `/docs`.

## Como usar

### Rodar localmente

Requisitos: [Python](https://www.python.org/) 3.11 ou 3.12, pip e um cluster MongoDB.

```bash
git clone https://github.com/skti-dev/bncc-backend.git
cd bncc-backend
python -m venv .venv
source .venv/bin/activate   # no Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env        # preencha os valores
uvicorn main:app --reload
```

A API fica em http://localhost:8000 e a documentação em http://localhost:8000/docs.

| Comando | O que faz |
|---|---|
| `uvicorn main:app --reload` | Servidor de desenvolvimento |
| `python main.py` | Servidor em `0.0.0.0:8000` |
| `python scripts/generate_hashed_cpfs.py entrada.json saida.json` | Gera hashes de senha para carregar usuários |
| `streamlit run scripts/streamlit_generate.py` | O mesmo, com interface |

Não há rota de cadastro: os usuários são inseridos direto na coleção `USUARIOS`, com `email` e `senha` (hash). O app também lê `metadata.ano` para escolher as questões.

### Autenticação

Faça `POST /auth/login` com `email` e `senha` e envie o `access_token` recebido no cabeçalho `Authorization: Bearer <token>`. Só `/`, `/health`, `/auth/login`, `/auth/logout` e a documentação dispensam o token.

### Rotas

| Rota | O que faz |
|---|---|
| `GET /` e `GET /health` | Estado da API e do banco |
| `POST /auth/login`, `GET /auth/me`, `POST /auth/logout` | Sessão |
| `GET /questoes`, `GET /questoes/{id}` | Lista e consulta questões |
| `POST /questoes/adicionar` | Cadastra uma questão ([exemplo](examples/questoes_adicionar.json)) |
| `PUT /resultados`, `GET /resultados`, `GET /resultados/{id}` | Resultados |
| `GET /logs` | Logs de consumo |

## Configuração

```bash
cp .env.example .env
```

| Variável | Obrigatória | Para que serve |
|---|---|---|
| `MONGODB_USER` | Sim | Usuário do banco |
| `MONGODB_PASS` | Sim | Senha do banco |
| `MONGODB_HOST` | Sim | Endereço do cluster |
| `DATABASE_NAME` | Sim | Nome do banco |
| `SECRET_KEY` | Sim | Assinatura dos tokens JWT |
| `ALGORITHM` | Não | Algoritmo do JWT (padrão: `HS256`) |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Não | Validade do token (padrão: 60) |

As origens liberadas no CORS ficam em `main.py`.

## Stack

- [FastAPI](https://fastapi.tiangolo.com/) e Uvicorn
- [MongoDB](https://www.mongodb.com/) com PyMongo e Motor
- Pydantic 2
- PyJWT e bcrypt

## Estrutura

```
main.py          # aplicação, CORS e middleware de log e autenticação
connection.py    # conexão com o MongoDB
config/          # variáveis e nomes das coleções
routers/         # rotas
services/        # regras de negócio
models/          # modelos Pydantic
dependencies/    # usuário autenticado
scripts/         # geração de hashes de senha
examples/        # exemplos de payload
```

## Créditos e avisos

- Projeto escolar feito em grupo na organização [projcdv1-cmd](https://github.com/projcdv1-cmd). Este repositório é um fork de [projcdv1-cmd/bncc-backend](https://github.com/projcdv1-cmd/bncc-backend).
- Habilidades: [Base Nacional Comum Curricular](https://basenacionalcomum.mec.gov.br/) (MEC). Projeto independente, sem vínculo com o MEC.

## Licença

A licença deste projeto está sendo definida com os coautores. Por enquanto não há arquivo `LICENSE`.

---

Feito por [Augusto Seabra](https://github.com/skti-dev) · parte do [hub de projetos](https://skti-dev.github.io/portfolio-vue-3/)
