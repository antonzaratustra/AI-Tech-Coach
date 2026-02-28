# Roadmap: Production AI Automation Engineer

> Приоритет: AI Solution Engineer (Advanced Automation)
> Обновлён: 2026-02-27

## 1. Low-code Orchestration & Architecture (n8n Expert)
- [x] n8n Workflows — **production**
- [ ] Data Manipulation:
    - [ ] [Base] Работа с JSON: структура items, json, binary — **in_progress**
    - [ ] [Base] JS в нодах Code: .map(), .filter(), .reduce(), .find(), Luxon — **planned**
    - [ ] [Advanced] Слияние данных (Merge): Enrich Input, Keep Key Matches — **planned**
    - [ ] [Advanced] Binary Data: Base64, PDF/CSV parsing — **planned**
- [ ] Architecture & Logic:
    - [ ] [Base] Error Handling: Error Trigger, логи в ТГ — **planned**
    - [ ] [Base] Loops & Split in Batches: работа с большими данными — **planned**
    - [ ] [Advanced] Wait & Webhooks: асинхронные процессы — **planned**
    - [ ] [Advanced] Sub-workflows: разбиение сценариев, передача данных — **planned**
- [ ] Infrastructure (Self-hosted):
    - [ ] [Advanced] ENV VARS для безопасности — **planned**
    - [ ] [Advanced] Режимы запуска: Main vs Worker vs Webhook (Queue mode) — **planned**

## 2. Applied AI Engineering
- [ ] LLM Integration & Prompt Engineering:
    - [ ] [Base] OpenAI API (Chat Completions, Vision) — **planned**
    - [ ] [Base] Управление контекстом и токенами — **planned**
    - [ ] [Advanced] Structured Outputs (Function Calling / JSON Mode) — **planned** (Sprint 1)
    - [ ] [Advanced] Alternative Models: Claude 3.5, Gemini, DeepSeek (OpenRouter) — **planned**
- [ ] RAG (Retrieval-Augmented Generation):
    - [ ] [Base] Векторный поиск: Pinecone или Supabase Vector — **planned**
    - [ ] [Base] Embeddings: понимание моделей — **planned**
    - [ ] [Advanced] Chunking Strategies: Markdown Splitter, overlap — **planned**
    - [ ] [Advanced] Hybrid Search & Re-ranking (Cohere) — **planned**
- [ ] AI Agents:
    - [ ] [Advanced] Tools Use: создание автономных агентов — **planned**
    - [ ] [Advanced] Frameworks: логика LangChain / LangGraph — **planned**

## 3. Клиенты CLI для LLM
- Статус: in_progress
- Цель: Уверенное использование и понимание принципов работы CLI-клиентов для взаимодействия с LLM, включая их интеграцию в рабочие процессы.

    ### Gemini CLI
    - Статус: done
    - Подпункты изучения:
        - [x] Установка и первичная настройка — **validated**
        - [x] Основные команды и их параметры — **validated**
        - [x] Работа с контекстом и историей сессий — **validated**
        - [x] Интеграция с редакторами (если применимо) — **validated**
        - [x] Использование advanced функций (skills, sub-agents, tool usage) — **validated**
        - [x] Мультимодальность (Images, Audio, PDF, YouTube) — **validated** (Soverkh plana)
        - [ ] Написание собственных скриптов/автоматизация с Gemini CLI — **in_progress**
        - [ ] Отладка и устранение проблем — **planned**

    ### QWEN Code (CLI клиент)
    - Статус: planned
    - Подпункты изучения:
        - Установка и первичная настройка
        - Основные команды и их параметры
        - Взаимодействие с моделью QWEN через CLI
        - Особенности работы с кодом (генерация, рефакторинг, отладка)
        - Сравнение с Gemini CLI (преимущества, недостатки, сценарии использования)
        - Автоматизация задач с QWEN Code CLI
        - Изучение документации и примеров использования

## 4. Backend & Coding (Foundation)
- [ ] Python (Scripting & Microservices):
    - [x] Requests: отправка HTTP запросов — **validated**
    - [ ] [Base] Pandas: обработка Excel/CSV таблиц — **planned**
    - [ ] [Advanced] FastAPI / Flask: написание микросервисов — **planned** (Sprint 2)
    - [ ] [Advanced] Telegram Bots (aiogram): FSM логика — **planned**
- [ ] JavaScript (Node.js):
    - [ ] [Base] ES6 syntax: Destructuring, Arrow functions — **in_progress**
    - [ ] [Advanced] External Libraries в n8n (npm packages) — **planned**
- [ ] Databases (SQL & NoSQL):
    - [ ] [Base] CRUD (Select, Insert, Update, Delete) — **in_progress**
    - [ ] [Advanced] JSONB: работа с логами AI — **planned**
    - [ ] [Advanced] RLS & Vector extension (pgvector) в Supabase — **planned**

## 4. CRM & Ecosystems
- [ ] AmoCRM:
    - [ ] [Base] Работа со сделками/контактами — **planned**
    - [ ] [Advanced] API V4, кастомные поля, Salesbot API — **planned**
- [ ] Bitrix24 (High Priority):
    - [ ] [Target] Webhooks: Входящие/Исходящие — **planned** (Sprint 1)
    - [ ] [Target] REST API: crm.deal.add, crm.lead.list — **planned** (Sprint 1)
- [ ] Google Workspace:
    - [ ] [Base] Sheets, Drive, Docs — **planned**
    - [ ] [Advanced] Apps Script: кастомная логика через скрипты — **planned**

## 5. DevOps & Infrastructure
- [ ] Docker:
    - [ ] [Base] Запуск контейнеров (docker run) — **planned**
    - [ ] [Advanced] Docker Compose (n8n + Postgres + Redis) — **planned**
- [ ] Server Admin (Linux):
    - [ ] [Base] SSH, htop, работа с файлами — **in_progress**
    - [ ] [Advanced] Nginx / Traefik: обратный прокси и HTTPS — **planned**
- [ ] Git:
    - [ ] [Base] Commit, Push, Pull — **planned**
    - [ ] [Advanced] Backup n8n JSON сценариев — **planned**

---

## План обучения (Спринты)

### Спринт 1 (Ближайшая неделя)
1. **Bitrix24 API:** Изучение документации, тестовый вебхук.
2. **Structured Output (OpenAI):** Гарантированный JSON в n8n.
3. **Оформить GitHub:** Примеры Python-скриптов.

### Спринт 2 (Месяц)
1. **FastAPI:** Первый микросервис-прокладка.
2. **Advanced RAG:** Re-ranking.
3. **SQL Join/JSONB:** Сложные запросы в Supabase.
