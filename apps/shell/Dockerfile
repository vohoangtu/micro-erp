FROM node:26-alpine AS builder

WORKDIR /app

RUN npm install -g pnpm@10.33.2

COPY package.json pnpm-lock.yaml* pnpm-workspace.yaml turbo.json tsconfig.base.json ./
COPY packages/ ./packages/
COPY apps/shell/ ./apps/shell/

# Multi-zone rewrite destinations are baked in at next build time
ENV CRM_ZONE_URL=http://erp-crm:3002
ENV BOOKING_ZONE_URL=http://erp-booking:3003
ENV POS_ZONE_URL=http://erp-pos:3004
ENV HR_ZONE_URL=http://erp-hr:3005
ENV BI_ZONE_URL=http://erp-bi:3006
ENV AI_ZONE_URL=http://erp-ai:3007
ENV SYSTEM_ZONE_URL=http://erp-system:3008

RUN pnpm install --frozen-lockfile || pnpm install
RUN pnpm --filter @erp/shell... build

FROM node:26-alpine AS runner

WORKDIR /app
ENV NODE_ENV=production
ENV CRM_ZONE_URL=http://erp-crm:3002
ENV BOOKING_ZONE_URL=http://erp-booking:3003
ENV POS_ZONE_URL=http://erp-pos:3004
ENV HR_ZONE_URL=http://erp-hr:3005
ENV BI_ZONE_URL=http://erp-bi:3006
ENV AI_ZONE_URL=http://erp-ai:3007
ENV SYSTEM_ZONE_URL=http://erp-system:3008

RUN npm install -g pnpm@10.33.2

COPY --from=builder /app ./

EXPOSE 3000

CMD ["pnpm", "--filter", "@erp/shell", "start"]
