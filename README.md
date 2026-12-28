# TrainGuide 🏋️

Веб-платформа для генерации персональных планов тренировок на основе искусственного интеллекта.

🔗 **Репозиторий:** [github.com/tostchinsanaa-ai/trainguide-service](https://github.com/tostchinsanaa-ai/trainguide-service)

---

## О проекте

TrainGuide - это платформа где пользователь заполняет форму из трёх шагов (цели, параметры нагрузки, личные данные) и получает персональный план тренировок, сгенерированный через Claude API. Платформа построена на гибридной микросервисной архитектуре: Django-монолит отвечает за интерфейс и бизнес-логику, шесть независимых FastAPI-микросервисов выполняют специализированные задачи в фоне через Redis.

---

## Презентация проекта 
[📄 Открыть презентацию](presentation/trainpptx.pdf)

---

## Архитектура

<img src="presentation/architecture.jpg" alt="Архитектура" width="800">


---
## Стек технологий

**Backend:**
- Python 3.12, Django 6, FastAPI, SQLAlchemy 2.0
- PostgreSQL (7 отдельных баз данных), Redis
- Anthropic Claude API (claude-sonnet)
- ReportLab (генерация PDF с кириллицей)
- django-taggit, django-markdownx

**Frontend:**
- Tailwind CSS (CDN), Vanilla JavaScript, HTML5
- Тёмная и светлая тема через localStorage

**DevOps:**
- Docker, Docker Compose
- Gunicorn, Nginx
- 9 контейнеров: Django, Redis, PostgreSQL, 6 микросервисов

---

## Функциональность

- **Генератор тренировок** - форма из 3 шагов, асинхронная генерация через Claude API, JS-поллинг статуса, три состояния страницы (ожидание / готово / ошибка)
- **Выполнение тренировки** - чекбоксы упражнений, прогресс-бар, завершение сессии
- **История тренировок** - список с фильтрами по статусу
- **AI-советник** - чат по вопросам фитнеса и питания через Claude API
- **Аналитика** - статистика в профиле: тренировок создано/завершено, процент выполнения, серия дней, любимая цель
- **Уведомления** - колокольчик в навбаре с бейджем, дропдаун с историей
- **PDF-экспорт** - скачивание готовой тренировки в PDF
- **Расписание** - настройка дней и времени напоминаний
- **Статьи** - раздел публикаций с полнотекстовым поиском и тегами
- **Аутентификация** - регистрация, вход, смена и сброс пароля через email

---

## Микросервисы

| Сервис | Порт | База данных | Описание |
|--------|------|-------------|----------|
| workout-service | 8001 | wrkdb | Генерация тренировок через Claude API, тройной парсинг JSON ответа |
| analytics-service | 8002 | analyticsdb | Пересчёт агрегатов при каждом событии: completion_rate, streak, favorite_goal |
| notification-service | 8003 | notifdb | Сохранение уведомлений, счётчик непрочитанных для context processor |
| export-service | 8004 | exportdb | Генерация PDF через ReportLab, DejaVu шрифты для кириллицы в Linux |
| advisor-service | 8005 | advisordb | Синхронный HTTP без Redis, история диалогов, системный промпт |
| schedule-service | 8006 | scheduledb | Планировщик каждые 1 мин, ReminderLog защита от повторных отправок |

---

## Запуск через Docker 

### 1. Клонировать репозиторий

```bash
git clone https://github.com/tostchinsanaa-ai/trainguide-service
cd trainguide-service
```

### 2. Настроить переменные окружения

Скопировать `.env.docker` файлы из папки `docker/` в каждый сервис:

```bash
# В trainguide/.env.docker и workout-service/.env.docker и advisor-service/.env.docker
ANTHROPIC_API_KEY=ваш_ключ_здесь
```

Остальные переменные уже настроены для Docker.

### 3. Запустить

```bash
docker-compose up --build
```

### 4. Применить миграции

```bash
docker-compose exec django python manage.py migrate
docker-compose exec django python manage.py createsuperuser
```

### 5. Открыть в браузере

```
http://localhost:8000
```

---

## Локальный запуск (7 терминалов)

### Требования

- Python 3.12+
- PostgreSQL 16
- Redis 7

### Создать базы данных

```sql
CREATE DATABASE tragdb;
CREATE DATABASE wrkdb;
CREATE DATABASE analyticsdb;
CREATE DATABASE notifdb;
CREATE DATABASE exportdb;
CREATE DATABASE advisordb;
CREATE DATABASE scheduledb;
```

### Запустить сервисы

```bash
# Терминал 1 — Django
cd trainguide
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver

# Терминал 2 — workout-service
cd workout-service
pip install -r requirements.txt
uvicorn main:app --port 8001 --reload

# Терминал 3 — analytics-service
cd analytics-service
uvicorn main:app --port 8002 --reload

# Терминал 4 — notification-service
cd notification-service
uvicorn main:app --port 8003 --reload

# Терминал 5 — export-service
cd export-service
uvicorn main:app --port 8004 --reload

# Терминал 6 — advisor-service
cd advisor-service
uvicorn main:app --port 8005 --reload

# Терминал 7 — schedule-service
cd schedule-service
uvicorn main:app --port 8006 --reload
```

---

## API - Postman коллекция

Коллекция из **48 запросов** для всех шести микросервисов находится в файле `TrainGuide_postman_collection.json`.

Для демонстрации асинхронного потока без Django каждый микросервис предоставляет:
- `POST /queue/push/` — ручная публикация задания в Redis
- `POST /event/` — синхронная обработка без Redis
- `GET /queue/info/` — статус Redis-очереди

---

## Структура проекта

```
trainguide-service/
├── trainguide/              — Django монолит
│   ├── account/             — аутентификация, профиль
│   ├── workout/             — тренировки, сессии, сервисы
│   ├── articles/            — статьи, поиск
│   └── main/                — главная страница
├── workout-service/         — FastAPI + Claude API
├── analytics-service/       — FastAPI + агрегация
├── notification-service/    — FastAPI + уведомления
├── export-service/          — FastAPI + ReportLab
├── advisor-service/         — FastAPI + Claude API
├── schedule-service/        — FastAPI + планировщик
├── docker-compose.yml       — 9 контейнеров
├── init.sql                 — создание 7 баз данных
└── TrainGuide_postman_collection.json
```

---

## Авторы

**Ярмошевич Леонид** - backend разработка, архитектура микросервисов, Docker, Claude API интеграция



Руководитель: **Гончаров А.С.**, к.т.н., старший преподаватель ОИТ ИШИТР, Томский политехнический университет

---

