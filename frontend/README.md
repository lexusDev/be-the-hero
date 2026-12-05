# Be The Hero - Frontend 🌐

[![React Version](https://img.shields.io/badge/React-16.13.1-61DAFB.svg)](https://reactjs.org/)
[![React Router](https://img.shields.io/badge/React_Router-5.1.2-CA4245.svg)](https://reactrouter.com/)
[![Axios](https://img.shields.io/badge/Axios-0.19.2-5A29E4.svg)](https://axios-http.com/)
[![React Scripts](https://img.shields.io/badge/React_Scripts-3.4.1-FFFFFF.svg)](https://create-react-app.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Aplicação Web React para o projeto **Be The Hero** - Interface para ONGs gerenciarem casos e heróis visualizarem/ajudarem.

---

## 📋 Índice

- [Funcionalidades](#-funcionalidades)
- [Tecnologias](#-tecnologias)
- [Arquitetura](#-arquitetura)
- [Páginas e Rotas](#-páginas-e-rotas)
- [Como Executar](#-como-executar)
- [Build para Produção](#-build-para-produção)
- [Deploy](#-deploy)
- [Variáveis de Ambiente](#-variáveis-de-ambiente)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Estilização](#-estilização)

---

## ✨ Funcionalidades

| Página | Funcionalidades |
|--------|-----------------|
| **Login** | Autenticação de ONG via ID |
| **Cadastro** | Registro de nova ONG com validação |
| **Perfil** | Listagem dos casos da ONG logada + logout |
| **Novo Caso** | Criação de incidentes (título, descrição, valor) |
| **Listagem** | Visualização de todos os casos (página inicial) |

### Fluxo do Usuário

```mermaid
graph TD
    A[Início: Login] -->|ID válido| B[Perfil da ONG]
    A -->|Cadastrar| C[Cadastro de ONG]
    C -->|Sucesso| A
    B -->|Novo Caso| D[Criar Incidente]
    D -->|Salvar| B
    B -->|Logout| A
    A -->|Herói| E[Listagem de Casos]
    E -->|Contatar| F[WhatsApp / Email]
```

---

## 🛠️ Tecnologias

| Tecnologia | Versão | Descrição |
|------------|--------|-----------|
| **React** | 16.13.1 | Biblioteca UI |
| **React DOM** | 16.13.1 | Renderizador DOM |
| **React Router DOM** | 5.1.2 | Roteamento SPA |
| **Axios** | 0.19.2 | Cliente HTTP |
| **React Icons** | 3.9.0 | Ícones (Feather, etc) |
| **React Scripts** | 3.4.1 | Build tool (CRA) |
| **Testing Library** | 9.5.0 | Testes de componentes |

---

## 🏗️ Arquitetura

```mermaid
graph TD
    subgraph "Frontend React"
        App[App.js]
        Routes[Routes.js]
        API[services/api.js]
        
        subgraph "Pages"
            Logon[Logon]
            Register[Register]
            Profile[Profile]
            NewIncident[NewIncident]
        end
    end
    
    Backend[(Backend API\nPort 3333)]
    
    App --> Routes
    Routes --> Logon
    Routes --> Register
    Routes --> Profile
    Routes --> NewIncident
    Logon --> API
    Register --> API
    Profile --> API
    NewIncident --> API
    API --> Backend
    
    style App fill:#61DAFB,stroke:#333
    style Routes fill:#61DAFB,stroke:#333
    style API fill:#5A29E4,stroke:#333,color:#fff
    style Backend fill:#68A063,stroke:#333,color:#fff
```

### Comunicação com API

```mermaid
sequenceDiagram
    participant User as Usuário
    participant Page as Página React
    participant API as services/api.js
    participant Backend as Backend API
    
    User->>Page: Interage (submit form)
    Page->>API: axios.post/get/delete()
    API->>Backend: HTTP Request
    Backend-->>API: JSON Response
    API-->>Page: Promise resolved
    Page->>User: Atualiza UI / Redireciona
```

---

## 📄 Páginas e Rotas

| Rota | Componente | Acesso | Descrição |
|------|------------|--------|-----------|
| `/` | `Logon` | Público | Login da ONG (input ID) |
| `/register` | `Register` | Público | Cadastro de nova ONG |
| `/profile` | `Profile` | **Autenticado** | Casos da ONG + logout |
| `/incidents/new` | `NewIncident` | **Autenticado** | Criar novo caso |

### Proteção de Rotas

As rotas `/profile` e `/incidents/new` verificam se há `ongId` no `localStorage`:

```javascript
// Exemplo de verificação (implementar em HOC ou hook)
useEffect(() => {
  const ongId = localStorage.getItem('ongId');
  if (!ongId) {
    history.push('/');
  }
}, [history]);
```

---

## 🚀 Como Executar

### Pré-requisitos
- Node.js >= 14.0.0
- npm ou yarn
- Backend rodando na porta 3333

### Instalação

```bash
# Entrar no diretório
cd frontend

# Instalar dependências
npm install

# Iniciar em desenvolvimento
npm start
# Abre http://localhost:3000
```

### Scripts Disponíveis

| Comando | Descrição |
|---------|-----------|
| `npm start` | Inicia dev server (porta 3000) |
| `npm run build` | Build de produção otimizado |
| `npm test` | Executa testes (watch mode) |
| `npm run eject` | Ejetar configuração CRA (irreversível) |

---

## 🏗️ Build para Produção

```bash
# Gerar build otimizado
npm run build
```

### Output

```
build/
├── static/
│   ├── css/        # CSS minificado + hash
│   ├── js/         # JS minificado + hash
│   └── media/      # Assets (imagens, fontes)
├── index.html      # HTML principal
├── asset-manifest.json
└── manifest.json   # PWA manifest
```

### Características do Build

- ✅ Minificação (Terser)
- ✅ Hash nos arquivos (cache busting)
- ✅ Code splitting automático
- ✅ Tree shaking
- ✅ Polyfills necessários
- ✅ Source maps (opcional)

---

## 🌐 Deploy

### Variáveis de Ambiente

Crie `.env` na raiz do frontend:

```env
# URL da API (produção)
REACT_APP_API_URL=https://sua-api.com

# Opcional: Analytics, Sentry, etc.
REACT_APP_GA_TRACKING_ID=UA-XXXXXXXXX-X
```

> **Importante**: No Create React App, variáveis devem ter prefixo `REACT_APP_`.

### Plataformas Recomendadas

| Plataforma | Configuração | Gratuito | Ideal Para |
|------------|--------------|----------|------------|
| **Vercel** | Zero-config | ✅ | React/Next.js |
| **Netlify** | Zero-config | ✅ | Sites estáticos |
| **GitHub Pages** | Manual | ✅ | Projetos open source |
| **Firebase Hosting** | CLI | ✅ | Apps Firebase |
| **AWS Amplify** | Console | ✅ | Fullstack AWS |

### Deploy na Vercel (Recomendado)

1. Conecte repositório GitHub na Vercel
2. Configure:
   - **Framework Preset**: Create React App
   - **Build Command**: `npm run build`
   - **Output Directory**: `build`
   - **Environment Variables**: `REACT_APP_API_URL`
3. Deploy automático a cada push

### Deploy no Netlify

1. Conecte repositório
2. Build settings:
   - **Build command**: `npm run build`
   - **Publish directory**: `build`
3. Environment variables: `REACT_APP_API_URL`
4. Add `_redirects` file para SPA routing:
   ```
   /*    /index.html   200
   ```

### Docker (Opcional)

```dockerfile
# Dockerfile
FROM node:16-alpine as build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/build /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

```nginx
# nginx.conf
server {
    listen 80;
    location / {
        root /usr/share/nginx/html;
        index index.html;
        try_files $uri $uri/ /index.html;
    }
}
```

---

## ⚙️ Variáveis de Ambiente

| Variável | Obrigatória | Padrão | Descrição |
|----------|-------------|--------|-----------|
| `REACT_APP_API_URL` | Sim | `http://localhost:3333` | URL base da API |
| `PORT` | Não | `3000` | Porta do dev server |
| `BROWSER` | Não | `default` | Navegador para abrir |
| `HTTPS` | Não | `false` | Usar HTTPS em dev |
| `PUBLIC_URL` | Não | `/` | Base path para subdiretórios |

### Arquivos de Env por Ambiente

```
.env                # Comum (não commitar segredos)
.env.local          # Local (gitignored)
.env.development    # Desenvolvimento
.env.production     # Produção
.env.test           # Testes
```

---

## 📁 Estrutura do Projeto

```
frontend/
├── public/
│   ├── index.html          # Template HTML
│   ├── favicon.ico
│   └── manifest.json       # PWA manifest
├── src/
│   ├── index.js            # Entry point
│   ├── App.js              # Componente raiz
│   ├── routes.js           # Configuração de rotas
│   ├── global.css          # Estilos globais
│   ├── services/
│   │   └── api.js          # Cliente Axios configurado
│   ├── assets/
│   │   ├── logo.svg
│   │   └── heroes.png
│   └── pages/
│       ├── Logon/
│       │   ├── index.js
│       │   └── styles.css
│       ├── Register/
│       │   ├── index.js
│       │   └── styles.css
│       ├── Profile/
│       │   ├── index.js
│       │   └── styles.css
│       └── NewIncident/
│           ├── index.js
│           └── styles.css
├── package.json
├── package-lock.json
└── README.md
```

---

## 🎨 Estilização

### Metodologia
- **CSS Modules** / Arquivos `.css` por componente
- **Variáveis CSS** para cores/tamanhos consistentes
- **Mobile First** responsivo
- **BEM** para nomenclatura de classes (opcional)

### Variáveis Globais (`global.css`)

```css
:root {
  --primary-color: #e02041;
  --primary-dark: #c91d3a;
  --text-color: #333;
  --text-light: #666;
  --background: #f5f5f5;
  --white: #fff;
  --border-radius: 8px;
  --spacing: 16px;
  --max-width: 1120px;
}
```

### Exemplo de Componente Estilizado

```css
/* pages/Logon/styles.css */
.logon {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: var(--spacing) 0;
}

.logon form {
  width: 100%;
  max-width: 320px;
  display: flex;
  flex-direction: column;
}

.logon input {
  margin-top: 8px;
  padding: 12px;
  border: 1px solid #ddd;
  border-radius: var(--border-radius);
}

.logon button {
  margin-top: 16px;
  background: var(--primary-color);
  color: var(--white);
  border: 0;
  border-radius: var(--border-radius);
  padding: 12px;
  font-weight: bold;
  transition: background 0.2s;
}

.logon button:hover {
  background: var(--primary-dark);
}
```

---

## 🔧 Configurações Avançadas

### Proxy para Desenvolvimento

Adicione ao `package.json` para evitar CORS em dev:

```json
{
  "proxy": "http://localhost:3333"
}
```

Ou configure no `setupProxy.js`:

```javascript
// src/setupProxy.js
const { createProxyMiddleware } = require('http-proxy-middleware');

module.exports = function(app) {
  app.use(
    '/api',
    createProxyMiddleware({
      target: 'http://localhost:3333',
      changeOrigin: true,
    })
  );
};
```

### ESLint + Prettier

```bash
npm install --save-dev eslint prettier eslint-config-prettier eslint-plugin-react
```

```json
// .eslintrc.json
{
  "extends": [
    "react-app",
    "plugin:react/recommended",
    "prettier"
  ],
  "plugins": ["prettier"],
  "rules": {
    "prettier/prettier": "error",
    "react/prop-types": "off"
  }
}
```

### TypeScript (Migração)

```bash
npm install --save-dev typescript @types/react @types/react-dom @types/jest
# Renomeie .js para .tsx
```

---

## 🧪 Testes

```bash
# Watch mode
npm test

# Coverage
npm test -- --coverage --watchAll=false

# CI mode
npm test -- --ci --coverage --watchAll=false
```

### Estrutura de Testes

```
src/
├── pages/
│   ├── Logon/
│   │   ├── index.js
│   │   ├── styles.css
│   │   └── index.test.js
│   └── ...
└── services/
    ├── api.js
    └── api.test.js
```

---

## 📱 Responsividade

| Breakpoint | Largura | Dispositivo |
|------------|---------|-------------|
| Mobile | < 768px | Smartphones |
| Tablet | 768px - 1024px | Tablets |
| Desktop | > 1024px | Notebooks/Desktops |

### Media Queries Padrão

```css
@media (max-width: 768px) {
  .container {
    padding: 0 16px;
  }
}

@media (min-width: 1024px) {
  .grid {
    grid-template-columns: repeat(3, 1fr);
  }
}
```

---

## ♿ Acessibilidade

- ✅ Semântica HTML5 (`main`, `section`, `form`, `button`)
- ✅ Labels associados aos inputs
- ✅ Contraste de cores (WCAG AA)
- ✅ Foco visível (`:focus-visible`)
- ✅ Textos alternativos em imagens
- ✅ ARIA labels onde necessário

---

## 🔒 Segurança

- ✅ Sanitização de inputs (validação no backend)
- ✅ HTTPS em produção
- ✅ Content Security Policy (configure no servidor)
- ✅ Dependências atualizadas (`npm audit`)

```bash
# Verificar vulnerabilidades
npm audit

# Corrigir automaticamente
npm audit fix
```

---

## 🤝 Contribuição

1. Fork o projeto
2. Crie uma branch (`git checkout -b feature/nova-pagina`)
3. Commit suas mudanças (`git commit -m 'feat: nova página'`)
4. Push para a branch (`git push origin feature/nova-pagina`)
5. Abra um Pull Request

### Padrões de Código

- **Componentes**: Function components + Hooks
- **Estados**: `useState`, `useEffect`, `useContext`
- **Roteamento**: `react-router-dom` v5 (Hooks: `useHistory`, `useParams`)
- **Requisições**: Axios via `services/api.js`

---

## 📄 Licença

MIT License - veja [LICENSE](../LICENSE) para detalhes.

---

## 🔗 Links Úteis

- [React Documentation](https://reactjs.org/docs/getting-started.html)
- [Create React App Docs](https://create-react-app.dev/docs/getting-started/)
- [React Router Docs](https://reactrouter.com/web/guides/quick-start)
- [Axios Docs](https://axios-http.com/docs/intro)
- [React Icons](https://react-icons.github.io/react-icons/)

---

⭐ **Se este frontend te ajudou, deixe uma estrela no repositório principal!**