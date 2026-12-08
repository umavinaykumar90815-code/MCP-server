FROM node:22-alpine
WORKDIR /app
COPY package.json package-lock.json ./
COPY src/everything/package.json ./src/everything/
RUN npm ci --workspace=@modelcontextprotocol/server-everything
COPY tsconfig.json ./
COPY src/everything ./src/everything
RUN npm run build --workspace=@modelcontextprotocol/server-everything
ENV PORT=3001
EXPOSE 3001
CMD ["node", "src/everything/dist/index.js", "streamableHttp"]
