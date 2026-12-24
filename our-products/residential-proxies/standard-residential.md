---
description: "Standard Residential проксі ShardX із великим пулом IP, вибором країни та оплатою за використаний трафік."
icon: house-signal
---

# Standard Residential

<mark style="color:purple;">Standard Residential</mark> - базовий пул резидентських проксі ShardX. Проксі розміщені на реальних домашніх пристроях, що пройшли стандартні фільтри відбору. Підтримують <mark style="color:purple;">UDP</mark>, що робить їх оптимальним вибором для завдань з <mark style="color:purple;">WebRTC</mark>.

{% embed url="https://dashboard.shardx.com/en/residential-main" %}

Покрокова інструкція з придбання та оплати: [Придбання резидентських проксі](../../site-navigation/buying-and-renewing/buying-residential-proxies.md).

## Характеристики

| Параметр                    | Значення                       |
| --------------------------- | ------------------------------ |
| Розмір пулу                 | 300 000 - 400 000 пристроїв    |
| Макс. кількість з'єднань    | 35 000                         |
| Макс. швидкість на замовлення | Не обмежена                  |
| [Підтримка UDP](../about-udp/) | Є (крім США; діють [обмеження портів](../restrictions.md)) |
| [Відбір за швидкістю](how-to-use-residential-proxies.md) | Medium — від 10 Мбіт/с, High — від 25 Мбіт/с. За `Fallback → Best` допускається нижча швидкість. |
| [Фільтрація Device OS](../p0f-spoofing.md) | Немає |
| Тарифікація                 | За гігабайти (Pay as you go)   |
| Вартість                    | **$2 / ГБ**                    |

## Для яких завдань підходить

- Автоматизація, парсинг, боти
- Мультиакаунтинг з антидетект-браузерами
- Завдання, що потребують підтримки <mark style="color:purple;">UDP / WebRTC</mark>
- Робота з платформами, що блокують датацентрові IP

{% hint style="info" %}
Потрібно прибрати обмеження за трафіком? Дивіться [Unlimited Residential](unlimited-residential-proxy.md) - той самий пул, але без підрахунку гігабайтів.\
Потрібен максимально великий і чистий пул? Дивіться [Premium Residential](premium-residential.md).
{% endhint %}

З обмеженнями продукту можна ознайомитися [тут](../restrictions.md).
