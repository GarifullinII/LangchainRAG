# LangchainRAG

Небольшой проект с RAG (Retrieval-Augmented Generation) на базе LangChain, OpenAI и локального векторного хранилища ChromaDB.

## Используемые технологии

- Python 3.11
- LangChain
- langchain-openai
- langchain-chroma
- langchain-community
- langchain-text-splitters
- OpenAI API
- ChromaDB для хранения эмбеддингов
- Beautiful Soup 4 (`bs4`) для извлечения содержимого веб-страницы
- `python-dotenv` для загрузки переменных окружения из `.env`
- Virtual environment (`venv`) для изоляции зависимостей

## Структура проекта

- `data/` - локальные текстовые данные проекта
- `rag_data.py` - загрузка статьи, разбиение текста на чанки, создание эмбеддингов и запись в `chroma_db/`
- `query_rag.py` - выполнение вопроса к локальной RAG-базе и генерация ответа через OpenAI
- `chroma_db/` - локальная база Chroma с сохранёнными эмбеддингами
- `.env.example` - пример переменных окружения без секретов

## Безопасность ключей

OpenAI API key не должен храниться в исходниках и не должен попадать в git.

Используйте локальный файл `.env`:

```env
OPENAI_API_KEY=openai_api_key
```

В коде ключ берётся только из переменной окружения `OPENAI_API_KEY`. Прямой вывод ключа в консоль из `rag_data.py` удалён.

## Как работает проект

1. `rag_data.py` загружает статью про prompt engineering по URL.
2. Текст очищается и разбивается на чанки через `RecursiveCharacterTextSplitter`.
3. Для чанков создаются эмбеддинги `text-embedding-3-small`.
4. Эмбеддинги сохраняются в локальную базу Chroma.
5. `query_rag.py` ищет релевантные фрагменты и отправляет их в `gpt-4o-mini` для ответа.

## Запуск

1. Создать и активировать виртуальное окружение.
2. Установить зависимости проекта.
3. Создать локальный `.env` на основе `.env.example`.
4. Запустить индексацию: `python rag_data.py`
5. Выполнить запрос к базе: `python query_rag.py`
