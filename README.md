# 🤖 Agente de IA com Google ADK & Cloud Run (TS)

Este projeto demonstra o ciclo completo de desenvolvimento de um agente de IA utilizando o **Google Agent Development Kit (ADK)**, TypeScript e o modelo **Gemini 3 Flash**, finalizando com um deploy escalável no **Google Cloud Run**.

## ⚠️ Alerta de Configuração (API Key)

> **Nota técnica:** Durante o desenvolvimento, identificamos que o framework ADK e o ambiente de container requerem especificamente a variável **`GOOGLE_GENAI_API_KEY`** para autenticação, em vez de apenas `GEMINI_API_KEY` mencionada em partes da documentação.

---

## 🛠️ 1. Desenvolvimento Local

### Pré-requisitos

* Node.js 20.12.7+ e npm 9.2.0+
* Docker Desktop instalado e rodando.
* Google Cloud CLI (gcloud) autenticado.

### Estrutura do Projeto

Seguindo a documentação oficial:

```bash
mkdir my-agent && cd my-agent
npm init --yes
npm install -D typescript
npm install @google/adk @google/adk-devtools
npx tsc --init

```

### Configuração e Compilação

1. No `tsconfig.json`, altere: `"verbatimModuleSyntax": false`.
2. **Compilação:** O ADK necessita do JavaScript transpilado:
```bash
npx tsc

```



### Execução com ADK DevTools

Para rodar a interface de chat localmente na porta 8000:

```bash
# Inicie a Web UI
npx @google/adk-devtools web

```

---

## 🐳 2. Containerização (Docker)

### Dockerfile

Crie o arquivo na raiz do projeto para empacotar o agente:

```dockerfile
FROM node:20-slim
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 8000
CMD npx @google/adk-devtools web --host 0.0.0.0 --port 8000 ./agent.js

```

### .dockerignore

Essencial para evitar o upload de arquivos desnecessários como (`node_modules`):

```text
node_modules/
```

---

## ☁️ 3. Deploy na Nuvem (Google Cloud)

### Configuração de Variáveis (Sufixo YT)

Prepare o ambiente com as variáveis que apontam para o seu repositório no **Artifact Registry**:

```bash
export GOOGLE_GENAI_API_KEY="SUA_CHAVE_AQUI"
export GOOGLE_CLOUD_PROJECT="SEU_PROJETO"
export GOOGLE_CLOUD_LOCATION="us-central1"
export SERVICE_NAME="SEUSERVICO"
export IMAGE_URL="${GOOGLE_CLOUD_LOCATION}-docker.pkg.dev/${GOOGLE_CLOUD_PROJECT}/NOME_DO_SEU_REPO-ARTIFACTORY_REGISTRY/review-agent-yt:v1"

```

### Push para o Artifact Registry

O Artifact Registry é o seu "armazém" de imagens no Google Cloud.

1. **Autenticar o Docker:**
```bash
gcloud auth configure-docker ${GOOGLE_CLOUD_LOCATION}-docker.pkg.dev

```


2. **Build e Push:**
```bash
docker build -t $IMAGE_URL .
docker push $IMAGE_URL

```



### Deploy no Cloud Run

Com a imagem na nuvem, fazemos o deploy final:

```bash
gcloud run deploy $SERVICE_NAME \
  --image $IMAGE_URL \
  --region $GOOGLE_CLOUD_LOCATION \
  --allow-unauthenticated \
  --port 8000 \
  --set-env-vars GEMINI_API_KEY=$GOOGLE_GENAI_API_KEY,GOOGLE_GENAI_USE_VERTEXAI=FALSE

```

---

## 🎯 Teste em Produção

Acesse a URL gerada pelo Cloud Run adicionando o caminho da interface:
`https://[SUA-URL].a.run.app/dev-ui/?app=agent`

---

**Referências:**

* [Documentação Oficial ADK TypeScript](https://google.github.io/adk-docs/get-started/typescript/)

**Feito por Simara Conceição**