# TestSpot for Jira

Панель TestSpot в задаче Jira: связанные тест-кейсы, прогоны и дефекты.
Панель предназначена для просмотра; прогоны создаются в TestSpot.

## Jira Data Center / Server

Скачайте комплект из [Releases](https://github.com/testspot-hq/testspot-jira/releases/latest):

- `testspot-jira-panel-0.1.2.jar` — плагин для загрузки через **Manage apps → Upload app**.
- `testspot-jira-panel-0.1.2-dc.zip` — JAR, файлы панели, инструкция и контрольные суммы.
- `INSTALL.md` — инструкция для администратора.
- `SHA256SUMS` — контрольные суммы файлов релиза.

**В v0.1.2** адрес TestSpot задаётся в **Manage apps → TestSpot Jira panel → Configure**.
Перед сохранением разместите секрет в `<local-jira-home>/testspot/panel.secret` на каждом узле Jira.
Настройки применяются без перезапуска. Существующие установки используют прежние параметры JVM до первого сохранения.
Подробности в [инструкции](INSTALL.md).

Каждый пользователь подключает свою учётную запись TestSpot.

## Jira Cloud

Cloud использует отдельное приложение **Atlassian Forge**. JAR и ZIP этого репозитория
предназначены только для Data Center / Server. Публикация GitHub-релиза не обновляет
установку Cloud: она обновляется отдельно через Forge.

## Какие прогоны отображаются

Панель показывает прогон, связанный с задачей Jira напрямую, либо содержащий результат,
связанный с этой задачей. Связь задачи с тест-кейсом не добавляет автоматически все прогоны кейса.

[TestSpot CLI](https://github.com/testspot-hq/testspot-cli) — загрузка результатов автотестов из CI.
