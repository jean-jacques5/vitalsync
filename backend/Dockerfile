


FROM node:20-alpine AS builder

WORKDIR /app


COPY package.json ./

RUN npm install

COPY . .

RUN npm test

FROM node:20-alpine AS production

WORKDIR /app

COPY package.json ./
RUN npm install --only=production

COPY --from=builder /app/server.js ./

EXPOSE 3000

USER node

CMD ["node", "server.js"]