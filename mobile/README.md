# Be The Hero - Mobile 📱

[![React Native](https://img.shields.io/badge/React_Native-0.63-61DAFB.svg)](https://reactnative.dev/)
[![Expo](https://img.shields.io/badge/Expo-36.0.0-000020.svg)](https://expo.dev/)
[![React Navigation](https://img.shields.io/badge/React_Navigation-5.x-4E4E4E.svg)](https://reactnavigation.org/)
[![Axios](https://img.shields.io/badge/Axios-0.19.2-5A29E4.svg)](https://axios-http.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Aplicação Mobile React Native/Expo para o projeto **Be The Hero** - App para heróis visualizarem e ajudarem casos de ONGs.

---

## 📋 Índice

- [Funcionalidades](#-funcionalidades)
- [Tecnologias](#-tecnologias)
- [Arquitetura](#-arquitetura)
- [Telas e Navegação](#-telas-e-navegação)
- [Como Executar](#-como-executar)
- [Build para Produção](#-build-para-produção)
- [Deploy / Publicação](#-deploy--publicação)
- [Variáveis de Ambiente](#-variáveis-de-ambiente)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Estilização](#-estilização)
- [Permissões](#-permissões)

---

## ✨ Funcionalidades

| Tela | Funcionalidades |
|------|-----------------|
| **Incidents (Lista)** | Listagem paginada de casos, pull-to-refresh, scroll infinito |
| **Detail** | Detalhes do caso, botões WhatsApp/Email, compartilhamento nativo |

### Fluxo do Usuário

```mermaid
graph TD
    A[Splash/Load] --> B[Incidents List]
    B -->|Pull Refresh| B
    B -->|Scroll| B
    B -->|Tap Item| C[Detail Screen]
    C -->|WhatsApp| D[WhatsApp App]
    C -->|Email| E[Email App]
    C -->|Share| F[Share Sheet Nativo]
    C -->|Back| B
```

---

## 🛠️ Tecnologias

| Tecnologia | Versão | Descrição |
|------------|--------|-----------|
| **React Native** | 0.63 (via Expo SDK 36) | Framework mobile |
| **Expo** | 36.0.0 | Plataforma/Tools |
| **React Navigation** | 5.x | Navegação (Stack) |
| **Axios** | 0.19.2 | Cliente HTTP |
| **Expo Mail Composer** | 8.1.0 | Compartilhamento via Email |
| **Expo Constants** | 8.0.0 | Configurações do app |
| **React Native Gesture Handler** | 1.5.6 | Gestos nativos |
| **React Native Reanimated** | 1.4.0 | Animações |
| **React Native Safe Area Context** | 0.6.0 | Safe areas (notches) |
| **React Native Screens** | 2.0.0-alpha | Navegação nativa |

---

## 🏗️ Arquitetura

```mermaid
graph TD
    subgraph "Mobile App (Expo)"
        App[App.js\nEntry Point]
        Routes[src/routes.js\nStack Navigator]
        API[src/services/api.js\nAxios Instance]
        
        subgraph "Screens"
            Incidents[Incidents\nList Screen]
            Detail[Detail\nDetail Screen]
        end
    end
    
    Backend[(Backend API\nPort 3333)]
    
    App --> Routes
    Routes --> Incidents
    Routes --> Detail
    Incidents --> API
    Detail --> API
    API --> Backend
    
    style App fill:#000020,stroke:#fff,color:#fff
    style Routes fill:#4E4E4E,stroke:#fff,color:#fff
    style API fill:#5A29E4,stroke:#fff,color:#fff
    style Backend fill:#68A063,stroke:#333,color:#fff
```

### Comunicação com API

```mermaid
sequenceDiagram
    participant User as Usuário
    participant Screen as Tela React Native
    participant API as services/api.js
    participant Backend as Backend API
    participant Native as Módulos Nativos
    
    User->>Screen: Abre app / Pull refresh
    Screen->>API: api.get('/incidents')
    API->>Backend: GET /incidents?page=1
    Backend-->>API: JSON Response
    API-->>Screen: Promise resolved
    Screen->>User: Renderiza FlatList
    
    User->>Screen: Tap "Ajudar" (WhatsApp)
    Screen->>Native: Linking.openURL('whatsapp://...')
    Native-->>User: Abre WhatsApp
```

---

## 📱 Telas e Navegação

### Stack Navigator

```mermaid
graph LR
    Incidents[Incidents Screen] -->|navigate('Detail')| Detail[Detail Screen]
    Detail -->|goBack()| Incidents
```

| Tela | Rota | Parâmetros | Descrição |
|------|------|------------|-----------|
| **Incidents** | `Incidents` | - | Lista de casos (inicial) |
| **Detail** | `Detail` | `incident` (object) | Detalhes do caso selecionado |

### Navegação Programática

```javascript
// Incidents/index.js - Ao tocar em um item
navigation.navigate('Detail', { incident: item });

// Detail/index.js - Voltar
navigation.goBack();
```

---

## 🚀 Como Executar

### Pré-requisitos
- Node.js >= 12.0.0
- npm ou yarn
- **Expo CLI**: `npm install -g expo-cli`
- **Expo Go** no celular (iOS App Store / Google Play)
- Backend rodando e acessível na rede

### Instalação

```bash
# Entrar no diretório
cd mobile

# Instalar dependências
npm install

# Iniciar Expo DevTools
npm start
# ou
expo start
```

### Opções de Execução

| Comando | Descrição |
|---------|-----------|
| `npm start` | Inicia Expo DevTools (metro bundler) |
| `npm run android` | Abre no emulador Android |
| `npm run ios` | Abre no simulador iOS (macOS only) |
| `npm run web` | Abre no navegador (Expo Web) |

### Expo DevTools

Ao rodar `npm start`, abre no navegador:
- **QR Code** → Escaneie com **Expo Go** (celular)
- **Run on Android device/emulator**
- **Run on iOS simulator**
- **Run in web browser**

---

## 📱 Testando no Celular

### 1. Mesmo Wi-Fi (Recomendado)
- Celular e PC na mesma rede
- Escaneie QR Code com **Expo Go** (Android) ou **Câmera** (iOS)

### 2. Túnel (Redes Diferentes)
```bash
expo start --tunnel
```
> Mais lento, mas funciona em redes diferentes

### 3. USB (Android)
```bash
# Habilitar USB Debugging no celular
expo start --android
```

---

## ⚙️ Configuração da API

### Desenvolvimento Local

Edite `src/services/api.js`:

```javascript
// Para teste no celular via USB (Android)
const api = axios.create({
  baseURL: 'http://10.0.2.2:3333'  // Emulador Android -> localhost do PC
});

// Para teste no celular via Wi-Fi
const api = axios.create({
  baseURL: 'http://192.168.1.XXX:3333'  // IP local do PC
});
```

> **Dica**: Use `expo start --tunnel` + ngrok para expor o backend local

### Variável de Ambiente (Recomendado)

```bash
# .env
EXPO_PUBLIC_API_URL=http://192.168.1.XXX:3333
```

```javascript
// src/services/api.js
const api = axios.create({
  baseURL: process.env.EXPO_PUBLIC_API_URL || 'http://localhost:3333'
});
```

---

## 🏗️ Build para Produção

### EAS Build (Recomendado - Expo Application Services)

```bash
# Instalar EAS CLI
npm install -g eas-cli

# Login no Expo
eas login

# Configurar projeto
eas build:configure

# Build para Android (.apk / .aab)
eas build --platform android

# Build para iOS (.ipa)
eas build --platform ios

# Build para ambas
eas build --platform all
```

### Perfis de Build (`eas.json`)

```json
{
  "cli": {
    "version": ">= 3.0.0"
  },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal"
    },
    "production": {}
  },
  "submit": {
    "production": {}
  }
}
```

### Build Legado (Expo Classic - Deprecado)

```bash
# Android APK
expo build:android -t apk

# Android App Bundle (Play Store)
expo build:android -t app-bundle

# iOS (requer conta Apple Developer)
expo build:ios
```

---

## 🌐 Deploy / Publicação

### Atualizações OTA (Over-The-Air)

```bash
# Publicar atualização JavaScript/Assets
expo publish

# Ou via EAS
eas update --branch production --message "Fix bug"
```

> Usuários recebem atualização na próxima abertura do app (sem Play Store/App Store)

### Google Play Store

1. **Build**: `eas build --platform android --profile production`
2. **Download**: `.aab` do Expo dashboard
3. **Play Console**: Criar app → Upload bundle → Preencher fichas → Publicar

### Apple App Store

1. **Build**: `eas build --platform ios --profile production`
2. **Download**: `.ipa` do Expo dashboard
3. **Transporter**: Upload `.ipa` → App Store Connect → Preencher → Submeter

### EAS Submit (Automatizado)

```bash
# Configurar eas.json com submit profile
eas submit --platform android
eas submit --platform ios
```

---

## ⚙️ Variáveis de Ambiente

### Arquivos de Env (Expo)

```
.env                # Comum
.env.local          # Local (gitignored)
.env.development    # Dev
.env.production     # Prod
```

### Variáveis Disponíveis

| Variável | Descrição | Exemplo |
|----------|-----------|---------|
| `EXPO_PUBLIC_API_URL` | URL base da API | `https://api.be-the-hero.com` |
| `EXPO_PUBLIC_APP_NAME` | Nome do app | `Be The Hero` |
| `EXPO_PUBLIC_SENTRY_DSN` | Sentry DSN | `https://xxx@sentry.io/xxx` |

> **Importante**: No Expo, variáveis públicas devem ter prefixo `EXPO_PUBLIC_`.

### app.config.js / app.json

```json
{
  "expo": {
    "name": "Be The Hero",
    "slug": "be-the-hero",
    "version": "1.0.0",
    "orientation": "portrait",
    "icon": "./assets/icon.png",
    "splash": {
      "image": "./assets/splash.png",
      "resizeMode": "contain",
      "backgroundColor": "#e02041"
    },
    "updates": {
      "fallbackToCacheTimeout": 0
    },
    "assetBundlePatterns": ["**/*"],
    "ios": {
      "supportsTablet": false,
      "bundleIdentifier": "com.seuusuario.bethehero"
    },
    "android": {
      "adaptiveIcon": {
        "foregroundImage": "./assets/adaptive-icon.png",
        "backgroundColor": "#e02041"
      },
      "package": "com.seuusuario.bethehero",
      "versionCode": 1
    },
    "web": {
      "favicon": "./assets/favicon.png"
    }
  }
}
```

---

## 📁 Estrutura do Projeto

```
mobile/
├── assets/
│   ├── icon.png            # Ícone do app (1024x1024)
│   ├── adaptive-icon.png   # Android adaptive icon
│   ├── splash.png          # Splash screen
│   └── logo.png            # Logo @1x, @2x, @3x
├── src/
│   ├── routes.js           # Stack Navigator config
│   ├── services/
│   │   └── api.js          # Axios instance
│   └── pages/
│       ├── Incidents/
│       │   ├── index.js    # Lista de casos
│       │   └── styles.js   # StyleSheet
│       └── Detail/
│           ├── index.js    # Detalhes do caso
│           └── styles.js   # StyleSheet
├── App.js                  # Entry point (expo)
├── app.json                # Config Expo
├── package.json
├── package-lock.json
└── README.md
```

---

## 🎨 Estilização

### StyleSheet (React Native)

```javascript
// pages/Incidents/styles.js
import { StyleSheet } from 'react-native';

export default StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
  },
  list: {
    padding: 16,
  },
  item: {
    backgroundColor: '#fff',
    borderRadius: 8,
    padding: 16,
    marginBottom: 16,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.1,
    shadowRadius: 4,
    elevation: 3,
  },
  title: {
    fontSize: 18,
    fontWeight: 'bold',
    color: '#333',
    marginBottom: 8,
  },
  description: {
    fontSize: 14,
    color: '#666',
    lineHeight: 20,
    marginBottom: 16,
  },
  footer: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
  },
  ongName: {
    fontSize: 14,
    fontWeight: 'bold',
    color: '#e02041',
  },
  value: {
    fontSize: 16,
    fontWeight: 'bold',
    color: '#333',
  },
});
```

### Temas e Cores

```javascript
// src/theme/colors.js
export const Colors = {
  primary: '#e02041',
  primaryDark: '#c91d3a',
  background: '#fff',
  surface: '#f5f5f5',
  text: '#333',
  textLight: '#666',
  border: '#ddd',
  error: '#dc3545',
  success: '#28a745',
};

// src/theme/spacing.js
export const Spacing = {
  xs: 4,
  sm: 8,
  md: 16,
  lg: 24,
  xl: 32,
};
```

### Safe Area

```javascript
import { SafeAreaView } from 'react-native-safe-area-context';

export default function Incidents() {
  return (
    <SafeAreaView style={styles.container}>
      <FlatList ... />
    </SafeAreaView>
  );
}
```

---

## 🔐 Permissões

### Configuradas no `app.json`

```json
{
  "expo": {
    "android": {
      "permissions": [
        "INTERNET",
        "ACCESS_NETWORK_STATE"
      ]
    },
    "ios": {
      "infoPlist": {
        "NSAppTransportSecurity": {
          "NSAllowsArbitraryLoads": true
        }
      }
    }
  }
}
```

### Permissões Utilizadas

| Permissão | Uso | Plataforma |
|-----------|-----|------------|
| `INTERNET` | Requisições API | Android/iOS |
| `ACCESS_NETWORK_STATE` | Verificar conexão | Android |
| `NSAllowsArbitraryLoads` | HTTP local (dev) | iOS |

> **Produção**: Remova `NSAllowsArbitraryLoads` e use HTTPS

---

## 🧪 Testes

### Jest + React Native Testing Library

```bash
npm install --save-dev @testing-library/react-native @testing-library/jest-native jest-expo
```

```javascript
// src/pages/Incidents/index.test.js
import React from 'react';
import { render, fireEvent, waitFor } from '@testing-library/react-native';
import Incidents from './index';
import api from '../../services/api';

jest.mock('../../services/api');

describe('Incidents Screen', () => {
  it('renders loading then list', async () => {
    api.get.mockResolvedValue({ data: [{ id: 1, title: 'Test' }] });
    
    const { getByText, queryByText } = render(<Incidents />);
    
    expect(getByText('Carregando...')).toBeTruthy();
    
    await waitFor(() => {
      expect(queryByText('Carregando...')).toBeFalsy();
      expect(getByText('Test')).toBeTruthy();
    });
  });
});
```

### Executar Testes

```bash
npm test
npm test -- --coverage
```

---

## 🐛 Debug

### Expo DevTools

- **Element Inspector**: Clique no ícone de lupa no DevTools
- **Network**: Aba Network para ver requests
- **Console**: Logs do React Native
- **React DevTools**: `expo install react-devtools` → `npx react-devtools`

### Reactotron (Opcional)

```bash
npm install reactotron-react-native reactotron-redux
```

```javascript
// ReactotronConfig.js
import Reactotron from 'reactotron-react-native';
import { reactotronRedux } from 'reactotron-redux';

Reactotron
  .configure({ name: 'Be The Hero' })
  .useReactNative()
  .use(reactotronRedux())
  .connect();
```

### Logs no Celular

```bash
# Android (via USB)
adb logcat *:S ReactNative:V ReactNativeJS:V

# iOS (via Xcode)
# Device → Window → Devices → Open Console
```

---

## 📦 Dependências Principais

### Produção
```json
{
  "@react-native-community/masked-view": "^0.1.5",
  "@react-navigation/native": "^5.1.3",
  "@react-navigation/stack": "^5.2.7",
  "axios": "^0.19.2",
  "expo": "~36.0.0",
  "expo-constants": "~8.0.0",
  "expo-mail-composer": "^8.1.0",
  "intl": "^1.2.5",
  "react": "~16.9.0",
  "react-dom": "~16.9.0",
  "react-native": "https://github.com/expo/react-native/archive/sdk-36.0.0.tar.gz",
  "react-native-gesture-handler": "^1.5.6",
  "react-native-reanimated": "^1.4.0",
  "react-native-safe-area-context": "^0.6.0",
  "react-native-screens": "^2.0.0-alpha.12",
  "react-native-web": "~0.11.7"
}
```

### Desenvolvimento
```json
{
  "@babel/core": "^7.0.0",
  "babel-preset-expo": "~8.0.0"
}
```

---

## 🔄 Atualizações e Manutenção

### Atualizar Expo SDK

```bash
# Ver versão atual
expo --version

# Atualizar para SDK 49 (exemplo)
expo upgrade 49

# Limpar cache
expo start -c
```

### Atualizar Dependências

```bash
# Ver outdated
npm outdated

# Atualizar (cuidado com breaking changes)
npm update

# Ou use npm-check-updates
npx npm-check-updates -u
npm install
```

---

## 🤝 Contribuição

1. Fork o projeto
2. Crie uma branch (`git checkout -b feature/nova-tela`)
3. Commit suas mudanças (`git commit -m 'feat: nova tela'`)
4. Push para a branch (`git push origin feature/nova-tela`)
5. Abra um Pull Request

### Padrões de Código

- **Componentes**: Function components + Hooks
- **Navegação**: React Navigation v5 (Hooks: `useNavigation`, `useRoute`)
- **Estados**: `useState`, `useEffect`, `useCallback`
- **Estilos**: `StyleSheet.create()` + arquivos separados
- **Requisições**: Axios via `services/api.js`

---

## 📄 Licença

MIT License - veja [LICENSE](../LICENSE) para detalhes.

---

## 🔗 Links Úteis

- [Expo Documentation](https://docs.expo.dev/)
- [React Native Documentation](https://reactnative.dev/docs/getting-started)
- [React Navigation Docs](https://reactnavigation.org/docs/getting-started)
- [EAS Build Docs](https://docs.expo.dev/build/introduction/)
- [Expo Mail Composer](https://docs.expo.dev/versions/latest/sdk/mail-composer/)
- [React Native Safe Area Context](https://github.com/th3rdwave/react-native-safe-area-context)

---

⭐ **Se este app mobile te ajudou, deixe uma estrela no repositório principal!**