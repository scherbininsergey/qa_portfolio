**ID:** W6-01 <br>
**Summary:** 404 Not Found при загрузке статических ресурсов в 21school.html <br>
**Severity:** Major <br>
**Priority:** High <br>
**Component:** Test Artifacts / Local Environment <br>
**Environment:**
- Artifact: `21school.html` из архива `materials/21school_web_site.zip`
- Build Source: [Link](../../materials/21school_web_site.zip)
- OS: Windows 10 Pro x64
- Browser: Chrome 148.0.7778
- Server: Python 3.10 (или выше) `http.server 8000`
- Resolution: 1920x1080 <br>

**Preconditions:**

- Архив `21school_web_site.zip` распакован в локальную папку.
- Установлен Python (3.10 или выше), доступен в PATH <br>

**Steps to Reproduce:**
1. В терминале перейти в корневую папку распакованного архива.
2. Запустить локальный HTTP-сервер: `python -m http.server 8000`.
3. В браузере открыть URL: `http://localhost:8000/21school.html`.
4. Открыть DevTools (F12) -> вкладка **Network**.
5. Обновить страницу (F5).
6. Проанализировать статус-коды загружаемых ресурсов. <br>

**Expected Result:**
- Все статические ресурсы (CSS, JS, изображения), указанные в коде 21school.html, загружаются со статусом 200.
- Во вкладке Network отсутствуют запросы со статусом 4xx/5xx. <br>

**Actual Result:**
- В структуре тестового артефакта отсутствуют папки `/images/` и `/_next/static/media/`.
- 40+ запросов к ресурсам завершаются со статусом 404 Not Found (примеры путей: `/images/logo.png`, `/_next/static/media/banner.abc123.jpg`).
- Страница рендерится без изображений, части стилей и шрифтов; вёрстка частично нарушена. <br>

**Attachments:**
- ![CLI](../../assets/bug_reports_attachments/W6_01cli.png)
- ![DevTools Network Tab](../../assets/bug_reports_attachments/W6_01net.png)