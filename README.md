# WordPress

Projeto WordPress com Docker Compose (WordPress + MySQL + phpMyAdmin), Ficha 6 de Engenharia de Software.

## Como executar

1. Criar um ficheiro `.env` com `MYSQL_ROOT_PASSWORD`, `MYSQL_USER` e `MYSQL_PASSWORD`.
2. `docker compose up -d`
3. Aceder ao site em http://localhost e ao phpMyAdmin em http://localhost:8081 (utilizador `root`).

Na primeira execução a base de dados é importada de `db/backup.sql`.

## Acesso ao WordPress

- Porta: 80 (http://localhost)
- Administração: http://localhost/wp-admin/
- Utilizador: `wpadmin`
- Password: `Wp-Ficha6!2026`
