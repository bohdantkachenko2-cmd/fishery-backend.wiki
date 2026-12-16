**Виконали:** Бригада 7, ІТУ-23-2

## Опис системи
Вебзастосунок для обліку рибальських уловів та водойм, реалізований на базі **Node.js**, **Express 5**, **SQLite** та **Knex**.

## Архітектура бази даних
База даних `fishery.db` складається з двох пов'язаних таблиць, створених за допомогою міграцій Knex:

| Таблиця | Основні поля | Опис |
| --- | --- | --- |
| `water_bodies` | `id`, `name`, `water_type` | Довідник водойм |
| `catches` | `id`, `species`, `gear`, `avg_weight_kg`, `season`, `caught_date`, `water_body_id` | Записи уловів із зовнішнім ключем на таблицю `water_bodies` |

## Маршрути REST API
- `GET /api/water-bodies` — отримання списку всіх водойм із бази даних
- `GET /api/catches` — отримання списку уловів разом із назвами водойм
- `POST /api/catches` — додавання нового запису улову
- `DELETE /api/catches/:id` — видалення одного запису улову за його ID
- `DELETE /api/catches` — очищення всієї таблиці уловів

## Запуск проєкту та міграцій
```bash
npm install
npx knex migrate:latest
npx knex seed:run
npm run dev