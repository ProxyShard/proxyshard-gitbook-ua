---
description: "Як придбати або продовжити датацентрові проксі ShardX: вибір локації, періоду, кількості IP та додаткових опцій."
icon: server
---

# Придбання датацентрових проксі

## Купівля проксі

Щоб придбати [датацентрові проксі](https://dashboard.shardx.com/datacenter-proxy):

1. Відкрийте розділ `Datacenter Proxy`.
2. У полі `Proxy region` виберіть країну проксі.
3. У полі `Billing cycle` виберіть період оплати.
4. У полі `Number of proxies` укажіть кількість проксі.
5. Увімкніть `Auto renew`, якщо хочете автоматично продовжувати замовлення.
6. За потреби ввімкніть `Enable p0f settings` і вкажіть кількість слотів для p0f у полі `Total slots`.
7. У блоці `Optional add-ons` перевірте перемикач `Enable latency masking`. За замовчуванням [маскування затримки](../../our-products/latency-masking.md) увімкнено для всіх IP-адрес. Один слот коштує $0.15 на місяць. Функція доступна за будь-якого строку оренди.
8. Щоб змінити кількість слотів, натисніть значок олівця біля `Total slots` під перемикачем `Enable latency masking` і введіть потрібне число. Якщо маскування не потрібне, вимкніть його.
9. Якщо у вас є промокод, введіть його в поле `Promocode` і натисніть `Apply`.
10. У блоці `Checkout` перевірте загальну суму в полі `Total`. Якщо ви вибрали маскування, у рядку `Latency masking` вказано його вартість за весь строк оренди. Натисніть `Buy now`.

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/datacenter-purchase-form_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/datacenter-purchase-form_white.png" alt="Форма купівлі проксі">
  </picture>
</figure>

## Оплата замовлення

Після натискання `Buy now` відкриється рахунок зі статусом `Unpaid`. Перевірте суму в рядку `Total amount`, а потім натисніть `Pay with Wallet`.

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/datacenter-invoice-payment_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/datacenter-invoice-payment_white.png" alt="Оплата рахунку з балансу ShardX">
  </picture>
</figure>

Після оплати замовлення з'явиться в блоці `Active products` і в розділі [`My orders`](https://dashboard.shardx.com/products). Для оплаченого замовлення відображається статус `Active`.

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/datacenter-active-products_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/datacenter-active-products_white.png" alt="Список активних замовлень">
  </picture>
</figure>

{% hint style="warning" %}
Проксі почнуть працювати протягом 1-2 хвилин. Цей час потрібен для синхронізації замовлення.
{% endhint %}

## Продовження замовлення

Замовлення можна продовжувати автоматично або вручну.

У вікні «p0f і маскування» можна докупити слоти або перенести слот на іншу IP-адресу в межах замовлення. Коли ви вимикаєте маскування, слот звільняється. Вартість продовження замовлення при цьому не змінюється.

Якщо ввімкнено `Auto renew`, система спробує продовжити замовлення за 1-2 години до завершення оплаченого періоду. Якщо коштів на балансі достатньо, оплата спишеться автоматично, а проксі продовжать працювати.

Якщо автоматичне продовження вимкнено або на балансі недостатньо коштів, замовлення отримає статус `On-hold`. Для ручного продовження відкрийте замовлення, натисніть ![](<../../.gitbook/assets/datacenter-renew-button.png>) та оплатіть новий рахунок.

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/datacenter-order-details_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/datacenter-order-details_white.png" alt="Ручне продовження замовлення">
  </picture>
</figure>

{% hint style="danger" %}
Замовлення зі статусом `Canceled` продовжити неможливо. Після завершення оплаченого періоду місячне замовлення можна продовжити протягом трьох днів. Замовлення з коротшим періодом оренди можна продовжити протягом трьох годин. Після цього замовлення видаляється, і відновити його або ту саму IP-адресу вже неможливо.
{% endhint %}
