# 🚗 راهنمای فارسی تبدیل و نصب پژو ۴۰۵ (GTA V) در پورت PC بازی GTA VI

> **⚠️ مستندسازی غیررسمی جامعه کاربران:** این مخزن هیچ وابستگی به Rockstar Games ندارد. تمام مسیرهای شخصی در اسکرین‌شات‌ها پاک‌سازی شده‌اند.

مستندسازی کامل به زبان **فارسی** (به‌همراه خلاصه انگلیسی در انتها) برای تبدیل و نصب مود **پژو ۴۰۵** با ابزار **`Czft v1.7.0`**، **`s21carloader`**، **`carloader.dll`** و **`Kerosene` / `ALI TRAINER`** روی لانچرهای **`VODKA`** و **`LarpMoreBetter`**. [نشانی سایت راهنما (پس از فعال‌سازی Pages)](https://okgoodnes.github.io/peugeot-405-gtavi/).

---

## ⬇️ دانلود فایل‌ها (مود پژو ۴۰۵ + ابزار V2VI CarPorter)

| فایل | حجم دقیق | هش **`SHA-256`** | آپلود در GitHub |
| --- | --- | --- | --- |
| [**دانلود V2VI_CarPorter.exe**](https://github.com/okgoodnes/peugeot-405-gtavi/releases/latest/download/V2VI_CarPorter.exe) *(v2.2)* | **`6.10 MiB`** (`6.40 MB` / `6,398,464 bytes`) | `8f666c63310425a1e194dc487055871e4931261006389dce3b659d0e961d0b90` | GitHub Releases |
| [**دانلود dlc.rpf**](https://github.com/okgoodnes/peugeot-405-gtavi/releases/latest/download/dlc.rpf) *(پژو ۴۰۵)* | **`32.80 MiB`** (`34.39 MB` / `34,390,528 bytes`) | `f1bfa7e039f7044c2fe21ca79f2f1bb36f61ef2adc41b5da5cc8ad784926da20` | GitHub Releases |

[مشاهده همه نسخه‌ها در GitHub Releases](https://github.com/okgoodnes/peugeot-405-gtavi/releases).

> **`V2VI_CarPorter.exe` (نسخه v2.2)** به‌صورت خودکار پیش‌نیازهای **`s21carloader`**، **`Czft`** و **`Kerosene`** را آماده می‌کند و راهنمای **عربی ← فارسی Czft** را داخل خودش دارد.

---

## 🎯 اطلاعات سریع اسپاون (Spawn Quick Reference)

| مشخصه | مقدار |
| --- | --- |
| نام اسپاون (`Spawn Name`) | `pegout` |
| هش مدل (`Model Hash`) | `0x6933BDCEB0D48ED1` |
| خودروی پایه پیشنهادی (پاک و بدون بیرون‌زدگی) | `greta` |
| خودروی پایه متعادل (دو دیفرانسیل AWD) | `sultan` |
| جایگزین پرسرعت | `schafter3` / `vstr` |

خط آماده برای اضافه کردن به فایل `vehicles.txt`:

```text
Coupes & Sedans|pegout|0x6933BDCEB0D48ED1|name=Peugeot 405
```

### مسیر دقیق فایل `vehicles.txt`

- **LarpMoreBetter:** `<پوشه LarpMoreBetter>\bin\mods\ALI TRAINER\vehicles.txt` یا `<پوشه LarpMoreBetter>\mods\ALI TRAINER\vehicles.txt` (اگر پوشه `mods` در ریشه لانچر باشد).
- **Kerosene اصلی:** در مسیرهای بالا نام پوشه `ALI TRAINER` را با `Kerosene` جایگزین کنید.
- **VODKA:** `%LOCALAPPDATA%\VODKA\mods\ALI TRAINER\vehicles.txt` یا `%LOCALAPPDATA%\VODKA\mods\Kerosene\vehicles.txt`.

برنامه `V2VI_CarPorter.exe` خودش این مسیرها را هم جست‌وجو می‌کند؛ می‌توانید از دکمه‌های بکاپ و افزودن آن استفاده کنید.

---

## 🔗 لینک‌های رسمی و تأییدشده ابزارها

- **Kerosene Trainer:** https://github.com/ACDevkit/Kerosene
- **s21carloader Releases:** https://github.com/Parricidium/s21carloader/releases
- **Czft Releases:** https://github.com/Lqpv/Czft/releases

---

## 🧭 راهنمای فارسی کار با محیط عربی `Czft` (چه دکمه‌ای را بزنید؟)

چون رابط کاربری برنامه `Czft` عربی است، این جدول دقیقاً به شما می‌گوید هر گزینه چه معنایی دارد و **به فارسی چیکار باید بکنید**:

| بخش در برنامه | نوشته عربی در Czft | معنی و اقدام دقیق شما (فارسی) |
| --- | --- | --- |
| وضعیت بالا سمت چپ | **`ناقص إعداد`** (قرمز) | تنظیم ناقص است؛ هنوز پوشه اصلی بازی (حاوی `levels.rpf`) را انتخاب نکرده‌اید. |
| وضعیت بالا سمت چپ | **`جاهز`** (سبز) | همه‌چیز آماده تبدیل است! |
| تنظیمات بالا سمت چپ | **`⚙`** (چرخ‌دنده) | روی آن کلیک کنید و مسیر **پوشه اصلی بازی حاوی `levels.rpf`** را بدهید (نه پوشه لانچر!). |
| تب‌های بالا | **`المحرر`** | صفحه اصلی مبدل خودرو. |
| تب‌های بالا | **`سياراتي المركّبة`** | لیست ماشین‌های نصب‌شده و محل حذف امن مود. |
| تب‌های بالا | **`مود مانويل`** | حالت دستی. |
| تب‌های بالا | **`الجديد والشرح`** | توضیحات و تغییرات نسخه. |
| گام ۱ (سمت راست) | **`1. الموتر`** | فایل `dlc.rpf` مود پژو ۴۰۵ را بکشید و اینجا رها کنید. |
| گام ۲ (سمت راست) | **`2. سيارة اللعبة`** | ماشین پایه با نقطه سبز (مثل `greta`، `sultan` یا `schafter3`) انتخاب کنید. |
| گام ۳ (سمت راست) | **`3. المقاس والاتجاه`** | اندازه و جهت مدل (معمولاً روی `100%` بماند). |
| گام ۴ (سمت راست) | **`4. لوحة الأرقام`** | موقعیت پلاک خودرو. |
| گام ۵ (سمت راست) | **`5. التصادم`** | مدل برخورد (Collision). |
| گام ۶ (سمت راست) | **`6. قطع سيارة اللعبة`** | **مهم‌ترین مرحله:** قطعات اضافه ماشین پایه را مخفی کنید تا داشبورد و شاسی بیرون نزند! |
| گام ۷ (سمت راست) | **`7. الفحص`** → **`تمام`** | بررسی نهایی؛ وقتی سبز (`تمام`) است یعنی سالم و آماده است. |
| دکمه گام ۶ | **`الشاصي`** | شاسی — **حذف/خاموش کنید** تا زیر بدنه بیرون نزند. |
| دکمه گام ۶ | **`الداخلية`** | داشبورد/کابین داخلی — **حذف/خاموش کنید** تا داخل پژو ۴۰۵ تداخل نداشته باشد. |
| دکمه گام ۶ | **`الشكمان`** | اگزوز — **حذف/خاموش کنید**. |
| دکمه گام ۶ | **`المكينة`** | موتور. |
| دکمه گام ۶ | **`المساعدات`** | کمک‌فنرها. |
| دکمه گام ۶ | **`المحاور`** | محورها. |
| دکمه گام ۶ | **`الخزان`** | باک بنزین. |
| دکمه گام ۶ | **`رجّع كل القطع`** | برگرداندن همه قطعات حذف‌شده به حالت اولیه. |
| پایین وسط | **`الموتر على السيارة`** | نمایش هر دو مدل روی هم برای چک کردن بیرون‌زدگی داشبورد/شاسی. |
| پایین وسط | **`التصادم: مخفي`** | نمایش یا مخفی کردن مدل برخورد (کالیژن). |
| پایین وسط | **`ألوان`** | تغییر رنگ پیش‌نمایش خودرو. |
| پایین وسط | **`زاوية / جنب / قدام / ورا / فوق / وسط`** | تغییر زاویه دوربین (سه‌رخ / کنار / جلو / عقب / بالا / وسط). |
| کلید نهایی (پایین راست) | **`ركّبها في اللعبة`** | نصب مستقیم داخل بازی — **حتماً روشن کنید**. |
| کلید نهایی (پایین راست) | **`سيارة جديدة`** | افزودن به‌عنوان ماشین جدید (Add-on) بدون جایگزینی — **حتماً روشن کنید**. |
| دکمه بزرگ پایین راست | **`حوّل وركّب`** | شروع تبدیل و نصب نهایی! |

---

## 🖼️ گالری تصویری مراحل (مسیرهای شخصی پاک‌سازی شده‌اند)

### ۱. بررسی پیش‌نیازها در V2VI CarPorter (`s21carloader.dll` / `carloader.dll`)
![بررسی پیش‌نیازها در CarPorter](assets/carporter_prereqs.webp)

### ۲. گام ۶ (`قطع سيارة اللعبة`) — حذف `الشاصي` و `الشكمان` (`محذوف 48`)
![حذف قطعات هم‌پوشان در گام ۶](assets/step6_hide_parts.webp)

### ۳. پیش‌نمایش نهایی پژو ۴۰۵ روی `greta` (روشن بودن `ركّبها في اللعبة` و `سيارة جديدة`)
![پیش‌نمایش نهایی پژو ۴۰۵ روی greta](assets/final_greta_preview.webp)

### ۴. پیام موفقیت تبدیل در `Czft` (`pegout` / `0x6933BDCEB0D48ED1` روی `sultan`)
![پیام موفقیت تبدیل در Czft](assets/success_popup_sultan.webp)

---

## ✅ ماتریس پیش‌نیازها و پشتیبانی لانچرها

| لانچر / ابزار | وضعیت پشتیبانی | نکته مهم |
| --- | --- | --- |
| **`VODKA`** | ✅ پشتیبانی کامل | سازگار با `s21carloader` و `carloader.dll` |
| **`LarpMoreBetter`** | ✅ پشتیبانی کامل | منوی داخلی (`F4`) برای اسپاون Add-on |
| **`CNF-Larp`** | 🟡 نیاز به بررسی | مطمئن شوید `mods\` و `carloader.dll` فعال است |
| **`VIctory`** | 🟡 نیاز به بررسی | فقط یک نسخه از `ViceHook.dll` نگه دارید |
| **`Darner`** | 🟡 نیاز به بررسی | پوشه حاوی `levels.rpf` را در Czft معرفی کنید |

---

## 🚘 مقایسه خودروهای پایه (`Donor Vehicles`)

| نام Donor | کلاس / رفتار | مناسب برای پژو ۴۰۵؟ | توضیحات |
| --- | --- | --- | --- |
| **`greta`** | سدان جمع‌وجور | ⭐ **بسیار عالی** | تمیزترین نتیجه در تست‌های واقعی بدون بیرون‌زدگی |
| **`sultan`** | دو دیفرانسیل متعادل (AWD) | ✅ عالی | هندلینگ متعادل و پایدار |
| **`schafter3`** | سدان پرشتاب | ✅ خوب | جایگزین سریع‌تر برای رانندگی اسپرت |
| **`vstr`** | سدان اسپرت پرسرعت | ✅ خوب | شتاب بالا و صدای جذاب |
| **`woodland`** | کلاسیک/متفرقه | 🟡 نیازمند تنظیم | ممکن است نیاز به مخفی‌سازی بیشتر در گام ۶ داشته باشد |
| **`buffalo6`** | ماسل/سدان قدرتی | 🟡 متوسط | هندلینگ خشن‌تر و نیازمند تست تراز بدنه |

---

## 🛠️ جدول عیب‌یابی (Troubleshooting Matrix)

| مشکل | علت رایج | راه‌حل دقیق |
| --- | --- | --- |
| داشبورد یا شاسی بیرون زده | مخفی نکردن قطعات پایه | در **`6. قطع سيارة اللعبة`** گزینه‌های **`الشاصي`**، **`الداخلية`** و **`الشكمان`** را حذف کنید و با **`الموتر على السيارة`** چک کنید. |
| خودرو اسپاون نمی‌شود / `carloader.dll` گمشده | نبودن لودر در پوشه فعال | فایل `carloader.dll` را داخل پوشه فعال `mods\` قرار دهید. |
| خطای `no model with this key` | اشتباه بودن مسیر بازی یا نام | در **`⚙`** پوشه اصلی حاوی `levels.rpf` را بدهید و با `pegout` یا `0x6933BDCEB0D48ED1` اسپاون کنید. |
| کیفیت پایین بافت‌ها (Texture) | نبودن تکسچر باکیفیت | فایل `+hi.ytd` را در آرشیو اصلی مود پژو ۴۰۵ خود بررسی کنید. |
| کرش / تداخل Hook | وجود دو نسخه `ViceHook.dll` | فقط **یک نسخه** از `ViceHook.dll` در مسیر بازی نگه دارید. |
| صفحه سیاه هنگام لود سیو | حذف مستقیم مود فعال | **قبل از حذف از `سياراتي المركّبة`**، خودرو را داخل بازی بفروشید و یک‌بار Save کنید! |

---

## 🇬🇧 English Summary

Unofficial community guide (Persian-first, with an **فارسی / English** toggle on the GitHub Pages site) documenting how to convert the **Peugeot 405** GTA V add-on mod (`dlc.rpf` from [GitHub Releases](https://github.com/okgoodnes/peugeot-405-gtavi/releases), `32.80 MiB` / `34,390,528 bytes`, SHA-256: `f1bfa7e039f7044c2fe21ca79f2f1bb36f61ef2adc41b5da5cc8ad784926da20`) into GTA VI PC-port (`VODKA` / `LarpMoreBetter`) using **Czft v1.7.0**, **s21carloader**, `carloader.dll`, and **Kerosene** / **ALI TRAINER**.

> **Downloads:** Both files are published as GitHub Release assets. Use the Releases links above for the latest version.

The `vehicles.txt` file is under `<LarpMoreBetter folder>\bin\mods\ALI TRAINER\` (or `<LarpMoreBetter folder>\mods\ALI TRAINER\` if `mods` is in the launcher root). Replace `ALI TRAINER` with `Kerosene` for the original trainer. For VODKA, use `%LOCALAPPDATA%\VODKA\mods\ALI TRAINER\vehicles.txt` or `%LOCALAPPDATA%\VODKA\mods\Kerosene\vehicles.txt`. `V2VI_CarPorter.exe` also searches these locations and can back up or add the entry.

Documentation and HTML template are licensed under the [MIT License](LICENSE).
