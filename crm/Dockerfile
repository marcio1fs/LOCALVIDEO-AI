FROM node:20-alpine

WORKDIR /app

# Dependências do CRM (apenas o servidor Node, sem dependências externas)
COPY package.json ./
COPY server ./server
COPY lib ./lib
# Frontend estático (index.html, css/, js/, assets/) na raiz do projeto
COPY index.html ./
COPY css ./css
COPY js ./js
COPY assets ./assets

ENV CRM_PORT=4000
ENV CRM_HOST=0.0.0.0

EXPOSE 4000

CMD ["node", "server/server.js"]
