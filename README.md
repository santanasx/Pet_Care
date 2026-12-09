# 🐾 PetCare — Sistema de Pet Shop e Agendamento de Serviços

Sistema completo de gestão para Pet Shop desenvolvido para a disciplina **Desenvolvimento de Sistemas** (UniCEUB — Prof. Daniel Lim-Apo).

**Integrantes da Dupla:**
- Arthur Santana Rufino Gonçalves
- Enzo Reis Araujo

---

## 🛠️ Tecnologias e Arquitetura

O projeto segue uma arquitetura modular em camadas separando persistência, regras de negócio, roteadores REST e interface web:

- **Backend:** Python 3, FastAPI, Uvicorn
- **Banco de Dados:** PostgreSQL 15 (container Docker na porta `5433`) com driver `psycopg2`
- **Autenticação:** Bearer Token (`secrets.token_hex`) com expiração em UTC e hash de senhas via `bcrypt`
- **Documentação da API:** Swagger UI (`/docs`) e ReDoc (`/redoc`)
- **Frontend:** HTML5, CSS3 e JavaScript puro (Fetch API)
- **Testes Automatizados:** Pytest + FastAPI TestClient

---

## 📂 Estrutura do Projeto

```text
Pet_Care/
├── backend/
│   ├── database/
│   │   ├── database.py      # Configuração da conexão PostgreSQL
│   │   └── models.py        # Modelos de validação Pydantic
│   ├── routers/
│   │   ├── auth.py          # Endpoints de autenticação, login e bloqueio por tentativas
│   │   ├── tutores.py       # CRUD completo de Tutores
│   │   └── pets.py          # CRUD completo de Pets
│   └── main.py              # Ponto de entrada FastAPI, CORS e Handlers de Erro
├── frontend/
│   ├── css/style.css        # Estilização da interface
│   ├── html/                # Telas (login.html, index.html, admin.html)
│   └── js/                  # Integração com a API (api.js, login.js, index.js, admin.js)
├── tests/
│   └── test_api.py          # Suíte de testes automatizados (Pytest)
├── banco.sql                # Script de criação e carga inicial do banco
├── docker-compose.yml       # Orquestração do container PostgreSQL
├── requirements.txt         # Dependências Python
└── README.md                # Documentação do projeto