FROM node:20-alpine
WORKDIR /app

COPY package.json package-lock.json ./
COPY packages/simulator/package.json ./packages/simulator/
COPY back/package.json ./back/
COPY front/package.json ./front/

RUN npm ci --workspace=@auctionhaus/simulator --include-workspace-root --ignore-scripts

COPY packages/simulator/src ./packages/simulator/src

ENV SIM_BACKEND_URL=http://back:5000/api
ENV SIM_DURATION=60
ENV SIM_PRIMARY_AUCTIONS=3

CMD ["/app/node_modules/.bin/ts-node", "--transpile-only", "--compiler-options", "{\"module\":\"commonjs\",\"esModuleInterop\":true,\"target\":\"ES2020\"}", "packages/simulator/src/run.ts"]
