# mca-infra-docs
Docker setup, documentation and team guides

## API tests

Shared Postman collections for the backend live in [`postman/`](postman/README.md). Run them after any backend change: `npx newman run postman/mca-core.postman_collection.json -e postman/local.postman_environment.json`.
