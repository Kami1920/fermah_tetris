# CRYPTO BLOCKS: BUILD YOUR TOWN

A crypto-themed, retro arcade block-stacking game (Tetris-style) that runs fully in your browser. One self-contained HTML file, zero dependencies, works offline: the official Fermah & Ultramint logos, the creator's mascot character and the pixel font are embedded directly in the file, and all music and sound effects are generated live with the Web Audio API.

**POWERED BY FERMAH & ULTRAMINT**

Produced by **@Bitbox50** (Twitter/X) — **kami195** (Discord)

Mint more fun: **https://ultramint.xyz**

---

## How to Play (English)

### Play it

- Open the game file (`index.html` in this repository) in any modern browser (Chrome, Firefox, Edge, Safari) — desktop or mobile, nothing to install.
- Or play it online once GitHub Pages is enabled: `https://kami1920.github.io/fermah_tetris/` (Settings → Pages → deploy from `main`).

### Gameplay

Stack the falling crypto cubes — **BTC ₿ (orange/gold)**, **ETH Ξ (blue/silver)**, **SOL (purple)**, **TRX ₮ (red)** — to complete full horizontal rows. Completed rows clear and score points. The game ends when the stack reaches the top.

- **NEXT BLOCK preview** shows the crypto block coming next.
- A **ghost outline** shows where the block will land.
- Speed increases as your **level** rises (level up every 10 lines).

### Scoring

| Lines cleared | Points |
| --- | --- |
| 1 line | 100 |
| 2 lines | 300 |
| 3 lines | 600 |
| 4 lines (TETRIS!) | 1000 |

Soft drop = +1 per cell, hard drop = +2 per cell. Consecutive clears build a combo. Your best score is saved in the browser (localStorage).

### Build Your Town

Score milestones evolve your crypto town — watch it grow in the side panel:

| Score | Building |
| --- | --- |
| 2,000 | TWO-STORY CRYPTO HOUSE |
| 5,000 | MODERN CRYPTO VILLA |
| 10,000 | GIANT CRYPTO SKYSCRAPER |

(You start with the CRYPTO COTTAGE.)

### Special Helpers

Clear lines to charge both helpers. When a helper's power meter is full, it enters the board on its own with a dedicated animation, its own sound identity and an on-screen announcement:

- **FERMAH — MEGA BLAST:** a spectacular explosion that vaporizes the bottom three rows of the stack.
- **ULTRAMINT — MINT CLEANER:** a mint-energy wave sweeps the board and removes unwanted blocks, opening up fresh playing space.

### Controls

- **Desktop:** LEFT / RIGHT arrows move, UP rotates, DOWN soft drop, SPACE hard drop, P pauses.
- **Mobile:** touch pads appear automatically under the board (move left/right, rotate, soft drop, hard drop).

### Audio

- Original **chiptune soundtrack** composed and generated in real time with the Web Audio API — no audio files. The music starts when you press START GAME (browser autoplay policy) and its tempo rises with your level.
- Full sound set: move, rotate, lock, hard drop, single clear, multi-line combos, Fermah Mega Blast explosion, Ultramint Mint Cleaner activation, level-up fanfare, town-evolution fanfare, high-score jingle, game over. Fermah and Ultramint each have a distinct audio identity.
- Independent controls: **music on/off**, **SFX on/off**, **music volume slider**, **SFX volume slider**. Your audio settings are remembered between sessions.

---

## راهنمای فارسی

**CRYPTO BLOCKS: BUILD YOUR TOWN** یک بازی آرکید مکعب‌چینی به سبک رترو با تم ارزهای دیجیتال است که کاملاً داخل مرورگر اجرا می‌شود؛ یک فایل HTML مستقل، بدون هیچ وابستگی خارجی. لوگوهای رسمی Fermah و Ultramint، شخصیت سازنده و فونت پیکسلی داخل فایل جاسازی شده‌اند و همه موسیقی و افکت‌های صوتی به‌صورت زنده با Web Audio API ساخته می‌شوند.

### اجرا

فایل `index.html` را با مرورگر باز کنید (روی گوشی یا کامپیوتر). اگر GitHub Pages را در تنظیمات مخزن فعال کنید (Settings → Pages → شاخه main)، بازی روی آدرس `https://kami1920.github.io/fermah_tetris/` در دسترس عموم قرار می‌گیرد.

### روش بازی

- با کلیدهای جهت‌دار (دسکتاپ) یا دکمه‌های لمسی زیر صفحه (موبایل) مکعب‌های بیت‌کوین، اتریوم، سولانا و ترون را جابه‌جا و چرخش دهید و ردیف‌های کامل را پاک کنید.
- امتیازها: ۱ خط = ۱۰۰، ۲ خط = ۳۰۰، ۳ خط = ۶۰۰، ۴ خط (تتریس) = ۱۰۰۰؛ نرم‌فرود +۱ و فرود سریع +۲ برای هر خانه.
- هر ۱۰ خط یک سطح بالا می‌روید و سرعت بیشتر می‌شود.
- با رسیدن امتیاز به ۲۰۰۰ / ۵۰۰۰ / ۱۰۰۰۰ شهر شما ارتقا می‌یابد: خانه دو طبقه، ویلای مدرن کریپتو، آسمان‌خراش غول‌پیکر کریپتو.
- دو دستیار داریم: **FERMAH با MEGA BLAST** (انفجار و پاک‌سازی سه ردیف پایین) و **ULTRAMINT با MINT CLEANER** (موج نعنایی که بلوک‌های اضافی را پاک می‌کند و فضا باز می‌کند). با پاک‌کردن خط‌ها شارژ می‌شوند و خودکار وارد میدان می‌شوند.
- موسیقی با زدن START GAME شروع می‌شود و با بالا رفتن سطح، تندتر می‌شود؛ کلیدهای روشن/خاموش موسیقی و افکت و اسلایدر صدای جداگانه در پنل تنظیمات صدا هستند و تنظیمات شما ذخیره می‌شود.
- بالاترین امتیاز در مرورگر ذخیره می‌شود.

---

## Tech Notes

- Pure vanilla HTML + CSS + JavaScript in a single self-contained file.
- Canvas 2D rendering, 7-bag randomizer, SRS-style rotation with wall kicks, ghost piece, lock delay with move resets.
- Procedural Web Audio chiptune loop + full SFX set, independent gain nodes for music and SFX.

## Producer

- Twitter/X: **@Bitbox50**
- Discord: **kami195**

POWERED BY FERMAH & ULTRAMINT — https://ultramint.xyz

## License

MIT — see [LICENSE](LICENSE).
