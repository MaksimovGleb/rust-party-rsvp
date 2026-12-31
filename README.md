# Party RSVP

Сервис приглашений на вечеринки: организатор создаёт вечеринку, рассылает приглашения, а гости отвечают, придут они или нет (RSVP).

## Стек

- **Бэкенд**: [Laravel for Rust](https://laravel.com/rust/docs) (Rust, Axum, Tokio)
- **База данных**: PostgreSQL
- **Фронтенд**: Inertia + TypeScript + Tailwind (React, планируется переход на Vue)

## Требования

- Rust 1.99+
- Node.js 20+
- PostgreSQL 15+
- [Laravel CLI](https://laravel.com/rust/docs/installation)

## Запуск

1. Скопировать `.env.example` в `.env` и указать подключение к базе в `DATABASE_URL`.
2. Установить зависимости фронтенда:

   ```bash
   npm install
   ```

3. Выполнить миграции:

   ```bash
   laravel migrate
   ```

4. Запустить сервер, очередь и Vite:

   ```bash
   laravel dev
   ```

5. Открыть [http://127.0.0.1:8000](http://127.0.0.1:8000).

## Тесты

```bash
cargo test
```

## Лицензия

[MIT](LICENSE.md)
