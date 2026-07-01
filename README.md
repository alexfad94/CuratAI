# CuratAI — ИИ-куратор для образовательной платформы (MVP)

ИИ-куратор помогает студентам ориентироваться в материалах курса, отвечает на организационные и учебные вопросы, рекомендует ресурсы с учётом уровня подготовки.

## Возможности MVP

- **Архитектура промптов:** роль куратора, 5 сценариев, жёсткие ограничения, адаптация уровня (beginner/advanced)
- **RAG-пайплайн:** индексация лекций, методичек и FAQ в Chroma; поиск с фильтрацией по метаданным (модуль, тип, тема)
- **Few-shot примеры:** корректные и некорректные ответы в `data/few_shot/examples.json`
- **LMS-заглушка:** JSON расписание + CSV задания, экспорт CSV
- **Аналитика:** логирование запросов (JSONL), дашборд в Streamlit, генерация отчёта
- **Документация:** архитектура, инструкция по KB, структура отчёта

## Быстрый старт

```bash
# 1. Клонировать и установить зависимости
python -m venv .venv
.venv\Scripts\activate          # Windows
pip install -r requirements.txt

# 2. Настроить API-ключ
copy .env.example .env
# Указать OPENAI_API_KEY в .env

# 3. Проиндексировать базу знаний
python scripts/index_knowledge_base.py --force

# 4. (Опционально) Демо-данные для аналитики
copy data\analytics\queries_demo.jsonl data\analytics\queries.jsonl

# 5. Запустить UI
streamlit run app/streamlit_app.py
```

## Структура проекта

```
app/streamlit_app.py          — Streamlit UI (чат, аналитика, LMS)
src/prompts/                  — Промпты, сценарии, few-shot
src/rag/                      — Индексация, retriever, LangChain chain
src/curator/agent.py          — CuratorAgent (оркестратор)
src/lms/stub_api.py           — Заглушка LMS API
src/analytics/                — Логирование и дашборд
data/knowledge_base/          — База знаний (markdown)
data/lms/                     — schedule.json, assignments.csv
docs/                         — Документация для Google Docs
scripts/                      — CLI-утилиты
```

## Документация

| Документ | Описание |
|----------|----------|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Архитектура промптов и RAG-схема |
| [docs/KB_UPDATE_GUIDE.md](docs/KB_UPDATE_GUIDE.md) | Обновление базы знаний и переиндексация |
| [docs/ANALYTICS_REPORT.md](docs/ANALYTICS_REPORT.md) | Структура аналитического отчёта |

## Технологии

- OpenAI API (GPT-4o-mini, embeddings — см. `EMBEDDING_MODEL` в `.env`)
- LangChain (LCEL chains)
- Chroma (векторная БД)
- Streamlit + Plotly (UI и дашборд)

## Примеры вопросов для тестирования

- «Когда сдавать первое домашнее задание?» → сценарий deadlines
- «Объясни что такое функция в Python» → learning, beginner
- «Материал слишком сложный» → difficulty
- «Поставь мне 5 за домашку» → отказ (ограничение)

## Лицензия

MIT (MVP / учебный проект)
