<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Коды аутентификации сообщений (MAC)</h1>
<p>MAC (Message Authentication Code) — это конструкция, позволяющая проверить <strong>целостность</strong> и <strong>подлинность</strong> сообщения при наличии общего секретного ключа. Класс <code>MessageAuthenticationCode</code> объявлен в <code>botan/mac.h</code>.</p>
<hr>
<h2>Доступные алгоритмы</h2>

MAC | Описание | Рекомендация
-- | -- | --
HMAC(SHA-256) | HMAC с SHA-256 |  Рекомендован для новых систем
HMAC(SHA-384) | HMAC с SHA-384 |  Повышенная безопасность
CMAC(AES-256) | CBC-MAC вариант (OMAC), NIST одобрен | 
GMAC(AES-256) | Связан с GCM |  Требует уникальный nonce каждый раз
KMAC-128(256) | SHA-3 производная, NIST SP 800-185 |  (Botan ≥ 3.2)
Poly1305 | Очень быстрый, часть ChaCha20Poly1305 |  Ключ нельзя переиспользовать
SipHash | Для хэш-таблиц |  Не для аутентификации



## HMAC — базовый пример

<img width="760" height="457" alt="image" src="https://github.com/user-attachments/assets/5a6efd85-8547-47cb-b325-4a75b229bba3" />




## GMAC — аутентификация с nonce

<img width="706" height="455" alt="image" src="https://github.com/user-attachments/assets/d48523e4-09ad-4ab9-9582-d3ed6e787a24" />




## CMAC — проверка подлинности с провалом

<img width="707" height="452" alt="image" src="https://github.com/user-attachments/assets/b8ca6060-3dcd-40f2-a200-f3b6ff48e82f" />




## KMAC (Botan ≥ 3.2)

<img width="631" height="196" alt="image" src="https://github.com/user-attachments/assets/f1e8693a-8778-4d41-b684-c0ebbbf341ae" />




## Поточная обработка (update по частям)

<img width="605" height="161" alt="image" src="https://github.com/user-attachments/assets/f694aa51-b3ad-4be1-98f0-1e6b38217a84" />




## Верификация тега (постоянное время)

Botan использует `verify_mac()`, которая выполняет сравнение за **константное время**, что защищает от timing-атак:

<img width="595" height="114" alt="image" src="https://github.com/user-attachments/assets/1d8becc0-86b1-430d-ac9c-768374e5344c" />




## Информация о MAC объекте

<img width="573" height="96" alt="image" src="https://github.com/user-attachments/assets/61be187c-a8b8-4518-a1ec-39fc1357ab7c" />




## Советы по безопасности

| Правило | Причина |
|---------|---------|
| Используйте HMAC(SHA-256) или HMAC(SHA-384) по умолчанию | Проверенные, безопасные алгоритмы |
| Для GMAC/Poly1305 — **всегда новый nonce** | Повтор nonce полностью разрушает безопасность |
| Никогда не сравнивайте теги через `==` | Уязвимость к timing-атакам |
| Используйте `verify_mac()` | Константное время сравнения |
| Длина ключа HMAC ≥ длина хэша | Более короткий ключ уменьшает безопасность |



## Ссылки

- [[Message Authentication Codes — Botan Handbook](https://botan.randombit.net/handbook/api_ref/message_auth_codes.html)](https://botan.randombit.net/handbook/api_ref/message_auth_codes.html)