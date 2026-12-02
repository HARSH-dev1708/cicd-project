FROM node:26.13.1-slim
WORKDIR /app
# Copy dependency manifests first so this layer is cached
# until package.json or package-lock.json changes
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
# Copy application code last, because it changes most often
COPY --chown=node:node src ./src
ENV NODE_ENV=production
ENV PORT=3000
EXPOSE 3000
# The official node image ships with an unprivileged user named "node"
# su node to that user so we don't run our app as root
USER node

CMD ["node", "src/server.js"]