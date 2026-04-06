<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Что такое Botan</h1>
<p>Botan (яп. «пион») — это криптографическая библиотека с открытым исходным кодом, написанная на <strong>C++11</strong> и распространяемая под лицензией <strong>Simplified BSD</strong>. Цель проекта — стать лучшим выбором для production-криптографии в C++, предлагая инструменты для реализации широкого спектра практических систем.</p>
<hr>
<h2>История</h2>

Год | Событие
-- | --
~2001 | Проект создан под именем OpenCL
2002 | Переименован в Botan
2007 | BSI (Германия) финансировал добавление Card Verifiable Certificates для ePassports
2015–2017 | BSI финансировал улучшение документации, тестов и функциональности
2017 | Botan рекомендован BSI как библиотека для «приложений с повышенными требованиями к безопасности»
2024-07-08 | Botan 2.19.5 — последний релиз ветки 2.x
2025-01-01 | Botan 2.x достигла end of life
2026-03-31 | Botan 3.11.1 — актуальный релиз


<hr>
<h2>Ключевые возможности</h2>
<ul>
<li><strong>TLS 1.2 / 1.3</strong> с поддержкой DTLS, сессионных билетов, SNI, ALPN, OCSP stapling</li>
<li><strong>TLS 1.3</strong> с гибридным постквантовым обменом ключами (ML-KEM / FrodoKEM)</li>
<li><strong>X.509v3</strong> сертификаты, CRL, PKIX path validation, OCSP</li>
<li>Современные <strong>AEAD</strong> шифры (AES-GCM, ChaCha20Poly1305, AES-CCM, AES-EAX)</li>
<li>Поддержка <strong>PKCS#11</strong> и <strong>TPM</strong> оборудования</li>
<li><strong>Memory-hard</strong> хэширование паролей (Argon2, bcrypt, scrypt)</li>
<li><strong>Постквантовая криптография</strong> (ML-KEM/Kyber, ML-DSA/Dilithium, SLH-DSA, Classic McEliece)</li>
<li>C++, <strong>C API (FFI)</strong> и <strong>Python API</strong> из коробки</li>
<li>Развитый <strong>CLI</strong> инструмент</li>
</ul>
<hr>
<h2>Алгоритмы (обзор)</h2>
<h3>Блочные шифры</h3>
<p><code>AES</code>, <code>ARIA</code>, <code>Blowfish</code>, <code>Camellia</code>, <code>CAST-128</code>, <code>DES/3DES</code>, <code>IDEA</code>, <code>SEED</code>, <code>Serpent</code>, <code>SHACAL2</code>, <code>SM4</code>, <code>Threefish-512</code>, <code>Twofish</code></p>
<h3>Потоковые шифры</h3>
<p><code>ChaCha20</code>, <code>XChaCha20</code>, <code>Salsa20</code>, <code>XSalsa20</code>, <code>SHAKE-128</code></p>
<h3>Хэш-функции</h3>
<p><code>SHA-1</code>, <code>SHA-224/256/384/512</code>, <code>SHA-3</code>, <code>MD5</code>, <code>RIPEMD-160</code>, <code>BLAKE2b/BLAKE2s</code>, <code>Skein-512</code>, <code>SM3</code>, <code>Streebog</code>, <code>Whirlpool</code></p>
<h3>Коды аутентификации</h3>
<p><code>HMAC</code>, <code>CMAC</code>, <code>Poly1305</code>, <code>GMAC</code>, <code>KMAC</code>, <code>SipHash</code></p>
<h3>Асимметричные алгоритмы</h3>
<p><code>RSA</code>, <code>DSA</code>, <code>ECDSA</code>, <code>ECDH</code>, <code>Ed25519</code>, <code>Ed448</code>, <code>ML-KEM</code>, <code>ML-DSA</code>, <code>SLH-DSA</code>, <code>XMSS</code>, <code>Classic McEliece</code></p>
<hr>
<h2>Где используется</h2>
<ul>
<li><strong>Monotone</strong> — распределённая система контроля версий</li>
<li><strong>OpenDNSSEC</strong> — система подписи DNS зон</li>
<li><strong>ISC Kea</strong> — DHCP сервер</li>
<li>Множество коммерческих и открытых проектов по всему миру</li>
</ul>
<hr>
<h2>Ссылки</h2>
<ul>
<li><a href="https://botan.randombit.net/">Официальный сайт</a></li>
<li><a href="https://github.com/randombit/botan">GitHub репозиторий</a></li>
<li><a href="https://botan.randombit.net/handbook/botan.pdf">Справочное руководство (PDF)</a></li>
<li><a href="https://botan.randombit.net/doxygen/">Doxygen API</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html># Что такое Botan

Botan (яп. «пион») — это криптографическая библиотека с открытым исходным кодом, написанная на **C++11** и распространяемая под лицензией **Simplified BSD**. Цель проекта — стать лучшим выбором для production-криптографии в C++, предлагая инструменты для реализации широкого спектра практических систем.

---

## История

| Год | Событие |
|-----|---------|
| ~2001 | Проект создан под именем OpenCL |
| 2002 | Переименован в **Botan** |
| 2007 | BSI (Германия) финансировал добавление Card Verifiable Certificates для ePassports |
| 2015–2017 | BSI финансировал улучшение документации, тестов и функциональности |
| 2017 | Botan рекомендован BSI как библиотека для «приложений с повышенными требованиями к безопасности» |
| 2024-07-08 | Botan 2.19.5 — последний релиз ветки 2.x |
| 2025-01-01 | Botan 2.x достигла **end of life** |
| 2026-03-31 | **Botan 3.11.1** — актуальный релиз |

---

## Ключевые возможности

- **TLS 1.2 / 1.3** с поддержкой DTLS, сессионных билетов, SNI, ALPN, OCSP stapling
- **TLS 1.3** с гибридным постквантовым обменом ключами (ML-KEM / FrodoKEM)
- **X.509v3** сертификаты, CRL, PKIX path validation, OCSP
- Современные **AEAD** шифры (AES-GCM, ChaCha20Poly1305, AES-CCM, AES-EAX)
- Поддержка **PKCS#11** и **TPM** оборудования
- **Memory-hard** хэширование паролей (Argon2, bcrypt, scrypt)
- **Постквантовая криптография** (ML-KEM/Kyber, ML-DSA/Dilithium, SLH-DSA, Classic McEliece)
- C++, **C API (FFI)** и **Python API** из коробки
- Развитый **CLI** инструмент

---

## Алгоритмы (обзор)

### Блочные шифры
`AES`, `ARIA`, `Blowfish`, `Camellia`, `CAST-128`, `DES/3DES`, `IDEA`, `SEED`, `Serpent`, `SHACAL2`, `SM4`, `Threefish-512`, `Twofish`

### Потоковые шифры
`ChaCha20`, `XChaCha20`, `Salsa20`, `XSalsa20`, `SHAKE-128`

### Хэш-функции
`SHA-1`, `SHA-224/256/384/512`, `SHA-3`, `MD5`, `RIPEMD-160`, `BLAKE2b/BLAKE2s`, `Skein-512`, `SM3`, `Streebog`, `Whirlpool`

### Коды аутентификации
`HMAC`, `CMAC`, `Poly1305`, `GMAC`, `KMAC`, `SipHash`

### Асимметричные алгоритмы
`RSA`, `DSA`, `ECDSA`, `ECDH`, `Ed25519`, `Ed448`, `ML-KEM`, `ML-DSA`, `SLH-DSA`, `XMSS`, `Classic McEliece`

---

## Где используется

- **Monotone** — распределённая система контроля версий
- **OpenDNSSEC** — система подписи DNS зон
- **ISC Kea** — DHCP сервер
- Множество коммерческих и открытых проектов по всему миру

---

## Ссылки

- [[Официальный сайт](https://botan.randombit.net/)](https://botan.randombit.net/)
- [[GitHub репозиторий](https://github.com/randombit/botan)](https://github.com/randombit/botan)
- [[Справочное руководство (PDF)](https://botan.randombit.net/handbook/botan.pdf)](https://botan.randombit.net/handbook/botan.pdf)
- [[Doxygen API](https://botan.randombit.net/doxygen/)](https://botan.randombit.net/doxygen/)

