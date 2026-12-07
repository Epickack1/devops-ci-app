# devops-ci-app

Учебное Flask-приложение для практической работы № 10.

GitHub Actions выполняет Pylint, pytest, сборку Docker-образа и проверку запущенного контейнера. Образ публикуется в GitHub Container Registry при отправке изменений в `main`.

- Проверка жизнеспособности — `/health`.
- Образ — `ghcr.io/epickack1/devops-ci-app`.
- Workflow — `.github/workflows/ci.yml`.
