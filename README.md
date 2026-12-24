# Anubis

A hands-on project for exploring how Anubis evaluates incoming web requests, challenges suspicious clients, and helps protect an application from unwanted traffic.

![Anubis challenge screen](assets/anubis-challenge.png)

## Start

```sh
cp .env.example .env
```

Set `DOMAIN` and `ACME_EMAIL` in `.env`, then start the stack:

```sh
docker compose up --build -d
```

Open <https://localhost>. The local certificate may trigger a browser warning. For a public domain, point DNS to the server and allow ports 80 and 443. Anubis uses in-memory state, which clears when its container restarts.
