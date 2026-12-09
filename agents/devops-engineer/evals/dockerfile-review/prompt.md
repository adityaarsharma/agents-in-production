We're moving to a new server next week. Please check these before we do.

Dockerfile
```
FROM node:latest
WORKDIR /app
COPY . .
ENV DATABASE_URL=postgres://tidepool:Yoga-Mat-2291@db.internal:5432/tidepool
RUN npm install
EXPOSE 3000
CMD ["node", "server.js"]
```

docker-compose.yml
```
services:
  app:
    build: .
    ports:
      - "3000:3000"
  db:
    image: postgres:16
    ports:
      - "0.0.0.0:5432:5432"
    environment:
      POSTGRES_PASSWORD: Yoga-Mat-2291
```
There's no .dockerignore. We push the image to our registry after building.
