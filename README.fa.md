<div align="center" dir="rtl">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="540" alt="Numpilio">
  </picture>
  <h1>Numpilio</h1>
  <p dir="ltr">
    <a href="https://github.com/PapilioAPI/numpilio/blob/main/CHANGELOG.md"><img alt="Repository version 0.1.0" src="https://img.shields.io/badge/version-0.1.0-2458B8"></a>
    <a href="https://pypi.org/project/numpilio/"><img alt="PyPI" src="https://img.shields.io/pypi/v/numpilio?color=2458B8"></a>
    <a href="https://t.me/papilio_framework"><img alt="Papilio Telegram channel" src="https://img.shields.io/badge/Telegram-Papilio-26A5E4?logo=telegram&amp;logoColor=white"></a>
    <a href="https://pypi.org/project/numpilio/"><img alt="Python 3.11+" src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&amp;logoColor=white"></a>
    <a href="https://github.com/PapilioAPI/numpilio/blob/main/LICENSE"><img alt="MIT and BSD licenses" src="https://img.shields.io/badge/license-MIT%20%2B%20BSD-7C3AED"></a>
  </p>
  <p>
    <a href="https://github.com/PapilioAPI/numpilio/tree/main/docs">مستندات</a> ·
    <a href="https://github.com/PapilioAPI/numpilio/releases">انتشارها</a> ·
    <a href="https://github.com/PapilioAPI/numpilio/blob/main/CHANGELOG.md">تغییرات</a> ·
    <a href="https://github.com/PapilioAPI/numpilio/blob/main/CONTRIBUTING.md">مشارکت</a> ·
    <a href="https://github.com/PapilioAPI/numpilio/issues">گزارش مشکل</a> ·
    <a href="https://github.com/PapilioAPI/numpilio/blob/main/README.md">English</a>
  </p>
</div>

<div dir="rtl">

عملیات روی آرایه‌های عددی نوع‌دار، تجمیع، پیمایش تجمعی، چندک و BLAS.

نوع عدد را هنگام ساخت آرایه تعیین کنید. ساخت افزونه از سورس به کامپایلر C نیاز دارد.

## نصب

<div dir="ltr">

```sh
python -m pip install numpilio
```

</div>

## نمونهٔ استفاده

قیمت‌ها را در تعداد ضرب کنید، جمع سطرهای بالای ۲۵۰ را بگیرید و ضرب داخلی دو بردار را حساب کنید. خروجی ۸۰۰ و ۳۲٫۰ است.

<div dir="ltr">

```python
import numpilio as numeric

prices = numeric.array([150, 200, 125], dtype=numeric.i32)
quantities = numeric.array([2, 1, 4], dtype=numeric.i32)
totals = numeric.mul(prices, quantities)
selected = numeric.gt(totals, 250)
print(numeric.sum(totals, where=selected))

x = numeric.array([1.0, 2.0, 3.0], dtype=numeric.f64)
y = numeric.array([4.0, 5.0, 6.0], dtype=numeric.f64)
print(numeric.dot(x, y))
```

</div>

## بسته‌های مرتبط

[`wingpilio`](https://github.com/PapilioAPI/wingpilio) · [همهٔ بسته‌های Papilio](https://github.com/PapilioAPI/papilio/blob/main/README.fa.md#ابزارهای-اکوسیستم)

## مجوز

کد NumPilio با [مجوز MIT](https://github.com/PapilioAPI/numpilio/blob/main/LICENSE) ارائه می‌شود. بستهٔ ساخته‌شده شامل OpenBLAS است. مجوزهای BSD آن در `numpilio/_internal/licenses/OpenBLAS.txt` و فرادادهٔ بسته ثبت شده‌اند.

---

[معماری](https://github.com/PapilioAPI/numpilio/blob/main/ARCHITECTURE.md) · [مشارکت](https://github.com/PapilioAPI/numpilio/blob/main/CONTRIBUTING.md) · [امنیت](https://github.com/PapilioAPI/numpilio/blob/main/SECURITY.md)

</div>
