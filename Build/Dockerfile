FROM node:26-alpine3.23

LABEL maintainer="andre"

RUN mkdir /var/node

WORKDIR /var/node

COPY app.js .

EXPOSE 3000

CMD ["node", "app.js"]