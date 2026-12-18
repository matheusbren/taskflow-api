# TaskFlow API

API REST para gerenciar projetos, tarefas e tags, feita com Laravel 12, MySQL e Docker.

## Estrutura

- [compose.yaml](compose.yaml): orquestração Docker (serviços `php` e `mysql`)
- [dockerfile](dockerfile): imagem PHP da aplicação
- [src](src): código Laravel da API

## Documentação

- Guia da aplicação Laravel: [src/README.md](src/README.md)
- Documentação da API: [src/docs/API.md](src/docs/API.md)
- Swagger UI (com app rodando): http://localhost:8000/docs/index.html
- OpenAPI YAML (com app rodando): http://localhost:8000/docs/openapi.yaml

## Subir projeto (Docker)

```bash
cp src/.env.example src/.env
docker compose build
docker compose run --rm --no-deps php composer install
docker compose up -d
docker compose exec php php artisan key:generate
docker compose exec php php artisan migrate
```

O `composer install` baixa as bibliotecas do PHP para a pasta `src/vendor`, que não fica no repositório.
