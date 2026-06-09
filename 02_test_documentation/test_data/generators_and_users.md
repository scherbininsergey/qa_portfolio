## 1. Ресурсы для генерации файлов различного размера

**1:** [https://www.convertiom.com/file-generator.html](https://www.convertiom.com/file-generator.html)

**2:** [https://randvar.com/generator/file](https://randvar.com/generator/file)

---

## 2. Ресурсы для генерации тестовых данных

**1:** [https://fabricate.tonic.ai/](https://fabricate.tonic.ai/)

**2:** [https://www.coderstool.com/fake-test-data](https://www.coderstool.com/fake-test-data)

Для доступа к ресурсам генерации тестовых данных пользователей необходим vpn и авторизация (1). Были использованы эти ресурсы, так как найденные доступные ресурсы выполняющие поставленную задачу (валидацию по номеру телефона и адресу) генерируют невалидные данные. (например, https://randomdatatools.ru/, https://afftrends.com/person-generator/, https://beeceptor.com/resources/test-data-generator/) Может быть критично, если система проверяет гео-привязку.

---

## 3. Создание 5 тестовых пользователей

### Сгенерированные данные

| id | full_name | phone_number | email | address |
| --- | --- | --- | --- | --- |
| 1 | Linda Payne | 0492 511 340 | linda.payne@gmail.com | 265 Stirling Street, Numulgi, NSW 2480 |
| 2 | Ryan Watson | 0400 553 352 | ryan.watson@outlook.com | 236 Chapel Road, Cairns, QLD 4872 |
| 3 | Brooke Carter | 0426 868 207 | brooke.carter@bigpond.com | 36 Phillip Street, Eglinton, WA 6034 |
| 4 | Harley Davies | 0405 490 736 | harley.davies@optusnet.com.au | 137 Hume Highway, Mount Horeb, NSW 2729 |
| 5 | Tyler Hamilton | 0419 348 602 | tyler.hamilton@iinet.net.au | 239 Auburn Road, East Murchison, WA 6640 |

---

### 4. Проверка соответствия форматов стандартам Австралии

#### Телефоны:
**Формат:** `04XX XXX XXX` (мобильные)
- Код страны: +61 (международный формат без 0 перед 4)
- Мобильные начинаются с 04

#### Адреса:
**Формат:** `Улица, Город, Штат Почтовый индекс`
- Штаты: NSW, VIC, QLD, SA, WA, TAS, ACT, NT
- Почтовые индексы: 4 цифры (2000–9999)

---

## Ссылка на скрин с файлами:

https://drive.google.com/file/d/1V677xmZfyl-46sHkawwL-OmaY1rq_PZz/view?usp=sharing


## Ссылка на скрин с тестовыми данными:

https://drive.google.com/file/d/1Q-6_5V02GEXmmIQiP0XGAqiIuwIFDFQV/view?usp=sharing

---
