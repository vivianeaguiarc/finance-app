
# Finance App — API REST de Gestão Financeira Pessoal

![Node.js](https://img.shields.io/badge/Node.js-20-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-6-2D3748?logo=prisma&logoColor=white)
![Jest](https://img.shields.io/badge/Tests-Jest%20%2B%20Supertest-C21325?logo=jest&logoColor=white)

API REST para controle financeiro pessoal. Cada usuário registra ganhos, despesas e investimentos, consulta o saldo por período e acompanha os próprios gastos.

| Recurso | Link |
| --- | --- |
| **Swagger (produção)** | [finance-app-i600.onrender.com/docs](https://finance-app-i600.onrender.com/docs/) |
| **Swagger (local)** | [localhost:3000/docs](http://localhost:3000/docs) |
| **Repositório** | [github.com/vivianeaguiarc/finance-app](https://github.com/vivianeaguiarc/finance-app) |

---

## Origem do projeto

A base deste projeto foi desenvolvida durante a **Formação Full Stack Node.js do Full Stack Club** (outubro, novembro e dezembro de 2025): cadastro e login de usuários, CRUD de transações, saldo, testes com Jest, documentação Swagger e pipeline de CI.

Depois do curso, o projeto foi evoluído com: padronização de respostas e erros, paginação e filtros, testes de integração, logs estruturados, health check, cache com Redis, rotação de refresh token, categorias, transações recorrentes e parceladas, orçamentos mensais, dashboard e relatórios exportáveis.

---

## Status atual

| Ambiente | Situação |
| --- | --- |
| **Código (branch `main`)** | Contém todas as funcionalidades descritas neste README |
| **Produção (Render)** | Executa uma versão anterior, com **usuários e transações** apenas. Os módulos de health check, categorias, orçamentos, dashboard e relatórios ainda não foram publicados. |

---

## Funcionalidades

| Área | O que está implementado |
| --- | --- |
| **Usuários** | Cadastro, login, consulta, atualização e exclusão do próprio perfil (`/me`) |
| **Autenticação** | Access token JWT + refresh token com rotação, logout e logout de todas as sessões |
| **Transações** | Criar, listar, atualizar e excluir lançamentos dos tipos `EARNING`, `EXPENSE` e `INVESTMENT` |
| **Listagem** | Paginação (`page`, `limit` até 100), filtros por tipo, período e valor (`minAmount`, `maxAmount`), ordenação por `date`, `amount` ou `createdAt` |
| **Saldo** | Totais de ganhos, despesas e investimentos por período, com percentuais |
| **Categorias** | Criar e listar categorias do usuário (edição e exclusão ainda não implementadas) |
| **Transações recorrentes** | Gera as ocorrências semanais, mensais ou anuais de um lançamento até uma data final |
| **Compras parceladas** | Divide um valor total em N parcelas mensais |
| **Orçamento mensal** | Limite de gasto por categoria, mês e ano, com status `safe`, `warning` (a partir de 80%) e `exceeded` (acima de 100%) |
| **Dashboard** | Totais, maiores valores, médias e agrupamentos por categoria, mês e tipo |
| **Relatórios** | Exportação em JSON, CSV ou PDF, com limite de 5.000 transações por relatório |
| **Health check** | `GET /health` com status da API e da conexão com o banco |
| **Documentação** | Swagger UI em `/docs` |

As transações recorrentes e parceladas são gravadas dentro de **uma única transação do banco**: se uma ocorrência falhar, nenhuma é gravada.

---

## Tecnologias

| Camada | Stack |
| --- | --- |
| Runtime | Node.js 20 |
| Framework | Express 5 |
| Banco de dados | PostgreSQL 16 |
| ORM | Prisma 6 |
| Validação | Zod |
| Autenticação | jsonwebtoken, bcrypt |
| Segurança | Helmet, CORS, express-rate-limit |
| Cache | Redis (ioredis), com fallback em memória |
| Logs | Pino, pino-http |
| PDF | PDFKit |
| Testes | Jest, Supertest |
| Documentação | Swagger UI (OpenAPI 2.0) |
| Infra local | Docker Compose |
| CI/CD | GitHub Actions |
| Deploy | Render |
| Qualidade | ESLint, Prettier, Husky, lint-staged, commitlint |

---

## Arquitetura

O código é organizado em camadas, e cada requisição percorre este caminho:

```mermaid
flowchart LR
    A[HTTP Request] --> B[Routes]
    B --> C[Middlewares]
    C --> D[Controller]
    D --> E[Service / Use case]
    E --> F[Repository]
    F --> G[Prisma Client]
    G --> H[(PostgreSQL)]
```

| Camada | Responsabilidade |
| --- | --- |
| **Routes** | Define as rotas HTTP de cada módulo |
| **Middlewares** | Autenticação JWT, rate limit, request ID, logs e tratamento de erros |
| **Controllers** | Recebem a requisição, validam a entrada e montam a resposta HTTP |
| **Use cases / Services** | Regras de negócio |
| **Repositories** | Acesso ao banco via Prisma |
| **Adapters** | Bibliotecas externas: bcrypt, JWT, UUID e Redis |

Os módulos ficam em `src/modules/`: `auth`, `users`, `transactions`, `categories`, `budgets`, `dashboard`, `reports` e `health`.

> As pastas `src/controllers/`, `src/use-cases/`, `src/repositories/` e `src/factories/` são da estrutura original do projeto. Os módulos novos reutilizam essas implementações. A unificação em uma única estrutura ainda não foi concluída.

---

## Segurança

| Prática | Implementação |
| --- | --- |
| Autenticação | Middleware `auth` nas rotas protegidas (`Authorization: Bearer <token>`) |
| Acesso aos dados | O usuário é identificado pelo token. Atualizar ou excluir transação de outro usuário retorna `403`. |
| Senhas | Armazenadas com hash bcrypt e nunca retornadas nas respostas |
| Rate limit | Global: 300 requisições a cada 15 minutos. Cadastro, login e refresh: 20 a cada 15 minutos. |
| Validação | Zod no body e nos query params. Parâmetros não previstos são rejeitados. |
| Headers e CORS | Helmet; origens permitidas definidas por `FRONTEND_URL` |
| Login | Mensagem genérica para credenciais inválidas |

---

## Autenticação e sessões

| Aspecto | Funcionamento |
| --- | --- |
| Access token | JWT com expiração curta (`JWT_ACCESS_EXPIRES_IN`) |
| Refresh token | Guardado no banco apenas como hash bcrypt, na tabela de sessões |
| Rotação | Cada uso do refresh token invalida o anterior e gera um novo par |
| Reuso | Se um refresh token já revogado for usado de novo, **todas** as sessões do usuário são revogadas |
| Logout | `POST /api/users/logout` encerra a sessão atual; `POST /api/users/logout-all` encerra todas |

---

## Cache

Usa Redis quando `REDIS_URL` está definida. Sem Redis, usa cache em memória e a API continua funcionando.

| Endpoint | Tempo de cache |
| --- | --- |
| `GET /api/users/me/balance` | 120 s |
| `GET /api/transactions/me` | 60 s |
| `GET /api/dashboard` | 60 s |

O cache é separado por usuário. Ele é apagado quando o usuário cria, atualiza ou exclui uma transação (inclusive recorrentes e parceladas) ou cria um orçamento.

---

## Observabilidade

- **Logs estruturados** em JSON com Pino. Senhas, tokens e o header `Authorization` não são registrados.
- **Request ID**: cada requisição recebe um `X-Request-Id`, devolvido no header da resposta e incluído nos logs.
- **Health check**: `GET /health` responde `200` com o banco conectado e `503` (`degraded`) quando o banco está indisponível.

---

## Endpoints

### Autenticação (público)

| Método | Rota | Descrição |
| --- | --- | --- |
| `POST` | `/api/users` | Cadastro |
| `POST` | `/api/users/login` | Login |
| `POST` | `/api/users/refresh-token` | Renovar tokens |
| `POST` | `/api/users/logout` | Encerrar a sessão atual |
| `POST` | `/api/users/logout-all` | Encerrar todas as sessões (requer token) |

### Usuário (autenticado)

| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/api/users/me` | Perfil |
| `PATCH` | `/api/users/me` | Atualizar perfil |
| `DELETE` | `/api/users/me` | Excluir conta |
| `GET` | `/api/users/me/balance` | Saldo no período (`from`, `to`) |

### Transações (autenticado)

| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/api/transactions/me` | Listar, com paginação e filtros |
| `POST` | `/api/transactions/me` | Criar |
| `PATCH` | `/api/transactions/me/:transactionId` | Atualizar |
| `DELETE` | `/api/transactions/me/:transactionId` | Excluir |
| `POST` | `/api/transactions/me/recurring` | Criar série recorrente |
| `GET` | `/api/transactions/me/recurring` | Listar séries recorrentes |
| `POST` | `/api/transactions/me/installments` | Criar compra parcelada |

`GET /api/transactions` e `POST /api/transactions` são aliases da listagem e da criação.

### Categorias, orçamentos, dashboard e relatórios (autenticado)

| Método | Rota | Descrição |
| --- | --- | --- |
| `POST` | `/api/categories` | Criar categoria |
| `GET` | `/api/categories` | Listar categorias |
| `POST` | `/api/budgets` | Criar orçamento mensal |
| `GET` | `/api/budgets` | Listar orçamentos |
| `GET` | `/api/budgets/status` | Status dos orçamentos no mês (`month`, `year`) |
| `GET` | `/api/dashboard` | Métricas (`startDate`/`endDate` ou `month`/`year`, `type`, `categoryId`) |
| `GET` | `/api/reports/financial` | Relatório (`format=json`, `csv` ou `pdf`) |

### Status

| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/` | Status simples e links |
| `GET` | `/health` | API, uptime e banco de dados |

---

## Formato das respostas

**Sucesso**
```json
{
    "success": true,
    "message": "Transactions retrieved successfully",
    "data": []
}
```

**Erro**
```json
{
    "success": false,
    "message": "Resource not found.",
    "code": "NOT_FOUND"
}
```

---

## Como rodar localmente

### Com Docker (API + PostgreSQL + Redis)

Requisitos: Docker e a porta 3000 livre.

```bash
git clone https://github.com/vivianeaguiarc/finance-app.git
cd finance-app
npm run docker:up      # build, migrations e API
npm run docker:logs    # acompanhar os logs
npm run docker:down    # parar
```

### Sem Docker para a API

```bash
git clone https://github.com/vivianeaguiarc/finance-app.git
cd finance-app
npm install                          # também executa prisma generate
cp .env.example .env                 # ajuste os valores
docker compose up -d postgres redis  # banco e cache
npm run migrations
npm run dev
```

- API: http://localhost:3000
- Swagger: http://localhost:3000/docs
- Health check: http://localhost:3000/health

---

## Variáveis de ambiente

| Variável | Descrição |
| --- | --- |
| `NODE_ENV` | `development`, `test` ou `production` |
| `PORT` | Porta HTTP (o Render define automaticamente) |
| `DATABASE_URL` | Conexão com o PostgreSQL |
| `JWT_ACCESS_SECRET` | Segredo do access token |
| `JWT_ACCESS_EXPIRES_IN` | Expiração do access token (ex.: `15m`) |
| `JWT_REFRESH_EXPIRES_IN` | Expiração do refresh token (ex.: `7d`) |
| `FRONTEND_URL` | Origem permitida no CORS |
| `REDIS_URL` | Conexão com o Redis (opcional) |

Nunca faça commit de arquivos `.env` com valores reais.

---

## Testes

Testes unitários e de integração com **Jest** e **Supertest**.

Os testes de integração cobrem: autenticação, transações (incluindo acesso a dados de outro usuário), dashboard, relatórios e fluxos financeiros. Também há testes para o contrato do Swagger, cache, logs e rate limit.

```bash
npm run docker:test:up       # banco de testes (porta 5434)
cp env.test.example .env.test
npm run migrations:test
npm test                     # todos os testes
npm run test:ci              # com cobertura
```

Os testes de integração recusam rodar contra um banco de produção.

---

## CI/CD

O workflow do GitHub Actions roda em todo push:

1. **check**: ESLint, Prettier, migrations em um PostgreSQL de teste e todos os testes
2. **migrate** (apenas na `main`): aplica as migrations no banco de produção
3. **deploy**: aciona o deploy no Render

---

## Roadmap

- [ ] Publicar em produção os módulos novos (health check, categorias, orçamentos, dashboard e relatórios)
- [ ] Editar e excluir categorias
- [ ] Endpoint `GET /api/transactions/me/:transactionId`
- [ ] Unificar as pastas da estrutura original nos módulos
- [ ] Frontend consumindo a API

---

## Autora

**Viviane Aguiar**
Juiz de Fora – MG, Brasil
[LinkedIn](https://www.linkedin.com/in/vivianeaguiarc)

---

## Licença

Projeto educacional e de portfólio.
