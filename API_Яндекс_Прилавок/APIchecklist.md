| Чек-лист и результаты выполнения тестов API Яндекс.Прилавок v.3.1.1. |  |  |  |  |
| --- | --- | --- | --- | --- |
| № | Описание | ОР | Статус | Ссылка на баг-репорт |
| Работа с наборами: |  |  |  |  |
|  | возможность добавлять продукты в набор — ручка POST /api/v1/kits/{id}/products. |  |  |  |
| 1 | Отправить запрос с существующими в БД продуктами в полях id (2) и quantity (1). | Код и статус ответа 200 ОК | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | Продукты добавлены в набор | PASSED |  |
| 2 | Передача валидных данных (id:1/quantity:2) в несуществующий в БД набор (/api/v1/kits/22/products). | Код и статус ответа 404 Not Found | PASSED |  |
| 3 | Добавление несуществующих в БД продуктов (id:322/quantity:1) в набор (/api/v1/kits/3/products). | Код и статус ответа 400 Bad Request | FAILED | https://tracker.yandex.ru/VERGILSIRYANDEX-59 |
| 4 | Повторное добавление id продукта из БД в набор суммирует quantity. | Код и статус ответа 200 ОК | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | Продукты добавлены в набор | PASSED |  |
|  |  | Количество продуктов обновлено | PASSED |  |
| 5 | Передача пустого массива ("productsList": []). | Код и статус ответа 400 Bad Request | FAILED | https://tracker.yandex.ru/VERGILSIRYANDEX-57 |
| 6 | Параметр отсутствует в запросе ( "": "{"id": 1, "quantity": 1}). | Код и статус ответа 400 Bad Request | FAILED | https://tracker.yandex.ru/VERGILSIRYANDEX-64 |
| 7 | Передать другой тип данных в ключе ( [productsList]: "{"id": 1, "quantity": 1}). | Код и статус ответа 400 Bad Request | PASSED |  |
| 8 | Передача пустой строки вместо массива ("productsList": ""). | Код и статус ответа 400 Bad Request | FAILED | https://tracker.yandex.ru/VERGILSIRYANDEX-58 |
|  | Валидация полей в теле запроса |  |  |  |
| 9 | Отправить запрос с валидными данными в поле id (1), поле quantity передает пустой параметр (null). | Код и статус ответа 400 Bad Request | FAILED | https://tracker.yandex.ru/VERGILSIRYANDEX-59 |
| 10 | Поле id заполнено валидными данными (1), поле quantity передает невалидный параметр (0). | Код и статус ответа 400 Bad Request | FAILED |  |
| 11 | Поле id заполнено валидными данными (1), поле quantity передает отрицательный параметр (-1). | Код и статус ответа 400 Bad Request | FAILED |  |
| 12 | Поле id (1) заполнено валидными данными, поле quantity ("2") передает неверный тип данных. | Код и статус ответа 400 Bad Request | FAILED |  |
| 13 | Поле id заполнено валидными данными (1), поле quantity передает число за пределами значения int (2147483648). | Код и статус ответа 400 Bad Request | FAILED | https://tracker.yandex.ru/VERGILSIRYANDEX-74 |
| 14 | Отправка запроса с отсутствующим параметром в поле quantity и валидным id (2). | Код и статус ответа 400 Bad Request | PASSED |  |
| 15 | Отправить запрос с валидными данными в поле quantity (1), поле id передает пустой параметр (null). | Код и статус ответа 400 Bad Request | FAILED | https://tracker.yandex.ru/VERGILSIRYANDEX-59 |
| 16 | Поле quantity заполнено валидными данными (1), поле id передает невалидный параметр (0). | Код и статус ответа 400 Bad Request | FAILED |  |
| 17 | Поле quantity заполнено валидными данными (1), поле id передает отрицательный параметр (-1). | Код и статус ответа 400 Bad Request | FAILED |  |
| 18 | Поле quantity заполнено валидными данными (1), поле id передает неверный тип данных ("1"). | Код и статус ответа 400 Bad Request | FAILED |  |
| 19 | Поле quantity заполнено валидными данными (1), поле id передает число за пределами значения int (2147483648). | Код и статус ответа 400 Bad Request | FAILED | https://tracker.yandex.ru/VERGILSIRYANDEX-74 |
| 20 | Отправка запроса с отсутствующим параметром в поле id и валидным quantity (2). | Код и статус ответа 400 Bad Request | PASSED |  |
|  | Количество продуктов в наборе |  |  |  |
| 21 | Продукты ({id:1/quantity:1},{id:2/quantity:1}) добавляются в пустой набор (/api/v1/kits/6/products). | Код и статус ответа 200 ОК | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | Продукты добавлены в набор | PASSED |  |
| 22 | Продукты ({id:1/quantity:1},{id:2/quantity:1}) добавляются в набор с 1 продуктом (/api/v1/kits/6/products). | Код и статус ответа 200 ОК | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | Продукты добавлены в набор | PASSED |  |
| 23 | Продукты ({id:1/quantity:1},{id:2/quantity:1}) добавляются в набор с 15 продуктами (/api/v1/kits/6/products). | Код и статус ответа 200 ОК | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | Продукты добавлены в набор | PASSED |  |
| 24 | Продукты ({id:2/quantity:1}) добавляются в набор с 29 продуктами (/api/v1/kits/6/products). | Код и статус ответа 200 ОК | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | Продукты добавлены в набор | PASSED |  |
| 25 | Продукты ({id:1/quantity:1},{id:2/quantity:1}) не добавляются в набор с 30 продуктами (/api/v1/kits/6/products). | Код и статус ответа 400 Bad Request | PASSED |  |
| 26 | Продукты не добавляются в набор с 31 продуктом в теле запроса. (id:1 - 31/quantity:1) | Код и статус ответа 400 Bad Request | PASSED |  |
| Работа с курьерами |  |  |  |  |
|  | возможность проверить, есть ли доставка курьерской службой «Привезём быстро» и сколько она стоит. Ручка POST /fast-delivery/v3.1.1/calculate-delivery.xml |  |  |  |
| 27 | Передача валидных данных в элементы тегов productsCount (2), productsWeight (2), deliveryTime (12). | Код и статус ответа 200 OK | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | IsItPossibleToDeliver=true | PASSED |  |
|  |  | hostDeliveryCost=23 | PASSED |  |
|  |  | clientDeliveryCost=0 | PASSED |  |
| 28 | Отправка запроса без поля productCount. | Код и статус ответа 400 Bad Request | FAILED | https://tracker.yandex.ru/VERGILSIRYANDEX-60 |
| 29 | Отправка запроса без поля productWeight. | Код и статус ответа 400 Bad Request | FAILED |  |
| 30 | Отправка запроса без поля deliveryTime. | Код и статус ответа 400 Bad Request | FAILED |  |
| 31 | Передача пустого массива.<br><InputModel></InputModel> | Код и статус ответа 400 Bad Request | FAILED | https://tracker.yandex.ru/VERGILSIRYANDEX-62 |
|  | Валидация содержимого элемента deliveryTime |  |  |  |
| 32 | Передача валидных данных в элементы тегов productsCount (2), productsWeight (2) с нечисловым параметром deliveryTime (privet). | Код и статус ответа 400 Bad Request | FAILED | https://tracker.yandex.ru/VERGILSIRYANDEX-61 |
| 33 | Передача отрицательного параметра в теле запроса (productCount: 2, deliveryTime: -1, productsWeight: 2). | Код и статус ответа 400 Bad Request | FAILED |  |
| 34 | Передача большого параметра за пределами int в теле запроса (productCount: 2, deliveryTime: 2147483648, productsWeight: 2). | Код и статус ответа 400 Bad Request | FAILED |  |
| 35 | Передача пустого значения в теле запроса (productCount: 2, deliveryTime: null, productsWeight: 2). | Код и статус ответа 400 Bad Request | FAILED |  |
|  | Валидация содержимого элемента productWeight |  |  |  |
| 36 | Передача валидных данных в элементы тегов productsCount (2), deliveryTime (12) с нечисловым параметром productsWeight (two). | Код и статус ответа 400 Bad Request | FAILED | https://tracker.yandex.ru/VERGILSIRYANDEX-61 |
| 37 | Передача отрицательного параметра в теле запроса (productCount: 2, deliveryTime: 12, productsWeight: -1). | Код и статус ответа 400 Bad Request | FAILED |  |
| 38 | Передача большого параметра за пределами int в теле запроса (productCount: 2, deliveryTime: 12, productsWeight: 2147483648). | Код и статус ответа 400 Bad Request | FAILED |  |
| 39 | Передача пустого значения в теле запроса (productCount: 2, deliveryTime: 12, productsWeight: null). | Код и статус ответа 400 Bad Request | FAILED |  |
|  | Валидация содержимого элемента productCount |  |  |  |
| 40 | Передача валидных данных в элементы тегов productsWeight (2), deliveryTime (12) с нечисловым параметром productsCount (two). | Код и статус ответа 400 Bad Request | FAILED | https://tracker.yandex.ru/VERGILSIRYANDEX-61 |
| 41 | Передача отрицательного параметра в теле запроса (productCount: -1, deliveryTime: 12, productsWeight: 2). | Код и статус ответа 400 Bad Request | FAILED |  |
| 42 | Передача большого параметра за пределами int в теле запроса (productCount: 2147483648, deliveryTime: 12, productsWeight: 2). | Код и статус ответа 400 Bad Request | FAILED |  |
| 43 | Передача пустого значения в теле запроса (productCount: null, deliveryTime: 12, productsWeight: 2). | Код и статус ответа 400 Bad Request | FAILED |  |
|  | Стоимость и доставка курьерской службой "Привезём быстро" |  |  |  |
| 44 | При значениях:<br>productCount : 0<br>productWeight : 0<br>deliveryTime : 12 | Код и статус ответа 400 Bad Request | FAILED | https://tracker.yandex.ru/VERGILSIRYANDEX-63 |
| 45 | При значениях:<br>productCount : 0<br>productWeight : 0.1<br>deliveryTime : 12 | Код и статус ответа 400 Bad Request | FAILED |  |
|  | Перебор значения productCount |  |  |  |
| 46 | При значениях:<br>productCount : 1<br>productWeight : 0.1<br>deliveryTime : 12 | Код и статус ответа 200 OK | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | IsItPossibleToDeliver=true | PASSED |  |
|  |  | hostDeliveryCost=23 | PASSED |  |
|  |  | clientDeliveryCost=0 | PASSED |  |
| 47 | При значениях:<br>productCount : 3<br>productWeight : 0.1<br>deliveryTime : 12 | Код и статус ответа 200 OK | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | IsItPossibleToDeliver=true | PASSED |  |
|  |  | hostDeliveryCost=23 | PASSED |  |
|  |  | clientDeliveryCost=0 | PASSED |  |
| 48 | При значениях: | Код и статус ответа 200 OK | PASSED |  |
|  | productCount : 6 | Ошибок в структуре ответа нет | PASSED |  |
|  | productWeight : 0.1 | IsItPossibleToDeliver=true | PASSED |  |
|  | deliveryTime : 12 | hostDeliveryCost=23 | PASSED |  |
|  |  | clientDeliveryCost=0 | PASSED |  |
| 49 | При значениях:<br>productCount : 7<br>productWeight : 0.1<br>deliveryTime : 12 | Код и статус ответа 200 OK | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | IsItPossibleToDeliver=true | PASSED |  |
|  |  | hostDeliveryCost=23 | PASSED |  |
|  |  | clientDeliveryCost=0 | PASSED |  |
| 50 | При значениях:<br>productCount : 8<br>productWeight : 0.1<br>deliveryTime : 12 | Код и статус ответа 200 OK | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | IsItPossibleToDeliver=true | PASSED |  |
|  |  | hostDeliveryCost=43 | PASSED |  |
|  |  | clientDeliveryCost=0 | PASSED |  |
| 51 | При значениях:<br>productCount : 9<br>productWeight : 0.1<br>deliveryTime : 12 | Код и статус ответа 200 OK | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | IsItPossibleToDeliver=true | PASSED |  |
|  |  | hostDeliveryCost=43 | PASSED |  |
|  |  | clientDeliveryCost=0 | PASSED |  |
| 52 | При значениях: | Код и статус ответа 200 OK | PASSED |  |
|  | productCount : 11 | Ошибок в структуре ответа нет | PASSED |  |
|  | productWeight : 0.1 | IsItPossibleToDeliver=true | PASSED |  |
|  | deliveryTime : 12 | hostDeliveryCost=43 | PASSED |  |
|  |  | clientDeliveryCost=0 | PASSED |  |
| 53 | При значениях:<br>productCount : 13<br>productWeight : 0.1<br>deliveryTime : 12 | Код и статус ответа 200 OK | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | IsItPossibleToDeliver=true | PASSED |  |
|  |  | hostDeliveryCost=43 | PASSED |  |
|  |  | clientDeliveryCost=0 | PASSED |  |
| 54 | При значениях:<br>productCount : 14<br>productWeight : 0.1<br>deliveryTime : 12 | Код и статус ответа 200 OK | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | IsItPossibleToDeliver=true | PASSED |  |
|  |  | hostDeliveryCost=43 | PASSED |  |
|  |  | clientDeliveryCost=0 | PASSED |  |
| 55 | При значениях:<br>productCount : 15<br>productWeight : 0.1<br>deliveryTime : 12 | Код и статус ответа 200 OK | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | IsItPossibleToDeliver=true | PASSED |  |
|  |  | hostDeliveryCost=43 | PASSED |  |
|  |  | clientDeliveryCost=99 | PASSED |  |
|  | Перебор значения productWeight |  |  |  |
| 56 | При значениях:<br>productCount : 1<br>productWeight : 1<br>deliveryTime : 12 | Код и статус ответа 200 OK | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | IsItPossibleToDeliver=true | PASSED |  |
|  |  | hostDeliveryCost=23 | PASSED |  |
|  |  | clientDeliveryCost=0 | PASSED |  |
| 57 | При значениях:<br>productCount : 1<br>productWeight : 2.4<br>deliveryTime : 12 | Код и статус ответа 200 OK | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | IsItPossibleToDeliver=true | PASSED |  |
|  |  | hostDeliveryCost=23 | PASSED |  |
|  |  | clientDeliveryCost=0 | PASSED |  |
| 58 | При значениях:<br>productCount : 1<br>productWeight : 2.5<br>deliveryTime : 12 | Код и статус ответа 200 OK | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | IsItPossibleToDeliver=true | PASSED |  |
|  |  | hostDeliveryCost=23 | PASSED |  |
|  |  | clientDeliveryCost=0 | PASSED |  |
| 59 | При значениях:<br>productCount : 1<br>productWeight : 2.6<br>deliveryTime : 12 | Код и статус ответа 200 OK | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | IsItPossibleToDeliver=true | PASSED |  |
|  |  | hostDeliveryCost=43 | PASSED |  |
|  |  | clientDeliveryCost=0 | PASSED |  |
| 60 | При значениях:<br>productCount : 1<br>productWeight : 2.7<br>deliveryTime : 12 | Код и статус ответа 200 OK | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | IsItPossibleToDeliver=true | PASSED |  |
|  |  | hostDeliveryCost=43 | PASSED |  |
|  |  | clientDeliveryCost=0 | PASSED |  |
| 61 | При значениях:<br>productCount : 1<br>productWeight : 4<br>deliveryTime : 12 | Код и статус ответа 200 OK | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | IsItPossibleToDeliver=true | PASSED |  |
|  |  | hostDeliveryCost=43 | PASSED |  |
|  |  | clientDeliveryCost=0 | PASSED |  |
| 62 | При значениях:<br>productCount : 1<br>productWeight : 5.9<br>deliveryTime : 12 | Код и статус ответа 200 OK | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | IsItPossibleToDeliver=true | PASSED |  |
|  |  | hostDeliveryCost=43 | PASSED |  |
|  |  | clientDeliveryCost=0 | PASSED |  |
| 63 | При значениях:<br>productCount : 1<br>productWeight : 6<br>deliveryTime : 12 | Код и статус ответа 200 OK | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | IsItPossibleToDeliver=true | PASSED |  |
|  |  | hostDeliveryCost=43 | PASSED |  |
|  |  | clientDeliveryCost=0 | PASSED |  |
| 64 | При значениях:<br>productCount : 1<br>productWeight : 6.1<br>deliveryTime : 12 | Код и статус ответа 200 OK | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | IsItPossibleToDeliver=true | PASSED |  |
|  |  | hostDeliveryCost=43 | PASSED |  |
|  |  | clientDeliveryCost=99 | PASSED |  |
| 65 | При значениях:<br>productCount : 10<br>productWeight : 4<br>deliveryTime : 04 | Код и статус ответа 200 OK | PASSED |  |
|  |  | Ошибок в структуре ответа нет | FAILED | https://tracker.yandex.ru/VERGILSIRYANDEX-65 |
|  |  | IsItPossibleToDeliver=false | FAILED |  |
| 66 | При значениях:<br>productCount : 10<br>productWeight : 4<br>deliveryTime : 22 | Код и статус ответа 200 OK | PASSED |  |
|  |  | Ошибок в структуре ответа нет | FAILED | https://tracker.yandex.ru/VERGILSIRYANDEX-65 |
|  |  | IsItPossibleToDeliver=false | FAILED |  |
| Работа с корзиной: |  |  |  |  |
|  | возможность получить список продуктов, которые добавили в корзину. Ручка GET /api/v1/orders/:id; |  |  |  |
| 67 | Запрос списка продуктов по валидному id из БД. (/api/v1/orders/2). | Код и статус ответа 200 OK | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | Получен списка продуктов выбранной корзины | PASSED |  |
| 68 | Запрос списка продуктов по несуществующему id из БД в валидном формате (/api/v1/orders/17). | Код и статус ответа 404 Not Found | PASSED |  |
|  | возможность добавлять продукты в корзину. Ручка PUT /api/v1/orders/:id; |  |  |  |
| 69 | Передача в теле запроса валидных данных из БД id (1) и quantity (1). | Код и статус ответа 200 OK | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | Продукты добавлены в корзину | PASSED |  |
| 70 | Отправление запроса в несуществующую id корзины. | Код и статус ответа 404 Not Found | PASSED |  |
| 71 | Передача в теле запроса пустого массива. | Код и статус ответа 400 Bad Request | FAILED | https://tracker.yandex.ru/VERGILSIRYANDEX-67 |
| 72 | Параметр отсутствует в запросе ( "": "{"id": 1, "quantity": 1}). | Код и статус ответа 400 Bad Request | FAILED | https://tracker.yandex.ru/VERGILSIRYANDEX-66 |
| 73 | Передать другой тип данных в ключе ( [productsList]: "{"id": 1, "quantity": 1}). | Код и статус ответа 400 Bad Request | PASSED |  |
| 74 | Передача пустой строки вместо массива в теле запроса. | Код и статус ответа 400 Bad Request | FAILED | https://tracker.yandex.ru/VERGILSIRYANDEX-68 |
| 75 | Отправить запрос с quantity превышающий значения из БД ({id: 1, quantity: 133}). | Код и статус ответа 409 Conflict | PASSED |  |
| 76 | Повторное добавление в корзину уже добавленного id суммирует quantity. | Код и статус ответа 200 OK | PASSED |  |
| 77 |  | Ошибок в структуре ответа нет | PASSED |  |
| 78 |  | Добавленные продукты суммируются | PASSED |  |
|  | Валидация поля quantity |  |  |  |
| 79 | Передача в теле запроса валидного id (1) из БД и невалидного quantity (0). | Код и статус ответа 400 Bad Request | FAILED | https://tracker.yandex.ru/VERGILSIRYANDEX-70 |
| 80 | Передача в теле запроса валидного id (1) из БД и пустого значения quantity (null). | Код и статус ответа 400 Bad Request | FAILED |  |
| 81 | Передача в теле запроса валидного id (1) из БД и quantity с отсутствующим значением. | Код и статус ответа 400 Bad Request | FAILED |  |
| 82 | Передача в теле запроса валидного id (1) из БД и отрицательного значения quantity (-1). | Код и статус ответа 400 Bad Request | FAILED |  |
| 83 | Поле id заполнено валидными данными (1), поле quantity передает число за пределами значения int (2147483648). | Код и статус ответа 400 Bad Request | FAILED |  |
| 84 | Передача в теле запроса валидного id (1) из БД и невалидного типа данных в quantity ("2") | Код и статус ответа 400 Bad Request | FAILED |  |
|  | Валидация поля id |  |  |  |
| 85 | Передача в теле запроса валидного quantity (1) и невалидного id (0). | Код и статус ответа 400 Bad Request | FAILED | https://tracker.yandex.ru/VERGILSIRYANDEX-69 |
| 86 | Передача в теле запроса валидного quantity (1) и пустого значения id (null). | Код и статус ответа 400 Bad Request | FAILED |  |
| 87 | Передача в теле запроса валидного quantity (1) из БД и id с отсутствующим значением. | Код и статус ответа 400 Bad Request | FAILED |  |
| 88 | Передача в теле запроса валидного quantity (1) и отрицательного значения id (-1). | Код и статус ответа 400 Bad Request | FAILED |  |
| 89 | Поле quantity заполнено валидными данными (1), поле id передает число за пределами значения int (2147483648). | Код и статус ответа 400 Bad Request | FAILED |  |
| 90 | Передача в теле запроса валидного quantity (1) из БД и невалидного типа данных в id ("2") | Код и статус ответа 400 Bad Request | FAILED |  |
|  | Добавление продуктов в корзину |  |  |  |
| 91 | Добавление в корзину валидного id (1) продукта из БД. | Код и статус ответа 200 OK | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | Продукты добавлены в корзину | PASSED |  |
| 92 | Добавление в корзину валидного id (2) продукта из БД. | Код и статус ответа 200 OK | FAILED | https://tracker.yandex.ru/VERGILSIRYANDEX-71 |
|  |  | Ошибок в структуре ответа нет | SKIPPED |  |
|  |  | Продукты добавлены в корзину | BLOCKED |  |
| 93 | Добавление в корзину валидного id (57) продукта из БД. | Код и статус ответа 200 OK | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | Продукты добавлены в корзину | PASSED |  |
| 94 | Добавление в корзину валидного id (112) продукта из БД. | Код и статус ответа 200 OK | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | Продукты добавлены в корзину | PASSED |  |
| 95 | Добавление в корзину валидного id (113) продукта из БД. | Код и статус ответа 200 OK | FAILED | https://tracker.yandex.ru/VERGILSIRYANDEX-71 |
|  |  | Ошибок в структуре ответа нет | SKIPPED |  |
|  |  | Продукты добавлены в корзину | BLOCKED |  |
| 96 | Добавление в корзину невалидного id (114) продукта из БД. | Код и статус ответа 400 Bad Request | FAILED | https://tracker.yandex.ru/VERGILSIRYANDEX-72 |
|  | возможность удалять корзину. Ручка DELETE/api/v1/orders/:id. |  |  |  |
| 97 | Отправить запрос на удаление существующей корзины из БД. | Код и статус ответа 200 OK | PASSED |  |
|  |  | Ошибок в структуре ответа нет | PASSED |  |
|  |  | Корзина удалена | FAILED | https://tracker.yandex.ru/VERGILSIRYANDEX-73 |
| 98 | Отправление запроса на удаление только что удаленной из БД корзины. | Код и статус ответа 404 Not Found | BLOCKED |  |
| 99 | Отправление запроса на удаление несуществующей из БД корзины. | Код и статус ответа 404 Not Found | BLOCKED |  |