FROM node:24-alpine@sha256:7d55d6023106f9c90ddf946e98fcbc979b53c2f5141e7b5b9fd3d115330e832a
WORKDIR /usr/src/app/
COPY package.json yarn.lock app.js run.sh ./
RUN yarn install --frozen-lockfile
ENV NODE_ENV=production

EXPOSE 3540
ENTRYPOINT [ "sh", "-c", "/usr/src/app/run.sh" ]
