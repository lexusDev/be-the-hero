# Be The Hero 🦸‍♂️

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Node.js Version](https://img.shields.io/badge/node-%3E%3D14.0.0-brightgreen.svg)](https://nodejs.org/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat)](https://github.com/yourusername/be-the-hero/issues)

Plataforma para conectar ONGs a pessoas dispostas a ajudar. ONGs podem cadastrar casos (incidents) e heróis podem escolher quais casos ajudar, entrando em contato via WhatsApp ou Email.

---

## 📋 Índice

- [Visão Geral](#-visão-geral)
- [Arquitetura](#-arquitetura)
- [Tecnologias](#-tecnologias)
- [Projetos](#-projetos)
- [Como Executar](#-como-executar)
- [Deploy](#-deploy)
- [Contribuição](#-contribuição)
- [Licença](#-licença)

---

## 🎯 Visão Geral

O **Be The Hero** é uma aplicação fullstack desenvolvida durante a **Semana OmniStack 11** da Rocketseat. O objetivo é criar uma ponte entre ONGs (Organizações Não Governamentais) e pessoas que querem ajudar (heróis).

### Funcionalidades Principais

| Funcionalidade | Descrição |
|----------------|-----------|
| 📝 **Cadastro de ONGs** | ONGs se cadastram com nome, email, WhatsApp, cidade e UF |
| 🔐 **Autenticação** | Login via ID da ONG (sem senha, apenas ID) |
| 📋 **Casos (Incidents)** | ONGs criam casos com título, descrição e valor |
| 👀 **Listagem Pública** | Heróis veem todos os casos cadastrados |
| 📱 **Contato Direto** | Botões para WhatsApp e Email da ONG responsável |
| 🗑️ **Exclusão** | ONGs podem excluir apenas seus próprios casos |

---

## 🏗️ Arquitetura

```mermaid
graph TB
    subgraph "Frontend (React)"
        Web[Web App<br/>Port 3000]
    end
    
    subgraph "Mobile (React Native/Expo)"
        App[Mobile App<br/>iOS/Android]
    end
    
    subgraph "Backend (Node.js/Express)"
        API[REST API<br/>Port 3333]
        DB[(SQLite Database)]
    end
    
    Web -->|HTTP/JSON| API
    App -->|HTTP/JSON| API
    API -->|SQL| DB
    
    style Web fill:#61DAFB,stroke:#333,stroke-width:2px
    style App fill:#61DAFB,stroke:#333,stroke-width:2px
    style API fill:#68A063,stroke:#333,stroke-width:2px
    style DB fill:#F7DF1E,stroke:#333,stroke-width:2px
```

### Fluxo de Dados

```mermaid
sequenceDiagram
    participant Hero as Herói (Web/Mobile)
    participant API as Backend API
    participant DB as SQLite
    
    Hero->>API: GET /incidents
    API->>DB: SELECT * FROM incidents JOIN ongs
    DB-->>API: Lista de casos
    API-->>Hero: JSON com casos
    
    Hero->>API: POST /sessions {id}
    API->>DB: SELECT name FROM ongs WHERE id = ?
    DB-->>API: Dados da ONG
    API-->>Hero: Nome da ONG
    
    ONG->>API: POST /incidents {title, description, value}
    API->>DB: INSERT INTO incidents
    DB-->>API: ID do caso criado
    API-->>ONG: { id }
```

---

## 🛠️ Tecnologias

### Backend
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-07405E?style=for-the-badge&logo=sqlite&logoColor=white)
![Knex.js](https://img.shields.io/badge/Knex.js-FFFFFF?style=for-the-badge&logo=knex&logoColor=black)
![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)
![Celebrate](https://img.shields.io/badge/Celebrate-Joi%20Validation-FF6F61?style=for-the-badge)

### Frontend
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![React Router](https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=react-router&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white)
![React Icons](https://img.shields.io/badge/React_Icons-E91E63?style=for-the-badge&logo=react&logoColor=white)

### Mobile
![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)
![React Navigation](https://img.shields.io/badge/React_Navigation-4E4E4E?style=for-the-badge&logo=react-navigation&logoColor=white)

---

## 📁 Projetos

| Projeto | Pasta | Descrição | README |
|---------|-------|-----------|--------|
| **Backend** | `/backend` | API REST com Node.js, Express, SQLite | [Backend README](./backend/README.md) |
| **Frontend** | `/frontend` | Aplicação Web com React | [Frontend README](./frontend/README.md) |
| **Mobile** | `/mobile` | Aplicação Mobile com React Native/Expo | [Mobile README](./mobile/README.md) |

---

## 🚀 Como Executar

### Pré-requisitos
- Node.js >= 14.0.0
- npm ou yarn
- Expo CLI (para mobile): `npm install -g expo-cli`

### 1. Backend
```bash
cd backend
npm install
npm run start
# Servidor rodando em http://localhost:3333
```

### 2. Frontend
```bash
cd frontend
npm install
npm start
# Aplicação rodando em http://localhost:3000
```

### 3. Mobile
```bash
cd mobile
npm install
npm start
# Abre o Expo DevTools no navegador
# Escaneie o QR code com o app Expo Go (iOS/Android)
```

---

## 🌐 Deploy

### Backend (API)
- **Plataforma recomendada**: [Render](https://render.com), [Heroku](https://heroku.com), [Railway](https://railway.app)
- **Banco de dados**: SQLite (desenvolvimento) → PostgreSQL (produção)
- **Variáveis de ambiente necessárias**:
  ```env
  NODE_ENV=production
  PORT=3333
  DATABASE_URL=postgresql://user:pass@host:5432/dbname
  ```

### Frontend (Web)
- **Plataforma recomendada**: [Vercel](https://vercel.com), [Netlify](https://netlify.com), [GitHub Pages](https://pages.github.com)
- **Build command**: `npm run build`
- **Output directory**: `build`
- **Variáveis de ambiente**:
  ```env
  REACT_APP_API_URL=https://sua-api.com
  ```

### Mobile
- **Expo**: `expo build:android` / `expo build:ios` (legacy)
- **EAS Build** (recomendado): `eas build --platform all`
- **Stores**: Google Play Store / Apple App Store

---

## 🤝 Contribuição

1. Fork o projeto
2. Crie sua branch (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

### Padrões de Commit
Seguimos [Conventional Commits](https://www.conventionalcommits.org/):
- `feat`: Nova funcionalidade
- `fix`: Correção de bug
- `docs`: Documentação
- `style`: Formatação
- `refactor`: Refatoração
- `test`: Testes
- `chore`: Manutenção

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## 👨‍💻 Autor

Desenvolvido durante a **Semana OmniStack 11** da [Rocketseat](https://rocketseat.com.br).

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/seuusuario)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/seuusuario)

---

⭐ **Se este projeto te ajudou, deixe uma estrela!**