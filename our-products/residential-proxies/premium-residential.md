---
description: "Premium Residential проксі ShardX із точним геотаргетингом, ротацією IP та оплатою за використаний трафік."
icon: crown
---

# Premium Residential

<mark style="color:purple;">Premium Residential</mark> - пул із жорсткішими критеріями відбору пристроїв. Розмір пулу приблизно в 10–15 разів більший за Standard: від 3,8 до 4,6 млн IP-адрес. Пропонує розширений геотаргетинг аж до вибору оператора.

{% embed url="https://dashboard.shardx.com/en/residential-premium" %}

Покрокова інструкція з придбання та оплати: [Придбання резидентських проксі](../../site-navigation/buying-and-renewing/buying-residential-proxies.md).

## Характеристики

| Параметр                    | Значення                             |
| --------------------------- | ------------------------------------ |
| Розмір пулу                 | 3 800 000 - 4 600 000 пристроїв      |
| [Підтримка UDP](../about-udp/) | Є ([крім окремих міст і пристроїв macOS/iOS](../restrictions.md)) |
| [Фільтрація Device OS](../p0f-spoofing.md) | Є |
| Безлімітний тариф           | Немає                                 |
| Тарифікація                 | За гігабайти (Pay as you go)         |
| Таргетинг | Країна, регіон, місто, оператор і тип мережі (`ISP type`). Оператора й тип мережі можна вибрати без регіону й міста. |
| [Режими сесії](how-to-use-residential-proxies.md) | Sticky, Rotating, Static IP |
| [Відбір за швидкістю](how-to-use-residential-proxies.md) | Medium — від 10 Мбіт/с, High — від 25 Мбіт/с. За `Fallback → Best` допускається нижча швидкість. |
| Вартість                    | **$3 / ГБ**                          |

{% hint style="warning" %}
Premium Residential підтримує <mark style="color:purple;">UDP</mark> у всіх локаціях, крім окремих міст і пристроїв на базі macOS/iOS. Безлімітний тариф недоступний.
{% endhint %}

## Доступні країни

Доступно **214 країн**.

{% content-ref url="premium-available-countries.md" %}
[premium-available-countries.md](premium-available-countries.md)
{% endcontent-ref %}

## Для яких завдань підходить

- Завдання, що потребують максимального різноманіття IP
- Тонке геотаргетування: країна, регіон, місто, оператор
- Робота з жорсткими антифрод-системами, де важлива чистота пулу
- Завдання з UDP / WebRTC з урахуванням обмежень продукту

З обмеженнями продукту можна ознайомитися [тут](../restrictions.md).
