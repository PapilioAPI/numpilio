<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="1120" alt="Numpilio">
  </picture>
  <h1>Numpilio</h1>
</div>

[English](README.md) · [راهنما](docs/README.md) · [معماری](ARCHITECTURE.md) · [مشارکت](CONTRIBUTING.md) · [امنیت](SECURITY.md) · [MIT](LICENSE)

عملیات روی آرایه‌های عددی نوع‌دار، تجمیع، پیمایش تجمعی، چندک و BLAS.

نوع عدد را هنگام ساخت آرایه تعیین کنید. ساخت افزونه از سورس به کامپایلر C نیاز دارد.

## نصب از کد محلی

پایتون >=3.11 · دستور را از ریشهٔ مخزن در یک محیط مجازی اجرا کنید.

```sh
python -m pip install .
```

## نمونه

```python
import numpilio as numeric

values = numeric.array([2, 4, 6], dtype=numeric.i32)
assert numeric.sum(values) == 12
```

[راهنمای استفاده و تنظیمات](docs/README.md) · [GitHub Issues](https://github.com/PapilioAPI/numpilio/issues)

## مجوز

## بسته‌های مرتبط

[`wings`](https://github.com/PapilioAPI/wingpilio) · [همهٔ بسته‌های Papilio](https://github.com/PapilioAPI/papilio/blob/main/README.fa.md#ابزارهای-اکوسیستم)

کد NumPilio با [مجوز MIT](LICENSE) ارائه می‌شود. بستهٔ ساخته‌شده شامل OpenBLAS است. مجوزهای BSD آن در `numpilio/_internal/licenses/OpenBLAS.txt` و فرادادهٔ بسته ثبت شده‌اند.
