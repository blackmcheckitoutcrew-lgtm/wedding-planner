# Свадебный планировщик (PWA) — стартовый проект

Этот шаблон даёт бесплатное веб‑приложение (PWA), которое работает и на iPhone как «иконка на Домой», синхронизирует данные между **двумя людьми** через Firebase (бесплатный тариф Spark).

## Что внутри
- PWA: `manifest.json`, `service-worker.js` — офлайн‑работа и установка на Домой (Safari).
- Мини‑UI и 4 вкладки: Главная (дата), Задачи, Бюджет, Гости.
- Реальный тайм на Firestore + офлайн кеш (IndexedDB).
- Авторизация Email/Password — вход **только для 2 заранее заданных e‑mail**.

## Быстрый старт (5 шагов)

### 1) Создайте проект Firebase (бесплатно)
- https://firebase.google.com → Create project.
- Включите **Authentication → Email/Password**.
- Включите **Cloud Firestore → Create database**.
- В **Project settings → General → Your apps → Web** создайте Web‑приложение и **скопируйте firebaseConfig** (apiKey, projectId и т. п.).

### 2) Ограничьте доступ правилами (только 2 e‑mail)
Откройте *Firestore Database → Rules* и вставьте **заменив** e‑mail на ваши реальные:
```js
rules_version = '2';
service cloud.firestore {
  match /databases/{db}/documents {
    function allowed() {
      return request.auth != null &&
        (request.auth.token.email == "you1@mail.com" ||
         request.auth.token.email == "you2@mail.com");
    }
    match /weddings/{wid} {
      allow read, write: if allowed();
      match /{sub=**} {
        allow read, write: if allowed();
      }
    }
  }
}
```
Опубликуйте правила (Publish).

### 3) Вставьте ключи в `app.js`
Откройте `app.js` и замените блок:
```js
const firebaseConfig = { apiKey: "PASTE_API_KEY", ... };
const ALLOWED_EMAILS = ["you1@mail.com","you2@mail.com"];
```
на ваши значения (и e‑mail пары пользователей).

### 4) Задеплойте бесплатно
**Вариант А (проще): GitHub Pages**
- Залейте папку проекта в репозиторий GitHub.
- Settings → Pages → Deploy from a branch → `main` / `/root` → Save.
- Откройте ссылку вида `https://username.github.io/repo/`.

**Вариант Б: Vercel**
- Import на vercel.com (бесплатно).

### 5) Установка на iPhone
- Откройте сайт в **Safari** → Поделиться → **Добавить на Домой**.
- Первый запуск: введите e‑mail и пароль (создайте 2 аккаунта в Firebase → Authentication → Users).

Готово: любой из вас добавляет задачи/бюджет/гостей — второй видит это мгновенно.

## Расширение
- Категории бюджета, оплачено/ожидает, файлы чеков.
- Группы гостей, столы, RSVP.
- История изменений, метки, приоритеты.
- Пуш‑уведомления (возможно, но требует доп. настройки).

Удачи! ❤️
