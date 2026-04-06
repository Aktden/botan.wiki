# Деривация ключей (KDF / PBKDF / Password Hashing)

Функции деривации ключей преобразуют секретный материал (пароль, общий секрет) в криптографические ключи нужной длины. Botan предоставляет как классические KDF, так и современные memory-hard функции для паролей.

---

## KDF — Key Derivation Functions

### HKDF (RFC 5869) — рекомендован

<img width="579" height="348" alt="image" src="https://github.com/user-attachments/assets/b8567954-6fd1-427c-bd01-89e2e1b3f833" />

### HKDF по шагам (Expand и Extract)

```cpp
// Только Extract (PRK)
auto hkdf_extract = Botan::KDF::create_or_throw("HKDF-Extract(HMAC(SHA-256))");
const auto prk = hkdf_extract->derive_key(32, ikm, salt, {});

// Только Expand
auto hkdf_expand = Botan::KDF::create_or_throw("HKDF-Expand(HMAC(SHA-256))");
const auto okm = hkdf_expand->derive_key(42, prk, {}, info);
```

---

## PBKDF2 — для паролей (классический)

```cpp
#include <botan/pbkdf.h>
#include <botan/auto_rng.h>

Botan::AutoSeeded_RNG rng;

// Создать PBKDF2 с HMAC-SHA256
auto pbkdf = Botan::PBKDF::create_or_throw("PBKDF2(HMAC(SHA-256))");

const std::string password = "my_secret_password";
const auto salt = rng.random_vec(16);       // 128-bit salt
const size_t iterations = 600000;           // NIST рекомендует ≥ 600000 для SHA-256
const size_t key_length = 32;              // 256-bit ключ

const auto key = pbkdf->derive_key(
    key_length, password, salt.data(), salt.size(), iterations);

// Хранить: salt + iterations + key
```

---

## Argon2 — современный memory-hard KDF (рекомендован для паролей)

<img width="580" height="265" alt="image" src="https://github.com/user-attachments/assets/2fe418e8-afe0-4969-af48-18e61be55a0c" />



## bcrypt — хэширование паролей

<img width="580" height="265" alt="image" src="https://github.com/user-attachments/assets/2fe418e8-afe0-4969-af48-18e61be55a0c" />

## scrypt

<img width="584" height="302" alt="image" src="https://github.com/user-attachments/assets/a5a35b2c-70d3-4bd1-a57f-a6b1277a6584" />



## Автоматический выбор параметров

Botan может автоматически подбирать параметры, основываясь на желаемом времени выполнения:

```cpp
auto argon2 = Botan::PasswordHashFamily::create_or_throw("Argon2id");

// Подобрать параметры для выполнения ~500 мс
auto pwhash = argon2->tune(
    32,                          // размер ключа
    std::chrono::milliseconds(500));  // целевое время

// Узнать подобранные параметры
std::cout << "m=" << pwhash->memory_param()
          << " t=" << pwhash->iterations()
          << " p=" << pwhash->parallelism() << "\n";
```

---

## Доступные KDF алгоритмы

| Алгоритм | Тип | Рекомендация |
|----------|-----|-------------|
| `HKDF(HMAC(SHA-256))` | KDF |  Для ключевого материала |
| `HKDF(HMAC(SHA-512))` | KDF |  |
| `PBKDF2(HMAC(SHA-256))` | PBKDF |  Только при невозможности использовать Argon2 |
| **Argon2id** | Password hash |  Лучший выбор для паролей |
| **bcrypt** | Password hash |  Широкая поддержка |
| scrypt | Password hash |  |
| SP800-108-Counter | KDF |  NIST стандарт |
| X9.42-PRF | KDF |  Специализированный |
| TLS-12-PRF | KDF |  Только для TLS |

---

## Сравнение password hashing функций

| Критерий | Argon2id | bcrypt | scrypt | PBKDF2 |
|----------|---------|--------|--------|--------|
| Защита от GPU | ★★★★★ | ★★★ | ★★★★ | ★ |
| Защита от FPGA/ASIC | ★★★★★ | ★★★ | ★★★★ | ★ |
| Стандартизация | IETF RFC 9106 | BSD | Colin Percival | NIST SP 800-132 |
| Рекомендован |  OWASP |  |  |  Минимум |

---

## Пример: безопасное хранение пароля

<img width="679" height="739" alt="image" src="https://github.com/user-attachments/assets/32b4ce25-a15e-4b6e-8ab1-ac0072238e61" />



