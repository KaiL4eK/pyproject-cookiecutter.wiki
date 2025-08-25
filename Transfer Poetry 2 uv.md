# Миграция проекта с Poetry на `uv`

Эта инструкция поможет перевести существующий проект на Poetry (как до 2.0, так и 2.x) на **[uv](https://docs.astral.sh/uv/)** — быстрый менеджер пакетов и проектов от Astral.

> Ключевые идеи:
>
> * `uv` хранит блокировки в `uv.lock` и читает зависимости из стандартного `[project]` (PEP 621) + `dependency-groups`. ([Astral Docs][1])
> * Доп. индексы и привязки пакетов задаются в `[[tool.uv.index]]` и `[tool.uv.sources]`. ([Astral Docs][2])
> * Есть автоматический конвертер из Poetry: `uvx migrate-to-uv`. ([Stack Overflow][3], [GitHub][4])
> * `uv run` заменяет `poetry run`, а `uvx` — быстрый запуск CLI-инструментов без установки в проект. ([Astral Docs][5])
> * Лок/синхронизация в `uv` выполняются автоматически при `uv run`, либо вручную через `uv lock`/`uv sync`. ([Astral Docs][6])

---

## 1) Подготовка

1. Установите `uv` (см. официальную документацию по вашей ОС).
2. Зафиксируйте состояние проекта:

   ```bash
   git add -A && git commit -m "chore: before migrating to uv"
   ```

---

## 2) Автоматическая миграция (рекомендуется)

В корне проекта выполните:

```bash
# запустит конвертер без установки его в проект
uvx migrate-to-uv
# затем соберёт lock-файл и/или установит зависимости
uv lock
uv sync
```

Что делает `migrate-to-uv`:

* переписывает `pyproject.toml` на формат, совместимый с `uv`;
* переносит метаданные проекта, зависимости, группы, источники (git/url/path), entry points;
* удаляет `poetry.lock`. После — выполните `uv lock`. ([GitHub][4], [Stack Overflow][3])

> Если конвертер не подходит (кастомные плагины и т.п.), используйте ручной путь ниже.

---

## 3) Ручная миграция `pyproject.toml`

### 3.1) Базовая структура `uv`

В `uv` используются:

* `[project]` — метаданные и основные зависимости (PEP 621);
* `[dependency-groups]` — группы зависимостей для разработки/тестов и т.д.;
* `[project.optional-dependencies]` — «экстра» для публикации (фичи пакета). ([Astral Docs][1], [GitHub][7], [Python Packaging][8])

### 3.2) Если у вас Poetry **< 2.0**

* Перенесите поля из `[tool.poetry]` в стандартный `[project]`.
* `tool.poetry.dependencies` → `project.dependencies`.
* `tool.poetry.dev-dependencies` **или** `tool.poetry.group.dev.dependencies` → `[dependency-groups.dev]`.
* Экстра (если были) перенесите в `[project.optional-dependencies]`.
* `build-system` для Poetry можно удалить; `uv` использует `pyproject.toml` напрямую. (Если публикуете пакет — `uv build`/`uv publish`.) ([Astral Docs][9])

### 3.3) Если у вас Poetry **≥ 2.0**

Poetry 2.x уже понимает `[project]` (PEP 621), но мог сохранять части в `tool.poetry`.

* Убедитесь, что основные поля и `dependencies` находятся в `[project]`.
* Группы зависимостей Poetry перенесите в `[dependency-groups]`.
* Экстра перенесите в `[project.optional-dependencies]`. ([Poetry][10])

### 3.4) Индексы и источники

Если вы использовали альтернативные индексы (например, PyTorch wheels) или закрепляли пакет за индексом:

```toml
[tool.uv.sources]
torch = { index = "pytorch" }

[[tool.uv.index]]
name = "pytorch"
url = "https://download.pytorch.org/whl/cpu"
# можно пометить индекс как default/explicit при необходимости
```

([Astral Docs][2])

### 3.5) Финализация

```bash
# создаст/обновит uv.lock
uv lock
# установит зависимости в виртуальную среду проекта
uv sync
```

`uv run` автоматически выполнит lock/sync при необходимости. ([Astral Docs][6])

---

## 4) Замена `poetry run` в Makefile и pre-commit

### 4.1) Makefile

Базовое правило:

* **Было:** `poetry run <команда>`
* **Стало:** `uv run <команда>`

Примеры:

```makefile
# тесты
test:
	uv run pytest -q

# линтеры
lint:
	uv run ruff check .

# форматирование
format:
	uv run ruff format

# локальный запуск приложения
serve:
	uv run python -m mypkg.app
```

`uv run` гарантирует выполнение в среде проекта и при необходимости синхронизирует зависимости. ([Astral Docs][5])

Когда использовать `uvx`:

* если инструмент **не** является зависимостью проекта (вы не хотите тащить его в `pyproject`), вызывайте его как «одноразовый» инструмент:

  ```bash
  uvx ruff@latest check .
  ```

  `uvx` — синоним `uv tool run` (есть поддержка фиксации версии через `@<ver>` или `--from`). ([Astral Docs][11])

### 4.2) `.pre-commit-config.yaml`

Если в конфиге до этого были явные вызовы `poetry run ...` в `entry`, замените их на:

```yaml
- repo: local
  hooks:
    - id: ruff
      name: ruff (uvx)
      language: system
      entry: uvx ruff@latest check
      files: \.py$
```

([Astral Docs][12])

---

## 5) Сопоставление команд Poetry ↔︎ uv

| Задача                         | Poetry              | uv                                  |
| ------------------------------ | ------------------- | ----------------------------------- |
| Установка зависимостей         | `poetry install`    | `uv sync`                           |
| Добавить зависимость           | `poetry add <pkg>`  | `uv add <pkg>`                      |
| Обновить версии                | `poetry update`     | `uv lock --upgrade` затем `uv sync` |
| Запустить команду в env        | `poetry run ...`    | `uv run ...`                        |
| Сборка пакета                  | `poetry build`      | `uv build`                          |
| Публикация                     | `poetry publish`    | `uv publish`                        |
| Одноразовый запуск инструмента | `poetry run <tool>` | `uvx <tool>` (= `uv tool run`)      |

Ссылки: автоматич. lock/sync, build/publish, `uvx`. ([Astral Docs][6])

---

## 6) CI/CD и Docker (кратко)

* В CI замените шаги `poetry install` → `uv sync`, а запуск тестов — через `uv run pytest`.
* При сборке образов используйте кеширование `UV_CACHE_DIR` и копирование `pyproject.toml` + `uv.lock` до шага `uv sync` для слоёв с зависимостями.
* Для публикации артефактов: `uv build` и при необходимости `uv publish`. ([Astral Docs][9])

---

## 5) Чек-лист миграции

* [ ] `pyproject.toml` переведён на `[project]` + `dependency-groups` + (по необходимости) `tool.uv.*`. ([Astral Docs][1])
* [ ] Выполнены `uv lock` и `uv sync`, создан `uv.lock`. ([Astral Docs][6])
* [ ] Все вызовы `poetry run` в **Makefile** и **.pre-commit-config.yaml** заменены на `uv run`/`uvx`. ([Astral Docs][5])
* [ ] `poetry.lock` удалён из репозитория, `uv.lock` добавлен.
* [ ] CI/Docker-скрипты обновлены.
* [ ] Хуки `uv-pre-commit` (опционально) добавлены для поддержания lock/export. ([Astral Docs][13])

---

## Полезные ссылки

* Команды CLI `uv` и поведение `uv run`/sync/lock. ([Astral Docs][5])
* Инструменты/`uvx`. ([Astral Docs][12])
* Индексы и источники. ([Astral Docs][2])
* Авто-миграция `migrate-to-uv`. ([Stack Overflow][3], [GitHub][4])
* pre-commit + `uv` (официальные хуки и ускорение через pre-commit-uv). ([Astral Docs][13], [PyPI][15])

---

Если хотите, могу пробежаться по вашему `pyproject.toml`/Makefile/`.pre-commit-config.yaml` и подготовить PR с конкретными изменениями.

[1]: https://docs.astral.sh/uv/concepts/projects/dependencies/?utm_source=chatgpt.com "Managing dependencies | uv - Astral Docs"
[2]: https://docs.astral.sh/uv/concepts/indexes/?utm_source=chatgpt.com "Package indexes | uv - Astral Docs"
[3]: https://stackoverflow.com/questions/79118841/how-can-i-migrate-from-poetry-to-uv-package-manager?utm_source=chatgpt.com "How can I migrate from Poetry to UV package manager?"
[4]: https://github.com/mkniewallner/migrate-to-uv?utm_source=chatgpt.com "mkniewallner/migrate-to-uv"
[5]: https://docs.astral.sh/uv/reference/cli/?utm_source=chatgpt.com "Commands | uv - Astral Docs"
[6]: https://docs.astral.sh/uv/concepts/projects/sync/?utm_source=chatgpt.com "Locking and syncing | uv - Astral Docs"
[7]: https://github.com/astral-sh/uv/issues/9011?utm_source=chatgpt.com "What's the difference between `optional-dependencies ..."
[8]: https://packaging.python.org/en/latest/guides/writing-pyproject-toml/?utm_source=chatgpt.com "Writing your pyproject.toml - Python Packaging User Guide"
[9]: https://docs.astral.sh/uv/guides/package/?utm_source=chatgpt.com "Building and publishing a package | uv - Astral Docs"
[10]: https://python-poetry.org/blog/announcing-poetry-2.0.0/?utm_source=chatgpt.com "Announcing Poetry 2.0.0 | Blog"
[11]: https://docs.astral.sh/uv/guides/tools/?utm_source=chatgpt.com "Using tools | uv - Astral Docs"
[12]: https://docs.astral.sh/uv/concepts/tools/?utm_source=chatgpt.com "Tools | uv - Astral Docs"
[13]: https://docs.astral.sh/uv/guides/integration/pre-commit/?utm_source=chatgpt.com "Using uv with pre-commit - Astral Docs"
[14]: https://github.com/astral-sh/uv-pre-commit?utm_source=chatgpt.com "astral-sh/uv-pre-commit"
[15]: https://pypi.org/project/pre-commit-uv/?utm_source=chatgpt.com "pre-commit-uv"
[16]: https://adamj.eu/tech/2025/05/07/pre-commit-install-uv/?utm_source=chatgpt.com "pre-commit: install with uv - Adam Johnson"
[17]: https://www.python4data.science/en/24.3.0/productive/git/advanced/hooks/pre-commit.html?utm_source=chatgpt.com "pre-commit framework - Python for Data Science 24.3.0"
