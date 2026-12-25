---
description: "Застосунки для роботи з WebRTC через SOCKS5-проксі з підтримкою UDP, зокрема Vision, Octo Browser і ShardBrowser."
icon: git-alt
---

# Програмні рішення для ввімкнення WebRTC

#### Для повноцінної роботи WebRTC потрібне програмне забезпечення з підтримкою UDP ASSOCIATE.

Приклади підтримуваних програм для різних операційних систем:

<mark style="color:purple;">**Антидетект-браузери:**</mark>

* [<mark style="color:$success;">Vision</mark>](../../setup-guides/antidetect-browsers/vision-browser.md): доступне та надійне рішення серед платних браузерів із підтримкою UDP, QUIC, Smart Fingerprint та інших корисних функцій. Понад 60% команд на нашому сайті обирають саме його.
* [Octo Browser](https://blog.octobrowser.net/udp-proxy-support-in-octo-browser): підтримує UDP через SOCKS5 з версії 3.0.6. Якщо проксі підтримує UDP, після перевірки поруч з IP-адресою з’явиться значок `UDP`.
* [<mark style="color:$tint;">ShardBrowser</mark>](../shardx-launcher.md): наш безкоштовний браузер із відкритим кодом, широким вибором профілів і підтримкою UDP та QUIC.

{% hint style="success" %}
Для роботи з UDP у [Vision](../../setup-guides/antidetect-browsers/vision-browser.md), [Octo Browser](https://blog.octobrowser.net/udp-proxy-support-in-octo-browser) або безкоштовному [ShardBrowser](../shardx-launcher.md) радимо підключити [ISP Proxy](https://dashboard.shardx.com/en/isp-proxy) через SOCKS5. На ISP-проксі також можна змінювати мережевий відбиток [p0f](../p0f-spoofing.md).
{% endhint %}

<mark style="color:purple;">**Windows:**</mark>

* ProxiFyre + Windows Packet Filter
* Win2Socks
* Netch
* [ClashX](../../setup-guides/windows/clashx.md)
* [V2rayN](../../setup-guides/windows/v2rayn.md)

<mark style="color:purple;">**macOS:**</mark>

* [V2Box](../../setup-guides/ios-android/v2box.md)

<mark style="color:purple;">**iOS:**</mark>

* [V2Box](../../setup-guides/ios-android/v2box.md)
* [Potatso](../../setup-guides/ios-android/potatso.md)

<mark style="color:purple;">**Linux:**</mark>

* proxychains-NG + go-tun2socks
* redsocks-ng

<mark style="color:purple;">**Android:**</mark>

* Clash for Android
* SocksDroid
* [Super Proxy](../../setup-guides/ios-android/super-proxy.md)
* [V2Box](../../setup-guides/ios-android/v2box.md)

{% hint style="info" %}
Актуальний список програм доступний в [Інструкції з використання](../../setup-guides/getting-started.md).
{% endhint %}
