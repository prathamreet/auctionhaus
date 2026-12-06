FROM node:20-alpine AS builder
WORKDIR /app

COPY package.json package-lock.json ./
COPY front/package.json ./front/
COPY back/package.json ./back/
COPY packages/simulator/package.json ./packages/simulator/

RUN npm ci --workspace=front --include-workspace-root --ignore-scripts \
 && case "$(uname -m)" in \
      x86_64|amd64) ARCH=x64 ;; \
      aarch64|arm64) ARCH=arm64 ;; \
      *) echo "Unsupported arch: $(uname -m)" && exit 1 ;; \
    esac \
 && mkdir -p /tmp/native /app/front/node_modules /app/node_modules/@tailwindcss \
 && cd /tmp/native \
 && npm init -y >/dev/null 2>&1 \
 && npm install --no-audit --no-fund \
      "lightningcss-linux-${ARCH}-musl@1.31.1" \
      "@tailwindcss/oxide-linux-${ARCH}-musl@4.2.0" \
 && cp -r "/tmp/native/node_modules/lightningcss-linux-${ARCH}-musl" /app/node_modules/ \
 && cp -r "/tmp/native/node_modules/@tailwindcss/oxide-linux-${ARCH}-musl" /app/node_modules/@tailwindcss/ \
 && rm -rf /tmp/native

WORKDIR /app
COPY front ./front

ARG NEXT_PUBLIC_API_URL=http://localhost:5000/api
ARG NEXT_PUBLIC_WS_URL=http://localhost:5000
ARG NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=
ARG NEXT_PUBLIC_CLOUDINARY_UPLOAD_PRESET=

ENV NEXT_PUBLIC_API_URL=$NEXT_PUBLIC_API_URL
ENV NEXT_PUBLIC_WS_URL=$NEXT_PUBLIC_WS_URL
ENV NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=$NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME
ENV NEXT_PUBLIC_CLOUDINARY_UPLOAD_PRESET=$NEXT_PUBLIC_CLOUDINARY_UPLOAD_PRESET
ENV NEXT_TELEMETRY_DISABLED=1

RUN npm run build --workspace=front

FROM node:20-alpine AS runner
WORKDIR /app

ENV NODE_ENV=production
ENV PORT=3000
ENV HOSTNAME=0.0.0.0
ENV NEXT_TELEMETRY_DISABLED=1

COPY --from=builder /app/package.json ./
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/front/package.json ./front/
COPY --from=builder /app/front/node_modules ./front/node_modules
COPY --from=builder /app/front/next.config.ts ./front/
COPY --from=builder /app/front/public ./front/public
COPY --from=builder /app/front/.next ./front/.next

EXPOSE 3000

CMD ["npm", "run", "start", "--workspace=front"]
