---
description: "Для чого потрібен UDP, як налаштувати підключення через SOCKS5 і перевірити, яку IP-адресу використовує WebRTC."
icon: shield-exclamation
---

# Про протокол UDP

### **Зміст**

* [Як виникає витік IP через WebRTC](how-webrtc-leak-works.md)
* [Як перевірити витік або працездатність WebRTC](webrtc-leak-check-tools.md)
* [Що змінюється, якщо заблокувати WebRTC](why-blocking-webrtc-doesnt-help.md)
* [Як встановити Tampermonkey і скрипт для налагодження WebRTC](tampermonkey-webrtc-debug.md)
* [Результати наших польових тестів](field-test-results.md)
* [Програмні рішення для ввімкнення WebRTC](webrtc-software-solutions.md)
* [Доступність UDP за продуктами](#dostupnist-udp-za-produktami)
* [FAQ (Часті запитання)](../../faq-and-support/faq/)

## Навіщо проксі потрібен UDP

Багато онлайн-ігор передають дані через UDP. Цей протокол також використовує QUIC, на якому працює HTTP/3. Браузер також може передавати через UDP трафік WebRTC. Якщо застосунок надсилає ці пакети напряму, сервіс може побачити зовнішню IP-адресу вашої мережі, навіть коли сайт відкривається через проксі.

Перевірте, чи підтримує гра або застосунок передавання UDP через SOCKS5 і [чи доступний потрібний порт на вашому тарифі](../restrictions.md).

## Доступність UDP за продуктами

| Продукт | Підтримка UDP |
| --- | --- |
| [Datacenter](../datacenter-proxies.md) | Є в усіх локаціях |
| [ISP](../isp-proxies.md) | Є в усіх локаціях |
| [Mobile](../mobile-proxies.md) | Є |
| [Standard Residential](../residential-proxies/standard-residential.md) | Так, з [обмеженням портів](../restrictions.md) |
| [Unlimited Residential](../residential-proxies/unlimited-residential-proxy.md) | Так, з [обмеженням портів](../restrictions.md) |
| [Premium Residential](../residential-proxies/premium-residential.md) | Так, [крім окремих міст і деяких сесій на macOS та iOS](../restrictions.md) |

Для передавання UDP використовуйте SOCKS5 і програму з підтримкою `UDP ASSOCIATE`. Сумісні варіанти перелічені в розділі [Програмні рішення для ввімкнення WebRTC](webrtc-software-solutions.md).

Повний список винятків і закритих портів наведений на сторінці [Обмеження](../restrictions.md).
