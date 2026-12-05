# Be The Hero - Backend 🚀

[![Node.js Version](https://img.shields.io/badge/node-%3E%3D14.0.0-brightgreen.svg)](https://nodejs.org/)
[![Express Version](https://img.shields.io/badge/express-4.17.1-lightgrey.svg)](https://expressjs.com/)
[![SQLite](https://img.shields.io/badge/SQLite-3-blue.svg)](https://www.sqlite.org/)
[![Knex.js](https://img.shields.io/badge/Knex.js-0.20.13-red.svg)](http://knexjs.org/)
[![Jest](https://img.shields.io/badge/Jest-25.2.3-brightgreen.svg)](https://jestjs.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

API RESTful para o projeto **Be The Hero**, construída com Node.js, Express, SQLite e Knex.js.

---

## 📋 Índice

- [Funcionalidades](#-funcionalidades)
- [Tecnologias](#-tecnologias)
- [Arquitetura](#-arquitetura)
- [Endpoints da API](#-endpoints-da-api)
- [Banco de Dados](#-banco-de-dados)
- [Como Executar](#-como-executar)
- [Testes](#-testes)
- [Deploy](#-deploy)
- [Variáveis de Ambiente](#-variáveis-de-ambiente)
- [Estrutura do Projeto](#-estrutura-do-projeto)

---

## ✨ Funcionalidades

- ✅ **CRUD de ONGs** - Cadastro e listagem de organizações
- ✅ **Autenticação por ID** - Login simples via ID da ONG
- ✅ **CRUD de Casos (Incidents)** - Criação, listagem paginada e exclusão
- ✅ **Perfil da ONG** - Listagem de casos de uma ONG específica
- ✅ **Validação de Dados** - Validação robusta com Celebrate/Joi
- ✅ **CORS Habilitado** - Pronto para consumo por frontend/mobile
- ✅ **Testes Automatizados** - Testes de integração com Jest + Supertest

---

## 🛠️ Tecnologias

| Tecnologia | Versão | Descrição |
|------------|--------|-----------|
| **Node.js** | >= 14.0.0 | Runtime JavaScript |
| **Express** | 4.17.1 | Framework web minimalista |
| **SQLite3** | 4.1.1 | Banco de dados embarcado |
| **Knex.js** | 0.20.13 | Query builder SQL |
| **Celebrate** | 12.0.1 | Validação com Joi para Express |
| **CORS** | 2.8.5 | Cross-Origin Resource Sharing |
| **Jest** | 25.2.3 | Framework de testes |
| **Supertest** | 4.0.2 | Testes de integração HTTP |
| **Nodemon** | 2.0.2 | Hot reload em desenvolvimento |

---

## 🏗️ Arquitetura

```mermaid
graph TD
    Client[Client: Web/Mobile] -->|HTTP/JSON| Routes[Routes.js]
    Routes --> Controllers[Controllers]
    Controllers -->|Knex.js| DB[(SQLite Database)]
    
    subgraph "Controllers"
        Session[SessionController]
        Ong[OngController]
        Incident[IncidentController]
        Profile[ProfileController]
    end
    
    subgraph "Validação"
        Celebrate[Celebrate/Joi]
    end
    
    Routes --> Celebrate
    Celebrate --> Controllers
    
    style Client fill:#61DAFB,stroke:#333
    style Routes fill:#68A063,stroke:#333
    style Controllers fill:#F7DF1E,stroke:#333
    style DB fill:#07405E,stroke:#333,color:#fff
    style Celebrate fill:#FF6F61,stroke:#333
```

### Camadas

```
src/
├── server.js           # Entry point - inicia servidor na porta 3333
├── app.js              # Configuração do Express + middlewares
├── routes.js           # Definição de rotas + validações
├── controllers/        # Lógica de negócio
│   ├── SessionController.js
│   ├── OngController.js
│   ├── IncidentController.js
│   └── ProfileController.js
├── database/
│   ├── connection.js   # Configuração Knex + SQLite
│   └── migrations/     # Migrations do banco
└── utils/
    └── generateUniqueId.js  # Gera IDs únicos para ONGs
```

---

## 📡 Endpoints da API

### Base URL
```
Desenvolvimento: http://localhost:3333
Produção: https://sua-api.com
```

### Autenticação
Todas as rotas protegidas usam header `Authorization` com o **ID da ONG**.

---

### 🔐 Sessão (Login)

#### `POST /sessions`
Autentica uma ONG pelo ID.

**Request Body**
```json
{
  "id": "string (ID da ONG)"
}
```

**Response - Sucesso (200)**
```json
{
  "name": "Nome da ONG"
}
```

**Response - Erro (400)**
```json
{
  "error": "No ONG found with this ID"
}
```

---

### 🏢 ONGs

#### `GET /ongs`
Lista todas as ONGs cadastradas.

**Response (200)**
```json
[
  {
    "id": "abc123",
    "name": "ONG Exemplo",
    "email": "contato@ong.com",
    "whatsapp": "11999999999",
    "city": "São Paulo",
    "uf": "SP"
  }
]
```

#### `POST /ongs`
Cadastra uma nova ONG.

**Request Body**
```json
{
  "name": "string (obrigatório)",
  "email": "string (obrigatório, email válido)",
  "whatsapp": "string (obrigatório, 10-11 dígitos)",
  "city": "string (obrigatório)",
  "uf": "string (obrigatório, 2 caracteres)"
}
```

**Response - Sucesso (200)**
```json
{
  "id": "abc123def456"
}
```

**Response - Erro (400)**
```json
{
  "error": "ValidationError",
  "details": [...]
}
```

---

### 📋 Casos (Incidents)

#### `GET /incidents`
Lista casos com paginação (5 por página).

**Query Params**
| Parâmetro | Tipo | Padrão | Descrição |
|-----------|------|--------|-----------|
| `page` | number | 1 | Número da página |

**Headers**
| Header | Obrigatório | Descrição |
|--------|-------------|-----------|
| `X-Total-Count` | Não | Retorna total de registros no header |

**Response (200)**
```json
[
  {
    "id": 1,
    "title": "Caso Exemplo",
    "description": "Descrição do caso",
    "value": 100.00,
    "ong_id": "abc123",
    "name": "ONG Exemplo",
    "email": "contato@ong.com",
    "whatsapp": "11999999999",
    "city": "São Paulo",
    "uf": "SP"
  }
]
```

#### `POST /incidents`
Cria um novo caso (requer autenticação).

**Headers**
```
Authorization: <ong_id>
```

**Request Body**
```json
{
  "title": "string (obrigatório)",
  "description": "string (obrigatório)",
  "value": "number (obrigatório)"
}
```

**Response - Sucesso (200)**
```json
{
  "id": 1
}
```

#### `DELETE /incidents/:id`
Remove um caso (apenas ONG proprietária).

**Headers**
```
Authorization: <ong_id>
```

**Path Params**
| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `id` | number | ID do caso |

**Response - Sucesso (204)** - No Content

**Response - Erro (401)**
```json
{
  "error": "Operation not permited!"
}
```

---

### 👤 Perfil

#### `GET /profile`
Lista casos da ONG autenticada.

**Headers**
```
Authorization: <ong_id>
```

**Response (200)**
```json
[
  {
    "id": 1,
    "title": "Meu Caso",
    "description": "Descrição",
    "value": 50.00,
    "ong_id": "abc123"
  }
]
```

---

## 🗄️ Banco de Dados

### Schema

```mermaid
erDiagram
    ONGS ||--o{ INCIDENTS : "has"
    
    ONGS {
        string id PK "UUID único"
        string name "Nome da ONG"
        string email "Email único"
        string whatsapp "WhatsApp com DDD"
        string city "Cidade"
        string uf "Estado (2 letras)"
    }
    
    INCIDENTS {
        integer id PK "Auto increment"
        string title "Título do caso"
        text description "Descrição detalhada"
        decimal value "Valor necessário"
        string ong_id FK "Referência à ONG"
    }
```

### Migrations

| Migration | Descrição |
|-----------|-----------|
| `20200324115020_create_ongs.js` | Cria tabela `ongs` |
| `20200324121540_create_incidents.js` | Cria tabela `incidents` com FK para `ongs` |

### Comandos Knex

```bash
# Rodar migrations
npx knex migrate:latest

# Reverter última migration
npx knex migrate:rollback

# Criar nova migration
npx knex migrate:make nome_da_migration

# Seed (se houver)
npx knex seed:run
```

---

## 🚀 Como Executar

### Pré-requisitos
- Node.js >= 14.0.0
- npm ou yarn

### Instalação

```bash
# Entrar no diretório
cd backend

# Instalar dependências
npm install

# Rodar migrations (cria banco e tabelas)
npx knex migrate:latest

# Iniciar em desenvolvimento (com hot reload)
npm run start

# Iniciar em produção
npm start
```

### Scripts Disponíveis

| Comando | Descrição |
|---------|-----------|
| `npm run start` | Inicia com Nodemon (dev) |
| `npm start` | Inicia com Node (prod) |
| `npm test` | Executa testes com Jest |

---

## 🧪 Testes

### Executar Testes

```bash
# Todos os testes
npm test

# Com coverage
npm test -- --coverage

# Watch mode
npm test -- --watch
```

### Estrutura de Testes

```
backend/
├── jest.config.js
└── src/
    └── __tests__/        # Testes de integração
        ├── incidents.test.js
        ├── ongs.test.js
        └── sessions.test.js
```

### Exemplo de Teste

```javascript
// src/__tests__/incidents.test.js
const request = require('supertest');
const app = require('../app');
const connection = require('../database/connection');

describe('Incidents', () => {
  beforeAll(async () => {
    await connection.migrate.rollback();
    await connection.migrate.latest();
  });

  afterAll(async () => {
    await connection.destroy();
  });

  it('should be able to create a new incident', async () => {
    const ong = await request(app)
      .post('/ongs')
      .send({
        name: "ONG Test",
        email: "test@test.com",
        whatsapp: "11999999999",
        city: "São Paulo",
        uf: "SP"
      });

    const response = await request(app)
      .post('/incidents')
      .set('Authorization', ong.body.id)
      .send({
        title: "Caso Test",
        description: "Descrição",
        value: 100
      });

    expect(response.status).toBe(200);
    expect(response.body).toHaveProperty('id');
  });
});
```

---

## 🌐 Deploy

### Variáveis de Ambiente

Crie um arquivo `.env` na raiz do backend:

```env
# Ambiente
NODE_ENV=production

# Servidor
PORT=3333

# Banco de Dados (Produção - PostgreSQL)
DATABASE_URL=postgresql://user:password@host:5432/database

# Banco de Dados (Desenvolvimento - SQLite)
# DATABASE_URL=sqlite:./src/database/db.sqlite

# CORS (opcional)
CORS_ORIGIN=https://seu-frontend.com
```

### Plataformas Recomendadas

| Plataforma | Dificuldade | Custo | Ideal Para |
|------------|-------------|-------|------------|
| **Render** | ⭐ Fácil | Free tier | Projetos pequenos/médios |
| **Railway** | ⭐ Fácil | Free tier | Deploy rápido |
| **Heroku** | ⭐⭐ Médio | Pago | Produção enterprise |
| **Fly.io** | ⭐⭐ Médio | Free tier | Edge deployment |
| **AWS/EC2** | ⭐⭐⭐ Difícil | Variável | Controle total |

### Exemplo: Deploy no Render

1. Conecte seu repositório GitHub
2. Crie um **Web Service**
3. Configure:
   - **Build Command**: `npm install && npx knex migrate:latest`
   - **Start Command**: `npm start`
   - **Environment Variables**: Adicione `DATABASE_URL` (PostgreSQL do Render)
4. Deploy automático a cada push

### Migração SQLite → PostgreSQL

```javascript
// knexfile.js (produção)
module.exports = {
  production: {
    client: 'pg',
    connection: process.env.DATABASE_URL,
    migrations: {
      directory: './src/database/migrations'
    },
    pool: {
      min: 2,
      max: 10
    }
  }
};
```

---

## 📁 Estrutura do Projeto

```
backend/
├── package.json
├── jest.config.js
├── knexfile.js
├── .gitignore
├── src/
│   ├── server.js
│   ├── app.js
│   ├── routes.js
│   ├── utils/
│   │   └── generateUniqueId.js
│   ├── controllers/
│   │   ├── SessionController.js
│   │   ├── OngController.js
│   │   ├── IncidentController.js
│   │   └── ProfileController.js
│   └── database/
│       ├── connection.js
│       ├── db.sqlite
│       └── migrations/
│           ├── 20200324115020_create_ongs.js
│           └── 20200324121540_create_incidents.js
└── README.md
```

---

## 🔧 Configurações Avançadas

### CORS Personalizado

```javascript
// src/app.js
const cors = require('cors');

app.use(cors({
  origin: process.env.CORS_ORIGIN || '*',
  methods: ['GET', 'POST', 'DELETE', 'PUT', 'PATCH'],
  allowedHeaders: ['Content-Type', 'Authorization']
}));
```

### Rate Limiting (Opcional)

```bash
npm install express-rate-limit
```

```javascript
// src/app.js
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutos
  max: 100 // limite de 100 requests por IP
});

app.use(limiter);
```

---

## 📝 Logs e Debug

```bash
# Debug Knex queries
DEBUG=knex:* npm run start

# Debug Express
DEBUG=express:* npm run start
```

---

## 🤝 Contribuição

1. Fork o projeto
2. Crie uma branch (`git checkout -b feature/nova-funcionalidade`)
3. Commit suas mudanças (`git commit -m 'feat: nova funcionalidade'`)
4. Push para a branch (`git push origin feature/nova-funcionalidade`)
5. Abra um Pull Request

---

## 📄 Licença

MIT License - veja [LICENSE](../LICENSE) para detalhes.

---

## 🔗 Links Úteis

- [Documentação Express](https://expressjs.com/)
- [Documentação Knex.js](http://knexjs.org/)
- [Documentação Celebrate](https://github.com/arb/celebrate)
- [Documentação Jest](https://jestjs.io/)
- [SQLite Documentation](https://www.sqlite.org/docs.html)

---

⭐ **Se este backend te ajudou, deixe uma estrela no repositório principal!**