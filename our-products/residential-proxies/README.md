---
description: "Резидентські проксі ShardX: порівняння Standard, Premium та Unlimited, вибір тарифу, геолокації й режиму ротації."
icon: house-signal
---

# Резидентські проксі

<mark style="color:purple;">Резидентські проксі</mark> розміщені на реальних домашніх пристроях. Ідеально підходять для роботи з безліччю IP домашніх провайдерів, підтримують тонке націлювання аж до вибору оператора.\
З обмеженнями продуктів можна ознайомитися [тут](../restrictions.md).

{% hint style="info" %}
Невикористаний трафік не згорає наприкінці місяця: він залишається в замовленні, доки не буде використаний повністю.
{% endhint %}

{% hint style="warning" %}
Якщо пристрій від’єднається, у режимі `Sticky` IP може змінитися. У режимі `Static IP` на Premium сесія зберігає прив’язку до IP, але з’єднання може перерватися. Якщо потрібна одна адреса на весь строк оренди, розгляньте [датацентрові проксі](../datacenter-proxies.md) або [ISP-проксі](../isp-proxies.md).
{% endhint %}

{% embed url="https://dashboard.shardx.com/en/residential-main" %}

Покрокова інструкція з придбання та оплати: [Придбання резидентських проксі](../../site-navigation/buying-and-renewing/buying-residential-proxies.md).

## Тарифи

| Параметр                | [Standard](standard-residential.md) | [Unlimited](unlimited-residential-proxy.md) | [Premium](premium-residential.md) |
| ----------------------- | ------------------------------------ | ------------------------------------------- | --------------------------------- |
| Розмір пулу             | 300k - 400k                          | 300k - 400k (= Standard)                    | 3.8M - 4.6M                       |
| Макс. з'єднань          | 35 000                               | 5 000                                       | -                                 |
| Макс. швидкість         | Не обмежена                          | 75 Mbps                                     | Не обмежена                       |
| [Підтримка UDP](../about-udp/) | Так, з [обмеженням портів](../restrictions.md) | Так, з [обмеженням портів](../restrictions.md) | Так, [крім окремих міст і деяких сесій на macOS та iOS](../restrictions.md) |
| [Фільтрація Device OS](../p0f-spoofing.md) | Немає | Немає | Є |
| [Speed і Fallback](how-to-use-residential-proxies.md) | Є | Немає | Є |
| [Вибір оператора й ISP type](how-to-use-residential-proxies.md) | Немає | Немає | Є |
| [Режими сесії](how-to-use-residential-proxies.md) | Sticky, Rotating | Sticky, Rotating | Sticky, Rotating, Static IP |
| Безлімітний тариф       | Немає                                 | Є                                           | Немає                             |
| Тарифікація             | За ГБ (Pay as you go)                | День / Тиждень / Пів місяця / Місяць        | За ГБ (Pay as you go)             |
| Вартість                | **$2 / ГБ**                          | **$30** / д · **$199** / тиж. · **$399** / пів міс. · **$699** / міс. | **$3 / ГБ** |

## Доступні країни

### Standard і Unlimited Residential

Доступно **165 країн** і варіант `Random` для автоматичного вибору країни.

{% content-ref url="available-countries.md" %}
[available-countries.md](available-countries.md)
{% endcontent-ref %}

### Premium Residential

Доступно **214 країн**.

{% content-ref url="premium-available-countries.md" %}
[premium-available-countries.md](premium-available-countries.md)
{% endcontent-ref %}

## Як придбати

1. У розділі `Residential Proxy` виберіть план `Standard`, `Residential Premium` або `Unlimited`.
2. Для плану з оплатою за трафік укажіть кількість гігабайтів.
3. Якщо у вас є промокод, введіть його в `Promocode` і натисніть `Apply`.
4. Перевірте вартість і натисніть `Buy now`.

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/residential-purchase-form_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/residential-purchase-form_white.png" alt="Придбання резидентських проксі">
  </picture>
</figure>

Оплата замовлення та поповнення трафіку описані в інструкції [Придбання резидентських проксі](../../site-navigation/buying-and-renewing/buying-residential-proxies.md).

## Налаштування проксі

Для звичайного підключення виберіть `Country` й натисніть `Generate proxy`. Вибір провайдера, режими сесії, `Speed`, `Fallback` і перемикач `UDP` описано в розділі [Сесії та фільтри](how-to-use-residential-proxies.md).

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/residential-settings_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/residential-settings_white.png" alt="Налаштування резидентських проксі">
  </picture>
</figure>

1. `Country` вибирає країну.
2. `Region` вибирає регіон у межах країни.
3. `City` вибирає місто.
4. На [Premium Residential](premium-residential.md) виберіть провайдера в полі `ISP` і тип мережі в `ISP type`. Регіон і місто можна не вказувати.
5. У полі `Session` виберіть `Sticky`, щоб зберігати IP протягом сесії, або `Rotating` для зміни IP під час нових підключень. На Premium режим `Static IP` зберігає прив’язку до IP, навіть якщо пристрій від’єднається.
6. `Protocol` вибирає `HTTP` або `SOCKS5`.
7. `Relay` змінює сервер підключення. Використовуйте його лише за наявності проблем зі з'єднанням.
8. `TTL` задає тривалість сесії. У кабінеті `0` відповідає 24 годинам. Вручну можна вказати від 60 до 86 400 секунд. Для 30 хвилин введіть `1800`.
9. `Device OS` фільтрує пул [Premium Residential](premium-residential.md) за операційною системою пристрою.
10. `Amount` задає кількість рядків, які буде створено за один раз.
11. Увімкніть `UDP` для вибору лише пристроїв із підтримкою UDP у будь-якому режимі сесії. Якщо перемикач вимкнено, проксі не перевіряє підтримку UDP.
12. `Generate proxy` створює рядки підключення з вибраними параметрами.
13. `Proxy List` показує створені рядки. Через `Format` можна вибрати їхній формат, а через `Copy all` скопіювати весь список.

На тарифах Standard і Premium виберіть у полі `Speed` значення `Medium` для швидкості від 10 Мбіт/с або `High` для швидкості від 25 Мбіт/с. За замовчуванням у полі `Fallback` вибрано `Best`. Якщо жоден пристрій не досягає порога, проксі вибере пристрій зі швидкістю, найближчою до вказаної. Якщо нижча швидкість не підходить, виберіть `Fallback → Off`. Тоді з’єднання не встановиться, якщо жоден пристрій не відповідає вимогам до швидкості.

Якщо швидкість не важлива, залиште `Speed → Off`. У цьому разі `Fallback` не діє.

`Presets` зберігає набори налаштувань для повторного використання. Налаштуйте поля, натисніть `Save preset` і виберіть збережений набір під час наступної генерації.

{% hint style="warning" %}
Одночасний вибір `Device OS`, міста та провайдера значно скорочує доступний пул. У країнах Tier 2 і Tier 3 може не бути відповідних пристроїв із macOS або iOS.
{% endhint %}

{% hint style="warning" %}
Якщо в режимі `Static IP` пристрій втратить зв’язок, проксі до завершення `TTL` чекатиме, поки цей пристрій повернеться в мережу. Знову підключитися з тією самою IP-адресою можна, лише якщо пристрій повернеться вчасно. Коли сплине `TTL`, для наступного підключення проксі вибере інший пристрій.
{% endhint %}

{% hint style="danger" %}
Кнопка `Regenerate password` змінює пароль замовлення. Оновіть його в програмах. Нові з’єднання зі старим паролем не встановляться. [Саб-користувачі](users.md) зберігають власні паролі.
{% endhint %}

Після кожної генерації вміст `Proxy List` змінюється. Скопійовані раніше рядки можна використовувати, доки дані доступу чинні.

## Формат рядка підключення

На вкладці `Configuration` виберіть налаштування й натисніть `Generate proxy`. У блоці `Proxy List` виберіть `Format → ip:port:login:password` і натисніть `Copy all`. Вставте готовий рядок у [браузер або застосунок](../../setup-guides/getting-started.md).

Якщо в застосунку є окремі поля для сервера, порту, логіна й пароля, перегляньте [приклад заповнення](connection-string.md).

## Профілі й користувачі

* На вкладці [Profiles](profiles.md) можна зберегти локацію та режим сесії, дозволити доступ за IP без пароля, обмежити трафік і отримати посилання для зміни IP.
* На вкладці [Users](users.md) можна видати колезі окремий логін і пароль, встановити ліміт трафіку й перевірити витрати.

## Статистика

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/residential-statistics_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/residential-statistics_white.png" alt="Статистика резидентських проксі">
  </picture>
</figure>

1. Відкрийте вкладку `Statistics`.
2. Виберіть період для графіка `Traffic Statistics`.
3. Окремо виберіть період для таблиці `Requests Statistics`.

Дані можуть з’являтися із затримкою 10–20 хвилин і зберігаються один місяць. Через API можна перевірити [обсяг трафіку за доменами й кількість відкритих з’єднань](https://docs.shardx.com/ua/shardx-api/residential-proxies#get-user-api-proxies-analytics-kind) або отримати [статистику окремого користувача](https://docs.shardx.com/ua/shardx-api/residential-proxies#get-user-api-proxies-sub-user-user_id-analytics-kind).

## Для яких завдань підходить

Соціальні мережі та мультиакаунтинг, криптобіржі (Binance, Bybit та інші), Polymarket, web scraping, SEO моніторинг, перевірка реклами (ad verification), e-commerce аналітика, моніторинг цін, геотаргетоване тестування сайтів.

## Плюси та мінуси Резидентських проксі

#### <mark style="color:green;">Плюси:</mark>

* **Гнучка тарифікація** - Pay as you go або безлімітна підписка (Unlimited)
* **Зміна IP** - ротація адрес за вимогою або за таймером (TTL)
* **Широкий геотаргетинг** - вибір країни, регіону, міста та оператора
* **Адреси домашнього походження** - IP зареєстровані на домашніх провайдерах
* **Підтримка UDP** - доступна на Standard, Unlimited і Premium з урахуванням обмежень продукту

#### <mark style="color:red;">Мінуси:</mark>

* **Можливі просідання швидкості** - залежить від якості інтернету на кінцевому пристрої, це специфіка продукту
* **Динамічний IP** - довільна зміна адреси можлива будь-якої миті; якщо потрібен статичний IP - дивіться [ISP](../isp-proxies.md) або [Datacenter](../datacenter-proxies.md)
* **Підміна p0f недоступна** - на Premium Residential доступна лише [фільтрація пристроїв за Device OS](../p0f-spoofing.md)
* **Обмеження UDP.** На Standard та Unlimited доступні лише окремі UDP-порти. На Premium UDP може бути недоступний у деяких містах і в окремих сесіях на macOS та iOS. [Докладніше про обмеження UDP](../restrictions.md)

{% hint style="success" %}
Потрібна статична адреса з UDP? Обирайте [ISP проксі](../isp-proxies.md).
{% endhint %}

{% hint style="info" %}
Приклади налаштування проксі зібрані в розділі [Інструкція з використання](../../setup-guides/getting-started.md).
{% endhint %}
