# mehdichamani.github.io

نقطهٔ شروع دات‌فایل‌ها: یک صفحهٔ دوزبانه (تب EN / فارسی، پیش‌فرض انگلیسی) که چگونگی نصب `chezmoi`،
اعمال ریپو و ابزارهای `cm` / `sm` / `temp-win-remote` را نشان می‌دهد.

- **سایت:** https://mehdichamani.github.io/
- **راهنمای win-access:** https://mehdichamani.github.io/dotfiles/
- **مخزن دات‌فایلز:** https://github.com/mehdichamani/dotfiles

## ساختار

همه‌چیز در یک فایل است: `index.html` (CSS و JS داخل همان فایل، بدون build).

| بخش | توضیح |
|---|---|
| `.top` | نوار بالا: لوگو، تب‌های زبان، لینک گیت‌هاب — مشترک بین دو زبان |
| `div[lang="en"]` | کل محتوای انگلیسی |
| `div[lang="fa"]` | کل محتوای فارسی (`dir="rtl"`) |
| `script` | سوییچ زبان با `data-lang` روی `<html>` و ذخیره در `localStorage` |

تب‌ها فقط یک اتریبیوت عوض می‌کنند و CSS بقیهٔ کار را می‌کند:

```css
html[data-lang="en"] [lang="fa"],
html[data-lang="fa"] [lang="en"] { display: none }
```

بدون JS هم صفحه کار می‌کند و فقط نسخهٔ انگلیسی را نشان می‌دهد.

## تم

کرم/فیروزه‌ای، یک ستون (`720px`)، بدون انیمیشن. توکن‌ها بالای `<style>` هستند:
`--bg #e9e4da`، `--fg #4b4553`، `--accent #4d8f97`، `--accent-dark #2f6b73`.
راهنمای `win-access` (در ریپوی dotfiles) از همین تم و همین تب‌ها استفاده می‌کند؛ اگر تم را عوض کردی،
آن فایل را هم به‌روز کن.

## افزودن ابزار جدید

یک بلوک `<a class="tool">` در **هر دو** بلوک زبان، داخل `<div class="tools">` اضافه کن
(اول فهرست = ابزار شاخص) و بعد `git push`؛ Pages خودکار بازسازی می‌شود.

## نکته‌های RTL

- `letter-spacing` و `text-transform: uppercase` روی متن فارسی حروف را از هم جدا می‌کند؛
  برای همین در بلوک فارسی با `[dir="rtl"] ...` غیرفعال شده‌اند.
- بلوک‌های کد همیشه `direction: ltr` می‌مانند.
