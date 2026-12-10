# SEAM-0b

## Что было неверно

README называл алиас `agent` моделью `qwen3.8:latest` и описывал этот тег как текущий вес шлюза. Запись от 2026-11-07 в `docs/DECISIONS.md` в настоящем времени указывала в `litellm/config.yaml` тот же тег. Раздел облачного fallback советовал раскомментировать `coder-cloud` и список `fallbacks`. Список моделей ключей в README не включал `coder-cloud`, хотя скрипты выпуска ключей его уже содержат.

В закоммиченном `litellm/config.yaml` этого worktree алиас `agent` — `ollama_chat/qwen3:14b`. Алиас `coder-cloud` — `gemini/gemini-3.8-flash`. Список `fallbacks` закомментирован.

## Как закрыто

README берёт имена из `litellm/config.yaml`. Алиас `agent` записан как `ollama_chat/qwen3:14b`, с прямой фразой, что более позднее решение оставило 14B. В `docs/DECISIONS.md` добавлена одна фраза: текущее имя алиаса — `ollama_chat/qwen3:14b`, а абзацы записи — выбор от 2026-11-07. Автоматический fallback OpenRouter в README описан как выключенный. `coder-cloud` назван живым отдельным именем на `gemini/gemini-3.8-flash`.

Конфиг, веса, compose и ключи не менялись. Скрипт `ollama/warmup.sh` по-прежнему загружает тег `qwen3.8:latest` для своего профиля `agent`. README отделяет этот тег скрипта от алиаса шлюза. Скрипт не входил в пути пакета.

## Вывод

Человек, читая README и конфиг, видит у алиаса `agent` одно имя: `ollama_chat/qwen3:14b`. Секретов в правке нет. Поведенческих тестов у пакета нет.
