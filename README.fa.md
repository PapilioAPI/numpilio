<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PapilioAPI/papilio-numeric/main/assets/banner-dark.svg">
    <img src="https://raw.githubusercontent.com/PapilioAPI/papilio-numeric/main/assets/banner-light.svg" width="540" alt="Papilio Numeric">
  </picture>
  <h1>Papilio Numeric</h1>
  <p dir="auto">آرایه‌های یک‌بعدی، بافرهای نوع‌دار و محاسبات عددی با هستهٔ C</p>
  <p>
    <a href="CHANGELOG.md"><img alt="Development version 0.1.0" src="https://img.shields.io/badge/development-0.1.0-705AC2"></a>
    <img alt="Python 3.11 through 3.14" src="https://img.shields.io/badge/python-3.11%E2%80%933.14-705AC2">
    <a href="LICENSE"><img alt="MIT + BSD" src="https://img.shields.io/badge/license-MIT%20%2B%20BSD-705AC2"></a>
    <a href="https://t.me/papilio_framework"><img alt="Papilio on Telegram" src="https://img.shields.io/badge/Telegram-Papilio-229ED9"></a>
  </p>

[English](README.md) · [راهنما](docs/README.md) · [تغییرات](CHANGELOG.md) · [مشارکت](CONTRIBUTING.md)

</div>

<div dir="rtl">

## نصب

این نسخه در حال توسعه است. برای نصب از روی کد، دستور زیر را در ریشهٔ مخزن اجرا کنید.

برای ساخت بسته به کامپایلر C11 و هدرهای توسعهٔ CPython نیاز دارید. کتابخانهٔ OpenBLAS برای محاسبهٔ ضرب داخلی در بسته قرار می‌گیرد.

```sh
python -m pip install .
```

## شروع سریع

```python
import papilio_numeric as numeric

values = numeric.array([-2.0, 3.0, 5.0], dtype=numeric.f32)
positive = numeric.gt(values, 0)
assert numeric.mean(values, where=positive) == 4.0
assert numeric.percentile(values, 75, where=positive) == 4.5
```

## راهنماها

| بخش | کاربرد |
| --- | --- |
| [Arrays](docs/numeric.md) | ساخت آرایه یا استفادهٔ مستقیم از بافر سازگار |
| [Math](docs/numeric.md) | محاسبات آرایه‌ای، اعمال مقدار ثابت و مقایسهٔ عناصر |
| [Statistics](docs/numeric.md) | محاسبهٔ آمار، چندک و جمع تجمعی روی داده‌های انتخابی |
| [Buffers](docs/README.md) | مالکیت حافظه و فضای موقت محاسبات |

## مجوز

[MIT + BSD](LICENSE)

متن مجوزهای OpenBLAS در مسیر `papilio_numeric/_internal/licenses/OpenBLAS.txt` در بسته قرار دارد.

</div>
