# hello-microservice-typescript

Minimal microservice in TypeScript and Node.js with `/health` and `/hello` endpoints, packaged in a Docker container.

## Endpoints

- `GET /health` -> `200` `{"status":"UP"}`
- `GET /hello` -> `200` `{"message":"Hello World"}`

## Run

You can run this microservice either with Docker or locally using Node.js.

### With Docker

```bash
docker build -t hello-microservice-typescript .
docker run --rm -p 8080:8080 hello-microservice-typescript
```

### Locally

```bash
npm install
npm run build
npm start
```

## Quick tests

```bash
curl -sf http://localhost:8080/health
curl -sf http://localhost:8080/hello
```

## License

This code is released under the MIT License. See LICENSE file.
