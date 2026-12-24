# Anubis

A hands-on project for exploring how Anubis evaluates incoming web requests, challenges suspicious clients, and helps protect an application from unwanted traffic.

## Start

```sh
cp .env.example .env
```

Set `DOMAIN` and `ACME_EMAIL` in `.env`. Add a signing key once:

```sh
printf 'ANUBIS_PRIVATE_KEY=%s\n' "$(od -An -N32 -tx1 /dev/urandom | tr -d ' \n')" >> .env
docker compose up --build -d
```

Open <https://localhost>. The local certificate may trigger a browser warning. For a public domain, point DNS to the server and allow ports 80 and 443.
