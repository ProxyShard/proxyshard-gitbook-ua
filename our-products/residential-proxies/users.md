---
description: "Як надати окремий доступ до проксі, налаштувати підключення користувача, перевірити витрати й змінити ліміт трафіку."
icon: users
---

# Користувачі (Users)

Якщо замовленням користуються кілька людей, на вкладці `Users` можна надати кожному окремий логін і пароль для проксі, встановити ліміт трафіку й стежити за витратами.

Щоб підключатися без пароля з певного IP або змінювати IP за посиланням, створіть [профіль](profiles.md).

## Як додати користувача

У замовленні Premium відкрийте вкладку [Users](https://dashboard.shardx.com/en/residential-premium?tab=users) і натисніть `Add user` у правому верхньому куті.

<figure><img src="../../.gitbook/assets/residential-users-list.png" alt="Вкладка Users із кнопкою Add user, паролем проксі, витратами й лімітом користувача"></figure>

У вікні `Create user` заповніть два поля.

| Поле | Що вказати |
| --- | --- |
| `Name (required)` | Введіть ім’я, за яким ви знайдете користувача в списку. Поле обов’язкове. |
| `Traffic limit (GB)` | Скільки гігабайтів дозволено використати. Пересуньте повзунок або введіть число в полі праворуч. |

<figure><img src="../../.gitbook/assets/residential-users-create.png" alt="Вікно Create user з полем імені, повзунком і полем для ліміту в гігабайтах"></figure>

На знімку ліміт поки що дорівнює `0`. Введіть потрібний обсяг, наприклад `2` для 2 ГБ, і натисніть `Create user`. Користувач з’явиться в списку.

## Як надати користувачеві проксі

Натисніть `Open` праворуч від імені користувача. Перевірте ім’я вгорі сторінки поруч із `sub-user`. У полі `Traffic remaining` на цій сторінці показано залишок трафіку користувача.

<figure><img src="../../.gitbook/assets/residential-users-proxy-settings.png" alt="Сторінка користувача із залишком трафіку, кнопкою User Settings і параметрами генерації проксі"></figure>

1. У блоці `Location` виберіть країну, регіон і місто. Якщо локація не важлива, залиште `Random`. На Premium також можна вибрати провайдера й тип мережі.
2. У блоці `Session & filters` виберіть режим сесії. У режимі `Sticky` тривалість сесії задає поле `TTL`. У режимі `Rotating` IP може змінюватися з кожним новим підключенням. На Premium доступний і `Static IP`. Про режими й параметри `Speed`, `Fallback` та `Device OS` читайте в розділі [Сесії та фільтри](how-to-use-residential-proxies.md).
3. У блоці `Connection` виберіть протокол (`Protocol`), сервер (`Relay`) і порт (`Port`). У полі `Host` з’явиться адреса сервера. У `Amount` вкажіть кількість рядків підключення. Якщо потрібні пристрої з підтримкою UDP, увімкніть `UDP`.
4. Натисніть `Generate proxy` і передайте користувачеві готовий [рядок підключення](connection-string.md) з `Proxy List`. У ньому вже є логін і пароль користувача.

Пароль користувача можна скопіювати окремо зі стовпця `Proxy password` на вкладці `Users`. Якщо змінити пароль замовлення, пароль користувача залишиться чинним.

## Як перевірити витрати й залишок

Натисніть `Back to users`, щоб повернутися до списку. У стовпці `Used(GB)` вказано, скільки трафіку використав користувач. У стовпці `Allocated` ви побачите його ліміт.

Встановлення ліміту не резервує трафік. На першому знімку ліміт користувача становить 23 ГБ, а в замовленні залишилося 5 ГБ. До поповнення замовлення користувач зможе використати щонайбільше 5 ГБ, навіть якщо на його сторінці вказано `23.00 of 23.00 GB`.

Припустімо, що трафік використовує лише цей користувач. Після першого гігабайта за його лімітом залишиться 22 ГБ, а в замовленні буде доступно лише 4 ГБ.

## Як змінити ім’я або ліміт

У списку `Users` відкрийте меню `⋮` поруч із кнопкою `Open`. Якщо ви вже на сторінці користувача, натисніть `User Settings`. Змініть `Name` або `Traffic limit (GB)` і збережіть зміни.

Якщо в замовленні закінчився трафік, збільшення ліміту користувача не допоможе. Натисніть `Add Traffic` угорі вкладки `Users` й [поповніть замовлення](../../site-navigation/buying-and-renewing/buying-residential-proxies.md).

Через API можна [створити користувача](https://docs.shardx.com/ua/shardx-api/residential-proxies#post-user-api-proxies-sub-user), [отримати список користувачів](https://docs.shardx.com/ua/shardx-api/residential-proxies#get-user-api-proxies-sub-users), [збільшити](https://docs.shardx.com/ua/shardx-api/residential-proxies#post-user-api-proxies-sub-user-user_id-data-add) або [зменшити](https://docs.shardx.com/ua/shardx-api/residential-proxies#post-user-api-proxies-sub-user-user_id-data-subtract) ліміт трафіку й [перевірити обсяг трафіку за днями та доменами](https://docs.shardx.com/ua/shardx-api/residential-proxies#get-user-api-proxies-sub-user-user_id-analytics-kind).

## Профілі користувачів для реселерів

Якщо у вас обліковий запис реселера, через API можна створювати профілі для своїх користувачів. Кожен профіль зберігає локацію й режим сесії та підключається за власним логіном і паролем або з дозволеної IP-адреси. Без статусу реселера API поверне `403` із кодом `reseller_only`.

1. Візьміть `user_id` зі [списку користувачів](https://docs.shardx.com/ua/shardx-api/residential-proxies#get-user-api-proxies-sub-users).
2. Згенеруйте UUID для профілю й надішліть [запит PUT](https://docs.shardx.com/ua/shardx-api/residential-proxies#put-user-api-proxies-sub-user-user_id-profiles-profile_id). Поля ті самі, що й у [звичайного профілю](profiles.md). У прикладі профіль може використати 1 ГБ.

```http
PUT /user/api/proxies/sub-user/{user_id}/profiles/{profile_id}?proxy_type=premium
Authorization: Bearer <API_KEY>
Content-Type: application/json

{
  "name": "Dallas",
  "country": "us",
  "sticky": true,
  "ttl_secs": 1800,
  "cap_bytes": "1073741824"
}
```

3. Візьміть із відповіді `proxy_username` і `proxy_password` профілю. Вони є й у списку профілів. Пароль можна окремо [отримати](https://docs.shardx.com/ua/shardx-api/residential-proxies#get-user-api-proxies-sub-user-user_id-profiles-profile_id-password) або [змінити](https://docs.shardx.com/ua/shardx-api/residential-proxies#post-user-api-proxies-sub-user-user_id-profiles-profile_id-password).
4. Передайте їх користувачеві разом із хостом і портом із `connection`. Якщо ви вказали `allowed_ips`, для підключення достатньо `host` і `port`.

Ліміт профілю діє в межах ліміту користувача. Трафік профілю списується з профілю, з користувача та з вашого замовлення. Якщо в користувача закінчився трафік, його профілі теж перестануть працювати, навіть якщо їхній власний ліміт не вичерпано.

З’єднання та швидкість у користувача і його профілів спільні. Обмеження користувача діють на них усіх разом.

Одним запитом можна [створити або видалити до 100 профілів](https://docs.shardx.com/ua/shardx-api/residential-proxies#post-user-api-proxies-sub-user-user_id-profiles-bulk). Ліміт профілю [змінюється окремим запитом](https://docs.shardx.com/ua/shardx-api/residential-proxies#post-user-api-proxies-sub-user-user_id-profiles-profile_id-data-op). Щоб побачити витрату користувача разом із профілями, додайте `include_profiles=true` до [запиту статистики](https://docs.shardx.com/ua/shardx-api/residential-proxies#get-user-api-proxies-sub-user-user_id-analytics-kind).
