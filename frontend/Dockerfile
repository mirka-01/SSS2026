FROM node:20-alpine AS build

WORKDIR /app

RUN apk add --no-cache git

RUN git clone https://github.com/mmenapace/SomeBankingApp.git /tmp/repo && \
    cp -r /tmp/repo/frontend/. /app/ && \
    rm -rf /tmp/repo && \
    sed -i "s|http://127.0.0.1:8000|/api|g" /app/src/app/core/services/bank.services.ts

RUN npm ci

RUN npm run build && \
    if [ -d dist/SomeBankingFrontend/browser ]; then \
      cp -r dist/SomeBankingFrontend/browser /app/out; \
    else \
      cp -r dist/SomeBankingFrontend /app/out; \
    fi

FROM nginx:alpine

COPY --from=build /app/out /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
