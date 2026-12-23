# Як зібрати та встановити APK «Облік годин» на Android

Проєкт уже переведено з PWA на нативну оболонку **Capacitor Android** (`android/`). Усі екрани, розрахунки, теми, перерахунок валют (CZK → UAH / USD) та нативний експорт CSV/JSON через системне меню «Поділитися» повністю збережено.

Оскільки хмарне середовище AI Studio не містить Android SDK і Java/Gradle, готовий `.apk` файл потрібно скомпілювати одним із двох способів нижче.

---

## Спосіб 1 (найпростіший, без Android Studio): GitHub Actions

1. Синхронізуйте або завантажте цей проєкт у свій репозиторій на **GitHub**.
2. Відкрийте вкладку **Actions** у репозиторії — workflow **Build Android APK** запуститься автоматично (або натисніть **Run workflow** вручну).
3. Після завершення збірки (~2–4 хв) завантажте артефакт **`oblik-hodyn-apk`** — усередині буде файл `app-debug.apk`.
4. Перенесіть `app-debug.apk` на телефон і відкрийте для встановлення (дозвольте встановлення з невідомих джерел, якщо Android запитає).

---

## Спосіб 2 (локально на компʼютері): Android Studio

1. Встановіть **Node.js 22+** та **Android Studio** (з Android SDK і JDK 21).
2. У папці проєкту виконайте:
   ```bash
   npm install
   npm run cap:sync
   npm run cap:open
   ```
3. В Android Studio виберіть меню: **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Готовий файл зʼявиться за адресою:
   `android/app/build/outputs/apk/debug/app-debug.apk`
