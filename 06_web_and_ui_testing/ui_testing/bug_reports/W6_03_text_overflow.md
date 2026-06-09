**ID:** W6-03 <br>
**Summary:** Текст описания выходит за границы секции «Программа обучения» в блоке «Стажировка» <br>
**Severity:** Major <br>
**Priority:** Medium <br>
**Component:** UI / Frontend <br>
**Environment:**
- Artifact: `21school.html` из архива `materials/21school_web_site.zip`
- Build Source: [Link](../../materials/21school_web_site.zip)
- OS: Windows 10 Pro x64
- Browser: Chrome 148.0.7778 
- Server: Python 3.10 (или выше) `http.server 8000`
- Resolution: 1920x1080
- Design Spec: [Ссылка на макет](https://www.figma.com/design/eTKqLIoG72PDLMuLUM4g7n/Сбер21?node-id=0-1&p=f&t=jBiHy1bFG3sS8B3j-0) <br>

**Preconditions:**
- Запущен локальный HTTP-сервер: `python -m http.server 8000`.
- Открыт дизайн-макет в Figma для сверки

**Steps to Reproduce:**
1. Открыть http://localhost:8000/21school.html.
2. Проскроллить до секции «Программа обучения».
3. Найти блок «Стажировка» (иконка чемодана).
4. Проверить границы текстового контейнера при разрешении 1920x1080. <br>

**Expected Result:**
- Текст описания полностью помещается внутри контейнера, корректно переносится на новые строки, не пересекает границы блока. <br>

**Actual Result:**
- Текст выходит за пределы тёмного контейнера (справа/снизу). Перенос строк нарушен, контент обрезается или наезжает на смежные элементы. <br>

**Attachments:**
- AR <br>
![Actual](../../assets/bug_reports_attachments/W6_03a.png)
- ER <br>
![Expected](../../assets/bug_reports_attachments/W6_03e.png)