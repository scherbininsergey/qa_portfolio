# Sergey Scherbinin
# QA Engineer Portfolio

Привет! Я — QA-инженер с фокусом на **ручное тестирование** и вектором развития в **автоматизацию (AQA)**.

Это портфолио — не сборник учебных заданий, а **систематизированная коллекция рабочих артефактов**, которые я создавал на реальных проектах. Каждый раздел закрывает конкретную компетенцию и показывает, как я решаю задачи обеспечения качества.

---

## Для кого это портфолио

| Роль | Что смотреть |
|------|--------------|
| **HR / Рекрутер** | Разделы [02](02_test_documentation/), [05](05_defect_management/), [06](06_web_and_ui_testing/) — здесь видны реальные артефакты, баг-репорты и цифры |
| **QA Lead / Hiring Manager** | Разделы [03](03_test_design_techniques/), [04](04_testing_approaches/), [05](05_defect_management/) — техники проектирования, методологии и коммуникация |
| **AQA Lead / Automation Team** | Разделы [04](04_testing_approaches/), [06](06_web_and_ui_testing/), [07](07_api_and_database_testing/) — Grey-box, API, Postman-коллекции, БД |
| **Tech Lead / Backend** | Разделы [06](06_web_and_ui_testing/), [07](07_api_and_database_testing/) — архитектура, HTTP/HTTPS, REST API, БД |

---

## Структура портфолио

### [01_theory_and_processes](01_theory_and_processes/)
**Фундамент.** Стандарты ISTQB, методологии SDLC, принципы тестирования и их адаптация к AI/DevOps.
> *Зачем тестировать и как выстраивать процессы.*

### [02_test_documentation](02_test_documentation/)
**Артефакты.** Тест-планы, тест-кейсы, чек-листы, E2E-сценарии, тестовые данные.
> *Как документировать тестирование и готовить материал для релиза.*

### [03_test_design_techniques](03_test_design_techniques/)
**Эффективность.** Классы эквивалентности, граничные значения, попарное тестирование, диаграммы состояний, тестовые туры.
> *Как покрывать максимум при минимуме тестов.*

### [04_testing_approaches](04_testing_approaches/)
**Методологии.** Black-box, Grey-box, тестирование документации, AI-assisted анализ.
> *Как выбирать подход под контекст задачи.*

### [05_defect_management](05_defect_management/)
**Управление дефектами.** Исторические баги IT, анти-шаблоны тестирования, баг-репорты, жизненный цикл, **AI roleplay с разработчиком**.
> *Как доводить баги до фикса и общаться с командой.*

### [06_web_and_ui_testing](06_web_and_ui_testing/)
**Веб-тестирование.** Chrome DevTools, кросс-браузерность (Gecko vs Blink), HTTP/HTTPS, cookies, UI по Figma, валидация HTML.
> *Как тестировать веб изнутри — от сети до пикселей.*

### [07_api_and_database_testing](07_api_and_database_testing/)
**Backend.** REST API, Postman-коллекции с автотестами, анализ БД (реляционные vs нереляционные, гибридные архитектуры).
> *Мост в автоматизацию: от ручных API-запросов к CI/CD.*

---

## Ключевые навыки

**Тестовая документация**
- Test Plan (15 пунктов с рисками и метриками)
- Test Cases, Checklists, E2E Scenarios
- Bug Reports (с локализацией и обоснованием)
- Traceability Matrix (матрица покрытия)

**Техники тест-дизайна**
- Equivalence Partitioning, Boundary Value Analysis
- Pairwise Testing (оптимизация комбинаторики)
- State Transition Diagrams (Mermaid)
- Exploratory Testing (тестовые туры)

**Инструменты**
- **API:** Postman (коллекции, переменные, сниппеты), Swagger, REST
- **Web:** Chrome DevTools, W3C Validator, Figma
- **БД:** SQL, понимание реляционных и нереляционных БД
- **Протоколы:** HTTP/HTTPS, TLS Handshake, Cookies (Secure/HttpOnly/SameSite)
- **Диаграммы:** Mermaid, PlantUML

**Методологии**
- Agile, Scrum, Kanban, Waterfall, V-Model
- Black-box, Grey-box, White-box (понимание)
- Shift-Left Testing, Risk-Based Testing
- AI-assisted QA (генерация тестов, анализ документации, roleplay)

---

## Цифры и факты

| Метрика | Значение |
|---------|----------|
| Тест-кейсов в матрице покрытия | **21** (с классификацией по критичности) |
| Реальных баг-репортов по Figma-макету | **4** (Severity: Major/Minor) |
| Исторических багов IT с анализом root cause | **7** (Amazon, Ariane 5, Heartbleed, GitLab и др.) |
| Анти-шаблонов тестирования | **7** (с практическими рекомендациями) |
| API-сценариев с разными HTTP-кодами | **6** (201, 200, 401, 400) |
| Postman-коллекция | **5 запросов** (полный CRUD-цикл + автотесты) |
| Тестовых туров | **5** (3 своих + 2 от AI) |
| Ошибок HTML-валидации с приоритизацией | **17** (High/Medium/Low) |
| Кросс-браузерных отличий с техническими причинами | **5** (Firefox vs Chrome/Blink) |
| Скриншотов AI roleplay (симуляция диалога с разработчиком) | **8** |

---

## Ключевые артефакты, на которые стоит обратить внимание

1. **[AI Roleplay с разработчиком](05_defect_management/lifecycle/ai_roleplay/)** — симуляция реального конфликта по багу BR-01. 8 скриншотов диалога, где я аргументировал позицию через факты, а AI играл роль скептика. Итог: договорились разделить тикеты и вынести вопрос на дейли.

2. **[Postman-коллекция с автотестами](07_api_and_database_testing/postman_collection/collection.json)** — готовый CRUD-цикл для restful-booker API с JavaScript-сниппетами (`pm.test`, `pm.expect`). Может быть интегрирована в CI/CD через Newman.

3. **[Матрица тестового покрытия](03_test_design_techniques/coverage_matrix.md)** — 21 тест-кейс с классификацией по критичности (Critical/Important/Auxiliary) и обоснованием приоритетов.

4. **[Grey-box чек-лист](04_testing_approaches/grey_box_checklist.md)** — проверки API/DB, кэша, логов, идемпотентности. Готовые сценарии для API-автотестов.

5. **[Кросс-браузерное тестирование](06_web_and_ui_testing/cross_browser/differences.md)** — 5 конкретных отличий Firefox vs Chrome с техническими причинами на уровне движков (Gecko vs Blink).

---

## Обучение

**Школа 21 от Сбера** — курс QA-инженера
- Интенсивное peer-to-peer обучение
- Практические проекты на реальных веб-приложениях
- Фокус на системном подходе и инженерном мышлении

---

## Контакты

- **LinkedIn:** [[MyProfile](https://www.linkedin.com/in/%D1%81%D0%B5%D1%80%D0%B3%D0%B5%D0%B9-%D1%89%D0%B5%D1%80%D0%B1%D0%B8%D0%BD%D0%B8%D0%BD-81a031375/)]
- **Telegram:** [@Vergilsir]
- **Email:** [vergilsir@yandex.ru]

---

<details>
<summary><b> Как использовать это портфолио</b></summary>

### Если вы HR / Рекрутер
Начните с раздела **Цифры и факты** — здесь виден объём работы. Затем загляните в [05_defect_management](05_defect_management/) — AI roleplay покажет, что кандидат умеет общаться с командой.

### Если вы QA Lead
Смотрите [03_test_design_techniques](03_test_design_techniques/) и [04_testing_approaches](04_testing_approaches/) — здесь виден уровень владения техниками и методологиями. Обратите внимание на Grey-box чек-лист — это маркер перехода в автоматизацию.

### Если вы AQA Lead
Начните с [07_api_and_database_testing](07_api_and_database_testing/) — Postman-коллекция с автотестами и понимание БД. Затем [04_testing_approaches](04_testing_approaches/) — Grey-box проверки, готовые для автоматизации.

### Если вы Tech Lead / Backend
Смотрите [06_web_and_ui_testing](06_web_and_ui_testing/) (архитектура, HTTP/HTTPS) и [07_api_and_database_testing](07_api_and_database_testing/) (REST API, БД). Кандидат понимает, как работает система изнутри.

</details>

---

*Портфолио создано в рамках обучения в Школе 21 от Сбера. Все проекты выполнены на реальных веб-приложениях и публичных API.*