<html>
<body>
<!--StartFragment--><html><head></head><body><h1>RSA - шифрование и цифровая подпись</h1>
<p>RSA - это асимметричный алгоритм, поддерживающий как <strong>шифрование</strong> (через OAEP), так и <strong>цифровую подпись</strong> (через PSS или PKCS1v15). Заголовки: <code>botan/rsa.h</code>, <code>botan/pubkey.h</code>.</p>
<hr>
<h2>Генерация ключей</h2>
<img width="598" height="461" alt="image" src="https://github.com/user-attachments/assets/c2ad9716-d1b1-409a-a7f2-8229e902d130" />

</code></pre>
<hr>
<h2>Загрузка ключей</h2>
<img width="506" height="196" alt="image" src="https://github.com/user-attachments/assets/788e407b-f9d0-4115-98dd-b85913082829" />

<hr>
<h2>Шифрование (RSA-OAEP)</h2>

<img width="751" height="516" alt="image" src="https://github.com/user-attachments/assets/2da97659-b7d8-4564-a5f3-0abc976e5b0f" />

</code></pre>
<hr>
<h2>Цифровая подпись RSA-PSS</h2>
<img width="789" height="457" alt="image" src="https://github.com/user-attachments/assets/3d4742ba-3460-4e54-803d-7c1d742e541f" />

</code></pre>
<hr>
<h2>RSA PKCS1v15 (совместимость)</h2>
<img width="500" height="118" alt="image" src="https://github.com/user-attachments/assets/9d8bf1f8-3b1a-426f-90f7-b8a4c52c02d3" />

<hr>
<h2>Схемы padding для RSA</h2>

Схема | Назначение | Рекомендация
-- | -- | --
OAEP(SHA-256) | Шифрование |  Рекомендован
OAEP(SHA-512) | Шифрование | 
PSS(SHA-256) | Подпись |  Рекомендован
PSS(SHA-384) | Подпись | 
PKCS1v15(SHA-256) | Подпись |  Только для совместимости
PKCS1v15(SHA-1) | Подпись |  Небезопасен
Raw | Подпись |  Опасно


<hr>
<h2>Скорость операций</h2>
<pre><code class="language-bash"># Тестирование производительности RSA
botan speed RSA-2048
botan speed RSA-3072
botan speed RSA-4096
</code></pre>
<hr>
<h2>CLI команды</h2>
<pre><code class="language-bash"># Генерация RSA-3072 ключа с паролём
botan keygen --algo=RSA --params=3072 --passphrase=mypass rsa_key.pem

# Создание X.509 CSR
botan gen_pkcs10 rsa_key.pem "My Company" \
    --country=RU --organization="Acme Corp" \
    --hash=SHA-256 --padding=PSS &gt; request.pem

# Самоподписанный сертификат
botan gen_self_signed rsa_key.pem "example.com" \
    --days=365 --hash=SHA-256 &gt; cert.pem

# Подписать данные
echo "data" | botan sign --hash=SHA-256 rsa_key.pem -

# Верифицировать подпись
botan verify --hash=SHA-256 pub_key.pem data.txt signature.bin
</code></pre>
<hr>
<h2>Ссылки</h2>
<ul>
<li><a href="https://botan.randombit.net/handbook/api_ref/pubkey.html">Public Key Cryptography - Botan Handbook</a></li>
<li><a href="https://botan.randombit.net/handbook/side_channels.html">OAEP timing attacks</a></li>
</ul></body></html><!--EndFragment-->
</body>


