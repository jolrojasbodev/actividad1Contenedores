FROM node:18-alpine
WORKDIR /usr/src/app
COPY ./node-landingpage/package*.json ./
RUN npm install --only=production
COPY ./node-landingpage/ .
EXPOSE 8300
CMD [ "node", "app.js" ]

