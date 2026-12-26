# Engineering changes

## YaMDb · one team project, two repositories

**yamdb-docker**

- [Route requests through Nginx](https://github.com/TiEnddd/yamdb-docker/commit/9cbc18aca9503d22a374c561852013960f2605c2) — added Compose services for PostgreSQL, Django and Nginx. The proxy serves static files and media separately and forwards other requests to `web:8000`.

**yamdb-deployment**

- [Separate dependency installation from application code](https://github.com/TiEnddd/yamdb-deployment/commit/ee7d2cecd30966163f61bba10a0ad48d09e66e32) — moved the requirements copy and pip install ahead of the full source copy so Docker can reuse the dependency layer when only application files change.
- [Adjust the CI working directory](https://github.com/TiEnddd/yamdb-deployment/commit/c37625b4fd07cefc0bc81d7553853f6ffd1c666d) — installed dependencies from `api_yamdb/requirements.txt` at the repository root, then switched to the application directory for `python manage.py test`.

## Yatube · REST API

- [Enforce author permissions](https://github.com/TiEnddd/yatube-rest-api/commit/54f187a42bb5a2d6d7690597ff963b9ee42ab8a8) — applied `IsAuthorOrReadOnly` to both post and comment viewsets.
- [Document response formats](https://github.com/TiEnddd/yatube-rest-api/commit/f8218f698bf1d100ef1843bcf3437e97e4b9741c) — added JSON examples for a paginated post list and an individual comment.
