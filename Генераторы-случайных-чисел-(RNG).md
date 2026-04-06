<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Генераторы случайных чисел (RNG)</h1>
<p>Генератор случайных чисел - фундаментальный компонент любой криптографической системы. Botan предоставляет несколько реализаций <code>RandomNumberGenerator</code>, объявленного в <code>botan/rng.h</code>.</p>
<hr>
<h2>AutoSeeded_RNG - рекомендованный выбор</h2>
<p><code>AutoSeeded_RNG</code> - основной RNG для большинства приложений. Автоматически получает начальное заполнение (seed) из операционной системы и периодически перезаполняется.</p>
<img width="704" height="410" alt="image" src="https://github.com/user-attachments/assets/e3de768c-b6c6-4bd0-a0d5-0584c44f8241" />
<hr>
<h2>System_RNG - прямой доступ к ОС</h2>
<p>Использует системный CSPRNG напрямую (<code>/dev/urandom</code> на Linux, <code>CryptGenRandom</code> на Windows):</p>
<pre><code class="language-cpp">#include &lt;botan/system_rng.h&gt;

Botan::System_RNG system_rng;
auto bytes = system_rng.random_vec(32);
</code></pre>
<hr>
<h2>ChaCha_RNG - быстрый программный RNG</h2>
<p>Быстрый программный CSPRNG на основе ChaCha20. Требует начального заполнения:</p>
<pre><code class="language-cpp">#include &lt;botan/chacha_rng.h&gt;

// Заполнить из системного RNG
Botan::System_RNG system_rng;
Botan::ChaCha_RNG fast_rng(system_rng);

auto bytes = fast_rng.random_vec(64);
</code></pre>
<hr>
<h2>HMAC_DRBG - детерминированный RNG (NIST SP 800-90A)</h2>
<pre><code class="language-cpp">#include &lt;botan/hmac_drbg.h&gt;
#include &lt;botan/system_rng.h&gt;

// Создать HMAC_DRBG с SHA-256
auto drbg = std::make_unique&lt;Botan::HMAC_DRBG&gt;(
    Botan::MessageAuthenticationCode::create_or_throw("HMAC(SHA-256)"));

// Заполнить начальными данными
Botan::System_RNG sys;
drbg-&gt;initialize_with(sys, 32);

auto bytes = drbg-&gt;random_vec(32);
</code></pre>
<hr>
<h2>Null_RNG - для тестирования</h2>
<pre><code class="language-cpp">#include &lt;botan/null_rng.h&gt;

// Всегда бросает исключение при попытке генерации
// Используется для проверки, что код не использует RNG неожиданно
Botan::Null_RNG null_rng;
</code></pre>
<hr>
<h2>Типы RNG в Botan</h2>

Класс | Описание | Рекомендация
-- | -- | --
AutoSeeded_RNG | Автозаполнение из ОС |  Использовать в приложениях
System_RNG | Прямой доступ к ОС |  Когда нужен минимальный overhead
ChaCha_RNG | Быстрый программный |  Нужен внешний seed
HMAC_DRBG | NIST стандарт |  Для соответствия стандартам
Processor_RNG | RDRAND/RDSEED |  Только как дополнение
Null_RNG | Заглушка |  Только для тестов


<hr>
<h2>Многопоточность</h2>
<p><code>AutoSeeded_RNG</code> <strong>не является</strong> потокобезопасным. Каждый поток должен иметь свой экземпляр:</p>
<img width="495" height="245" alt="image" src="https://github.com/user-attachments/assets/996309b9-6a25-4ea2-b6e9-53920b7d6b7c" />
<hr>
<h2>Генерация ключей разных типов</h2>
<pre><code class="language-cpp">Botan::AutoSeeded_RNG rng;

// Случайный ключ AES-256 (32 байта)
auto aes_key = rng.random_vec(32);

// Случайный nonce для GCM (12 байт)
auto gcm_nonce = rng.random_vec(12);

// Случайный 256-bit ключ HMAC
auto hmac_key = rng.random_vec(32);

// Случайное число от 0 до N-1
// (Используйте BigInt для больших чисел)
</code></pre>
<hr>
<h2>Проверка доступности аппаратного RNG</h2>
<pre><code class="language-cpp">// Процессорный RNG (RDRAND на x86)
if (Botan::Processor_RNG::available()) {
    Botan::Processor_RNG hw_rng;
    auto hw_bytes = hw_rng.random_vec(32);
    std::cout &lt;&lt; "Hardware RNG available\n";
}
</code></pre>
<hr>
