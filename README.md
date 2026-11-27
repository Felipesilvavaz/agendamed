# AgendaMed

Sistema web para organizar cuidados de saúde: medicamentos, consultas, exames e anotações médicas em um só lugar.

**Autor:** Felipe da Silva Vaz — Análise e Desenvolvimento de Sistemas, UniFil (Londrina-PR)

## Links

| O quê | Endereço |
|---|---|
| Aplicação (frontend) | https://agendamed-frontend.onrender.com |
| API (backend) e documentação Swagger | https://agendamed-backend.onrender.com/docs |
| Portfólio (GitHub Pages) | https://felipesilvavaz.github.io/agendamed |
| Repositório | https://github.com/Felipesilvavaz/agendamed |

> **Atenção:** a hospedagem é gratuita (Render). Depois de um tempo sem uso, o serviço hiberna e a primeira requisição pode levar 50 segundos ou mais. Abra o link do backend (`/docs`) e aguarde carregar antes de usar o app.

## Funcionalidades

- Cadastro, login e logout de usuário (autenticação por JWT, senhas com bcrypt).
- Medicamentos: cadastro, listagem, edição e exclusão.
- Compromissos: consultas e exames, com data, hora, local e observações.
- Anotações médicas livres.
- Notificações.
- Painel inicial com resumo.
- Rotas protegidas: sem login, a página de dados não abre.

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Frontend | React 18, React Router, Axios |
| Backend | Python 3.11, FastAPI, Uvicorn |
| Banco de dados | PostgreSQL |
| ORM | SQLAlchemy 2.0 |
| Autenticação | JWT (python-jose) e bcrypt |
| Hospedagem | Render (frontend, backend e banco como serviços separados) |

Fluxo: navegador → frontend (React) → API (FastAPI) → PostgreSQL.

## Estrutura do repositório

```
agendamed/
├── backend/            API FastAPI
│   ├── main.py         app, rotas e CORS
│   ├── models.py       modelos SQLAlchemy, engine e criar_tabelas()
│   ├── services.py     regras de negócio
│   ├── auth.py         criação e validação de token JWT
│   └── requirements.txt
├── frontend/           aplicação React
│   └── src/            páginas, componentes, contexto de login e serviço de API
├── docs/
│   └── index.html      página do GitHub Pages (diagramas e informações do projeto)
└── render.yaml         configuração de deploy no Render
```

## Variáveis de ambiente

| Variável | Onde | Função |
|---|---|---|
| `DATABASE_URL` | backend | Conexão com o PostgreSQL, no formato `postgresql://usuario:senha@host:5432/banco` |
| `SECRET_KEY` | backend | Chave usada para assinar os tokens JWT. Em produção, use um valor próprio e secreto |
| `REACT_APP_API_URL` | frontend | Endereço da API, com `https://` (ou `http://localhost:8000` em desenvolvimento). Se não for definida, o padrão é `http://localhost:8000` |

Nunca publique a `DATABASE_URL` real no repositório. Use variáveis de ambiente.

## Como executar localmente

Pré-requisitos: Python 3.11, Node.js (LTS), PostgreSQL acessível e Git.

### 1. Backend

```bash
git clone https://github.com/Felipesilvavaz/agendamed.git
cd agendamed/backend
python -m venv .venv
# Windows: .venv\Scripts\activate    |   Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
```

Defina a variável `DATABASE_URL` (exemplo: `postgresql://usuario:senha@localhost:5432/agendamed`) e rode:

```bash
uvicorn main:app --reload
```

- API: http://localhost:8000
- Documentação Swagger: http://localhost:8000/docs

As tabelas são criadas automaticamente na primeira inicialização.

### 2. Frontend

Em outro terminal:

```bash
cd agendamed/frontend
npm install
npm start
```

A aplicação abre em http://localhost:3000. Se a API não estiver em `http://localhost:8000`, defina `REACT_APP_API_URL` antes de rodar `npm start`.

## Como publicar no Render

1. **Banco:** New → PostgreSQL (nome `agendamed-db`, região Oregon, plano Free). Copie a **Internal Database URL**.
2. **Backend:** New → Web Service, pasta raiz `backend`, build `pip install -r requirements.txt`, start `uvicorn main:app --host 0.0.0.0 --port $PORT`. Em **Environment**, defina `DATABASE_URL` (Internal URL) e `SECRET_KEY`.
3. **Frontend:** New → Web Service, pasta raiz `frontend`, build `npm install && npm run build`, start `npx serve -s build -l $PORT`. Defina `REACT_APP_API_URL` com a URL do backend.
4. Confirme no log do backend: `Application startup complete` e `Your service is live`.
5. Valide em `/docs` do backend e no endereço do frontend.

O banco novo começa vazio: cadastre o usuário de novo.

**Observação:** bancos PostgreSQL do plano gratuito do Render expiram após um período limitado. Se o backend voltar a falhar com erro de conexão, confira primeiro se o banco ainda existe no painel e, se não existir, recrie-o seguindo os passos acima.

## Roteiro rápido de teste

**Na API (`/docs`):**
1. `POST /auth/registro`: criar usuário.
2. `POST /auth/login`: copiar o token.
3. Botão **Authorize**: colar o token.
4. `GET /auth/me`: deve retornar o usuário logado.
5. `POST` e `GET` em `/medicamentos`.

**No frontend:**
1. Cadastro → login → cadastro, edição e exclusão de medicamento → cadastro de consulta ou exame → logout.
2. Login com senha errada (deve mostrar erro) e acesso a página protegida sem login (deve pedir login).

## Problemas conhecidos e soluções

| Problema | Causa | Solução |
|---|---|---|
| Backend com erro `SSL connection has been closed unexpectedly` | Uso da External URL de um banco removido | Criar novo banco e usar a Internal URL em `DATABASE_URL` |
| Incompatibilidade de Python ou dependências | Versão padrão do Python no Render | `.python-version` com `3.11.9` e versões fixas no `requirements.txt` |
| Erro com hash de senha | Conflito entre `passlib` e `bcrypt` | `auth.py` usa `bcrypt` diretamente |
| Primeira requisição lenta | Hibernação do plano gratuito | Abrir a URL do backend alguns minutos antes do uso |

## Autor

Felipe da Silva Vaz — UniFil, Londrina-PR.
