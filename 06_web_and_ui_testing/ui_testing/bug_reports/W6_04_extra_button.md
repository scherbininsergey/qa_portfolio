**ID:** W6-04 <br>
**Summary:** Кнопка «Подробнее о методике», не предусмотренная макетом, присутствует в секции «Методология» <br>
**Severity:** Minor <br>
**Priority:** Low <br>
**Component:** UI / Frontend <br>
**Environment:**
- Artifact: `21school.html` из архива `materials/21school_web_site.zip`
- BBuild Source: [Link](../../materials/21school_web_site.zip)
- OS: Windows 10 Pro x64
- Browser: Chrome 148.0.7778 
- Server: Python 3.10 (или выше) `http.server 8000`
- Resolution: 1920x1080
- Design Spec: [Ссылка на макет](https://www.figma.com/design/eTKqLIoG72PDLMuLUM4g7n/Сбер21?node-id=0-1&p=f&t=jBiHy1bFG3sS8B3j-0) <br>

**Preconditions:**
- Запущен локальный HTTP-сервер: `python -m http.server 8000`.
- Открыт дизайн-макет в Figma для сверки <br>

**Steps to Reproduce:**
1. Открыть http://localhost:8000/21school.html
2. Проскроллить до секции «Методология»
3. Проверить наличие элементов под списком навыков (после пункта «Управление ресурсами») <br>

**Expected Result:**
- Секция заканчивается списком из 6 пунктов
- Кнопки и дополнительные элементы управления отсутствуют (согласно макету) <br>

**Actual Result:**
- Под списком навыков отображается зеленая кнопка «Подробнее о методике» в форме прямоугольника со скругленными углами.
- Элемент не предусмотрен дизайн-макетом <br>

**Attachments:**
- AR <br>
![Actual](../../assets/bug_reports_attachments/W6_04a.png)
- ER <br>
![Expected](../../assets/bug_reports_attachments/W6_04e.png)
