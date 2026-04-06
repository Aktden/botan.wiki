<html>
<body>
<!--StartFragment--><html><head></head><body><h1>ECDSA - Цифровая подпись на эллиптических кривых</h1>
<p>ECDSA (Elliptic Curve Digital Signature Algorithm) - асимметричный алгоритм цифровой подписи. При той же безопасности требует значительно меньших ключей, чем RSA. Заголовки: <code>botan/ecdsa.h</code>, <code>botan/ec_group.h</code>, <code>botan/pubkey.h</code>.</p>
<hr>
<h2>Поддерживаемые кривые</h2>

Кривая | Размер (бит) | Безопасность | Рекомендация
-- | -- | -- | --
secp256r1 (P-256) | 256 | ~128 бит |  Широко поддерживается
secp384r1 (P-384) | 384 | ~192 бит |  NIST рекомендует
secp521r1 (P-521) | 521 | ~260 бит |  Максимальная безопасность
brainpool256r1 | 256 | ~128 бит |  BSI стандарт
brainpool384r1 | 384 | ~192 бит |  BSI стандарт
brainpool512r1 | 512 | ~256 бит |  BSI стандарт
secp256k1 | 256 | ~128 бит |  Bitcoin кривая


<hr>
<h2>ECGDSA и ECKCDSA</h2>
<pre><code class="language-cpp">// ECGDSA - немецкий стандарт
#include &lt;botan/ecgdsa.h&gt;
Botan::ECGDSA_PrivateKey ecgdsa_key(rng, group);
Botan::PK_Signer ecgdsa_signer(ecgdsa_key, rng, "SHA-256");

// ECKCDSA - корейский стандарт
#include &lt;botan/eckcdsa.h&gt;
Botan::ECKCDSA_PrivateKey eckcdsa_key(rng, group);
Botan::PK_Signer eckcdsa_signer(eckcdsa_key, rng, "SHA-256");
</code></pre>
<hr>
<h2>CLI команды</h2>
<pre><code class="language-bash"># Генерация ECDSA ключа (P-256)
botan keygen --algo=ECDSA --params=secp256r1 --passphrase=pass ecdsa_key.pem

# Ed25519
botan keygen --algo=Ed25519 ed_key.pem

# Подпись
botan sign --hash=SHA-256 ecdsa_key.pem data.txt &gt; signature.bin

# Верификация
botan verify --hash=SHA-256 pub.pem data.txt signature.bin
</code></pre>
<hr>






## Генерация ключей и подпись

<img width="678" height="533" alt="image" src="https://github.com/user-attachments/assets/59e35e80-431a-4deb-b8df-f7a558498c1b" />


## Детерминированная ECDSA (RFC 6979)

Если модуль `rfc6979` скомпилирован, Botan автоматически генерирует детерминированные подписи. Это важно: недетерминированная ECDSA с плохим RNG привела к утечке ключей PS3.

```cpp
// RFC 6979 включается автоматически при наличии модуля
// Никаких изменений в API не требуется:
Botan::PK_Signer signer(key, rng, "SHA-256");
// rng используется только если RFC 6979 не включён
```



## DER-формат подписи (для TLS, Bitcoin)

```cpp
// Стандартный формат (IEEE P1363): просто два числа r и s
Botan::PK_Signer signer_std(key, rng, "SHA-256");

// DER/ASN.1 формат SEQUENCE: используется в TLS и Bitcoin
Botan::PK_Signer signer_der(key, rng, "SHA-256", Botan::Signature_Format::DerSequence);

signer_der.update(message);
auto sig_der = signer_der.signature(rng); // SEQUENCE { INTEGER r, INTEGER s }
```



## Ed25519 и Ed448 (современные альтернативы)

```cpp
#include <botan/ed25519.h>

// Ed25519 - очень быстрый, фиксированная кривая Curve25519
Botan::Ed25519_PrivateKey ed_key(rng);

Botan::PK_Signer ed_signer(ed_key, rng, "Pure");
ed_signer.update(message);
auto ed_sig = ed_signer.signature(rng); // 64 байта

Botan::PK_Verifier ed_verifier(ed_key, "Pure");
ed_verifier.update(message);
bool ed_valid = ed_verifier.check_signature(ed_sig);
```



## Экспорт/импорт ключей

<img width="457" height="271" alt="image" src="https://github.com/user-attachments/assets/0f564d9a-5fc5-4bad-9130-be986e2ece8c" />




## Сравнение алгоритмов подписи

| Алгоритм | Размер ключа | Размер подписи | Скорость | Рекомендация |
|----------|-------------|----------------|---------|-------------|
| **ECDSA P-256** | 32 байта | 64 байта | ★★★★ |  Общее использование |
| **ECDSA P-384** | 48 байт | 96 байт | ★★★ |  Высокая безопасность |
| **Ed25519** | 32 байта | 64 байта | ★★★★★ |  Максимальная скорость |
| **Ed448** | 57 байт | 114 байт | ★★★★ |  Долгосрочная безопасность |
| RSA-3072 PSS | 384 байта | 384 байта | ★★ |  Совместимость |
| **ML-DSA** (постквантовый) | ~1,3 КБ | ~2,4 КБ | ★★★ |  Квантово-стойкий |



## ECGDSA и ECKCDSA

```cpp
// ECGDSA - немецкий стандарт
#include <botan/ecgdsa.h>
Botan::ECGDSA_PrivateKey ecgdsa_key(rng, group);
Botan::PK_Signer ecgdsa_signer(ecgdsa_key, rng, "SHA-256");

// ECKCDSA - корейский стандарт
#include <botan/eckcdsa.h>
Botan::ECKCDSA_PrivateKey eckcdsa_key(rng, group);
Botan::PK_Signer eckcdsa_signer(eckcdsa_key, rng, "SHA-256");
```



## CLI команды

```bash
# Генерация ECDSA ключа (P-256)
botan keygen --algo=ECDSA --params=secp256r1 --passphrase=pass ecdsa_key.pem

# Ed25519
botan keygen --algo=Ed25519 ed_key.pem

# Подпись
botan sign --hash=SHA-256 ecdsa_key.pem data.txt > signature.bin

# Верификация
botan verify --hash=SHA-256 pub.pem data.txt signature.bin
```



