FROM node:20-slim
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 8000
CMD npx @google/adk-devtools web --host 0.0.0.0 --port 8000 ./agent.js