# Motor de Conteúdo — Deploy no Railway

## Pré-requisitos
- Conta no [Railway](https://railway.app)
- Conta no [GitHub](https://github.com)
- Chave de API da Anthropic: [console.anthropic.com](https://console.anthropic.com)

---

## Passo a passo

### 1. Criar repositório no GitHub

```bash
# Na pasta do projeto
git init
git add .
git commit -m "Motor de Conteúdo v1"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/motor-conteudo.git
git push -u origin main
```

### 2. Criar projeto no Railway

1. Acesse [railway.app](https://railway.app) e faça login
2. Clique em **New Project**
3. Selecione **Deploy from GitHub repo**
4. Conecte sua conta GitHub e selecione o repositório `motor-conteudo`
5. Railway vai detectar o `railway.toml` automaticamente

### 3. Configurar a variável de ambiente

No painel do Railway, vá em:
**Settings → Variables → Add Variable**

```
ANTHROPIC_API_KEY = sk-ant-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

> ⚠️ Nunca commite sua API key. Ela fica apenas nas variáveis do Railway.

### 4. Deploy

O Railway fará o build automaticamente:
- Instala dependências (`npm install`)
- Builda o React (`npm run build`)
- Inicia o servidor (`npm start`)

Após o deploy, você receberá uma URL como:
`https://motor-conteudo-production.up.railway.app`

---

## Estrutura do projeto

```
motor-conteudo/
├── server.js          # Servidor Express + proxy API
├── package.json
├── vite.config.js
├── railway.toml       # Config Railway
├── index.html
└── src/
    ├── main.jsx       # Entry point React
    └── App.jsx        # Aplicação completa
```

## Como funciona no Railway

```
Browser → Railway Server (Express)
               ↓
         /api/anthropic  →  Anthropic API
               ↑
         ANTHROPIC_API_KEY (variável segura)
```

A chave da API **nunca é exposta** no browser. O servidor Express faz o proxy seguro.

## Desenvolvimento local

```bash
npm install

# Terminal 1 — servidor
node server.js

# Terminal 2 — frontend com hot reload
npx vite
```

Acesse: `http://localhost:5173`
