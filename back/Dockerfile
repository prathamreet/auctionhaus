FROM node:20-alpine AS builder
WORKDIR /app

RUN apk add --no-cache openssl

COPY package.json package-lock.json ./
COPY back/package.json ./back/
COPY front/package.json ./front/
COPY packages/simulator/package.json ./packages/simulator/
COPY back/prisma ./back/prisma

RUN npm ci --workspace=back --include-workspace-root \
 && mkdir -p /app/back/node_modules

COPY back/tsconfig.json ./back/
COPY back/src ./back/src

RUN npm run build --workspace=back

FROM node:20-alpine AS runner
WORKDIR /app

RUN apk add --no-cache openssl

ENV NODE_ENV=production
ENV PORT=5000

COPY --from=builder /app/package.json ./
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/back/package.json ./back/
COPY --from=builder /app/back/node_modules ./back/node_modules
COPY --from=builder /app/back/prisma ./back/prisma
COPY --from=builder /app/back/dist ./back/dist

WORKDIR /app/back

EXPOSE 5000

CMD ["sh", "-c", "/app/node_modules/.bin/prisma migrate deploy && if [ \"${SEED_DEMO:-true}\" = \"true\" ]; then node dist/scripts/seed-demo.js; fi && exec node dist/index.js"]
