CHOPPER ENGLISH — ПЕРВАЯ ВЕРСИЯ

Содержимое папки:
- index.html — приложение
- styles.css — яркий сине-белый дизайн
- app.js — логика приложения и ИИ-клиент
- data.js — встроенная программа Pre-A1 → B2 и словарь сленга
- manifest.json, sw.js, icon.svg — PWA, офлайн-кеш и иконка

КАК ОПУБЛИКОВАТЬ
1. Создай НОВЫЙ репозиторий GitHub, например ChopperEnglish (лучше Public для GitHub Pages).
2. Загрузи ВСЕ файлы из этой папки в корень репозитория, не саму папку Chopper-English.
3. Settings → Pages → Deploy from a branch → main → /(root) → Save.
4. Через несколько минут открой https://<твой-логин>.github.io/ChopperEnglish/ .
5. В Safari на iPhone: Поделиться → На экран Домой.

ИИ DEEPSEEK
Приложение использует уже существующий Cloudflare Worker:
https://chopper-chinese-ai.suleiman-vergil228.workers.dev
В настройках приложения нужно ввести ACCESS_TOKEN из Cloudflare, НЕ API key DeepSeek.

ВАЖНО: чтобы Worker понимал английский режим, нужно обновить его src/index.js кодом из архива Chopper-English-Worker.zip.
Этот Worker сохраняет совместимость со старым китайским приложением: запрос без app:'english' продолжает использовать китайского репетитора.
В Cloudflare Secrets оставь DEEPSEEK_API_KEY и ACCESS_TOKEN без изменений.
После коммита Cloudflare автоматически опубликует обновлённый Worker.

Прогресс хранится отдельно в localStorage под ключом chopper-english-v1 и не затрагивает Chopper Chinese.
ACCESS_TOKEN хранится локально на устройстве. API-ключ DeepSeek не попадает в приложение или GitHub.
