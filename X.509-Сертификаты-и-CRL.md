
# X.509 Сертификаты и CRL

Botan поддерживает полную PKI-инфраструктуру на основе X.509v3: создание, подписание, верификацию сертификатов, работу с CRL и OCSP. Заголовки: `botan/x509cert.h`, `botan/x509ca.h`, `botan/x509self.h`.



## Структура X.509 в Botan

```
X509_Certificate          — сертификат
X509_CA                   — удостоверяющий центр (CA)
PKCS10_Request            — запрос на подписание (CSR)
X509_CRL                  — список отозванных сертификатов
Certificate_Store         — хранилище сертификатов
Path_Validation_Result    — результат верификации цепочки
```



## Самоподписанный сертификат

<img width="547" height="397" alt="image" src="https://github.com/user-attachments/assets/8e6d5d32-46a7-428d-bce0-24a8e1b1c39e" />



## Создание CSR (Certificate Signing Request)

```cpp
#include <botan/pkcs10.h>
#include <botan/rsa.h>

Botan::AutoSeeded_RNG rng;
Botan::RSA_PrivateKey key(rng, 3072);

Botan::X509_Cert_Options opts;
opts.common_name  = "www.example.com";
opts.country      = "RU";
opts.organization = "My Company";
opts.dns          = "www.example.com";

// Создать CSR (PKCS #10)
Botan::PKCS10_Request csr =
    Botan::X509::create_cert_req(opts, key, "SHA-256", rng);

std::cout << csr.PEM_encode() << "\n";
```



## Подписание CSR удостоверяющим центром

<img width="547" height="397" alt="image" src="https://github.com/user-attachments/assets/8e6d5d32-46a7-428d-bce0-24a8e1b1c39e" />



## Загрузка и чтение сертификата

<img width="716" height="391" alt="image" src="https://github.com/user-attachments/assets/c9d78c1d-4ebb-479a-b0ac-efac973c65f5" />



## Верификация цепочки сертификатов

<img width="773" height="483" alt="image" src="https://github.com/user-attachments/assets/a149c88e-8775-44ad-9782-6a682a992508" />



## Certificate Store

<img width="630" height="193" alt="image" src="https://github.com/user-attachments/assets/ec872756-7adf-478d-a05c-6666bd258f68" />



## X.509v3 расширения

Botan поддерживает следующие расширения:

| Расширение | Статус |
|-----------|--------|
| Key Usage | Да |
| Extended Key Usage | Да |
| Basic Constraints | Да |
| Subject Alternative Names (SAN) |  DNS, email, URI, IPv4 |
| Issuer Alternative Names | Да |
| Authority Key Identifier | Да |
| Subject Key Identifier | Да |
| CRL Distribution Points | Да |
| Authority Information Access | Да |
| Certificate Policies | Да |
| Name Constraints | Да |



## CRL (Certificate Revocation List)

<img width="474" height="174" alt="image" src="https://github.com/user-attachments/assets/a80f169f-deb3-4de2-a7b1-cd77d2d8cb13" />




## CLI команды

```bash
# Просмотр сертификата
botan cert_info cert.pem

# Верификация цепочки
botan verify_cert --trusted-certs=ca-bundle.crt --hostname=example.com cert.pem

# Создание самоподписанного сертификата RSA
botan gen_self_signed rsa_key.pem "example.com" \
    --country=RU --dns=example.com \
    --days=365 --ca --hash=SHA-256 > ca_cert.pem

# Подписание CSR
botan sign_cert ca_cert.pem ca_key.pem request.pem \
    --duration=365 --hash=SHA-256 > signed_cert.pem
```


