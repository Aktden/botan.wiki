<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Режимы шифрования (Cipher Modes / AEAD)</h1>
<p>Все реализации режимов шифрования наследуются от базового класса <code>Cipher_Mode</code>, объявленного в <code>botan/cipher_mode.h</code>.</p>
<blockquote>
<p> <strong>Важно:</strong> Использование неаутентифицированных режимов шифрования без MAC небезопасно. Предпочтительно всегда использовать <strong>AEAD</strong> (Authenticated Encryption with Associated Data).</p>
</blockquote>
<hr>
<h2>AEAD режимы (рекомендованные)</h2>

Режим | Описание | Базовый шифр
-- | -- | --
AES/GCM | Стандарт NIST, аппаратное ускорение | AES
ChaCha20Poly1305 | Очень быстрый на всех платформах | ChaCha20 + Poly1305
AES/EAX | Гибкий AEAD режим | AES
AES/OCB | Параллельный AEAD | AES
AES/CCM | Стандарт NIST, требует 128-бит блок | AES
AES/SIV | Детерминированный AEAD | AES



## Неаутентифицированные режимы (требуют MAC)

| Режим | Описание |
|-------|----------|
| `AES/CBC/PKCS7` | Классический режим, уязвим без MAC |
| `AES/CTR-BE` | Счётчик, параллельный |
| `AES/CFB` | Самосинхронизирующийся |
| `AES/XTS` | Для шифрования дисков |



## Базовый пример: AES-256/GCM (AEAD)

<img width="812" height="583" alt="image" src="https://github.com/user-attachments/assets/3d32d24b-f547-4c12-953c-cb54bcd110f0" />




## AES-128/CBC с PKCS#7 (без AEAD)

<img width="659" height="498" alt="image" src="https://github.com/user-attachments/assets/7938929e-312c-43a8-8433-513a605b11bd" />

>  CBC без аутентификации уязвим к атакам типа **padding oracle**. Всегда добавляйте HMAC или переходите на GCM.



## ChaCha20Poly1305

<img width="686" height="489" alt="image" src="https://github.com/user-attachments/assets/443b49d3-7954-466f-a522-208058388a6c" />




## Потоковая обработка больших данных

<img width="571" height="308" alt="image" src="https://github.com/user-attachments/assets/ea1ab2e7-458c-4916-bfa6-e6850b8b0333" />




## Информация о шифре

<img width="551" height="134" alt="image" src="https://github.com/user-attachments/assets/0a854b53-bc82-4572-8308-fb71e7e122f3" />




## Режим XTS (для дисков)

<img width="610" height="306" alt="image" src="https://github.com/user-attachments/assets/e3bb960a-4234-4e02-b9f4-0c492b7129fa" />



## Сравнение AEAD режимов

| Критерий | AES/GCM | ChaCha20Poly1305 | AES/EAX |
|----------|---------|-----------------|---------|
| Скорость (с AES-NI) | ★★★★★ | ★★★★ | ★★★ |
| Скорость (без AES-NI) | ★★ | ★★★★★ | ★★ |
| Безопасность при повторе nonce |  Катастрофа |  Катастрофа | Катастрофа  |
| Параллельность | Да| Нет | Нет |
| Совместимость | Широкая | TLS 1.3 | Ограниченная |
| Nonce length | 12 байт | 12/16 байт | Любой |



## Ссылки

- [[Cipher Modes — Botan Handbook](https://botan.randombit.net/handbook/api_ref/cipher_modes.html)](https://botan.randombit.net/handbook/api_ref/cipher_modes.html)