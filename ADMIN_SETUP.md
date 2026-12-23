# Подключение закрытой админ-панели

Панель использует вход через GitHub и базу Supabase. На сайт добавляются только URL проекта и публичный publishable key. GitHub client secret хранится только в настройках Supabase и никогда не добавляется в репозиторий.

## 1. Создать проект Supabase

Создай проект в Supabase и сохрани его пароль базы в надёжном месте. В настройках проекта открой Authentication → Providers → GitHub и включи провайдер. Supabase покажет Callback URL вида `https://<project-ref>.supabase.co/auth/v1/callback`.

## 2. Настроить GitHub OAuth

В GitHub открой Settings → Developer settings → OAuth Apps → New OAuth App:

- Homepage URL: `https://casanka.github.io/sukarisecringe-site/`
- Authorization callback URL: Callback URL, скопированный из настроек Supabase

После создания скопируй Client ID и создай Client secret. Внеси оба значения только в Authentication → Providers → GitHub в панели Supabase. Не присылай Client secret в чат и не записывай его в файлы сайта.

В Authentication → URL Configuration укажи адрес сайта в Site URL и Redirect URLs:

`https://sukarisecringe.lol/`

GitHub Pages перенаправляет адрес `casanka.github.io` на собственный домен. Вход разрешён только по HTTPS; пока в браузере адрес сайта начинается с `http://`, не нажимай вход в админку. Сначала в GitHub → Settings → Pages дождись выпуска сертификата и включи Enforce HTTPS.

## 3. Создать таблицы и правила доступа

В Supabase открой SQL Editor и выполни содержимое файла `supabase/schema.sql`.

Правила разрешают всем посетителям только читать данные сайта. Изменять данные может только GitHub-пользователь, чей UUID добавлен в `site_admins`.

## 4. Подключить проект к сайту

В настройках Supabase скопируй Project URL и publishable key (или legacy anon key). Запиши их в `supabase-config.js`:

```js
window.SUKARISE_SUPABASE = {
  url: "https://твой-project-ref.supabase.co",
  publishableKey: "твой-публичный-ключ",
  ownerUserId: ""
};
```

URL и publishable key публичны и предназначены для клиентского сайта; безопасность обеспечивает RLS из `supabase/schema.sql`. Никогда не вставляй сюда `service_role` key или GitHub Client secret.

Опубликуй изменения и открой GitHub Pages. В навигации появится «Админ». Войди именно в GitHub-аккаунт `casanka`; панель покажет UUID вошедшего пользователя.

## 5. Разрешить доступ только владельцу

Скопируй UUID из панели и:

1. Вставь его в `ownerUserId` в `supabase-config.js`.
2. В Supabase SQL Editor выполни, заменив UUID на свой:

```sql
insert into public.site_admins (user_id)
values ('00000000-0000-0000-0000-000000000000');
```

Опубликуй обновлённый `supabase-config.js`. После этого войти в панель и сохранять изменения сможет только аккаунт GitHub с этим UUID. Новые пользователи GitHub могут увидеть кнопку входа, но база не даст им изменять содержимое.
