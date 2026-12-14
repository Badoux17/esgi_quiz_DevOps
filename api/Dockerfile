FROM node:22-alpine

WORKDIR /app

RUN apk add python3 make g++

COPY package.json yarn.lock ./
RUN yarn install

COPY tsconfig.json tsconfig.json 
COPY src src

CMD yarn dev
