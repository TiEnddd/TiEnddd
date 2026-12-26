# Engineering changes

## YaMDb · one team project, two repositories

**yamdb-docker**

- [Route requests through Nginx](https://github.com/TiEnddd/yamdb-docker/commit/1ae27a7e70456b5522abdd5c42b946dbdfe3f979) — added Compose services for PostgreSQL, Django and Nginx. The proxy serves static files and media separately and forwards other requests to `web:8000`.

**yamdb-deployment**

- [Separate dependency installation from application code](https://github.com/TiEnddd/yamdb-deployment/commit/169da759ee74ea6314ea44ab2941b45ad07770a6) — moved the requirements copy and pip install ahead of the full source copy so Docker can reuse the dependency layer when only application files change.
- [Adjust the CI working directory](https://github.com/TiEnddd/yamdb-deployment/commit/107545a15ad6eb9e7673f8770d9b9d581896a2ae) — installed dependencies from `api_yamdb/requirements.txt` at the repository root, then switched to the application directory for `python manage.py test`.

## Yatube · REST API

- [Enforce author permissions](https://github.com/TiEnddd/yatube-rest-api/commit/83013d17a9147f60cdcf5cb89a277599cba2286a) — applied `IsAuthorOrReadOnly` to both post and comment viewsets.
- [Document response formats](https://github.com/TiEnddd/yatube-rest-api/commit/7226153be49e378a7fb88f7328a63ac44a220ad7) — added JSON examples for a paginated post list and an individual comment.
