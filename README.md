# ДЗ-1 — ETL синтетических заказов

## Источник

Генератор Faker создаёт 1 000 синтетических заказов за октябрь 2026 года в [ячейке Extract](notebooks/etl.ipynb)

Выбрали Faker, чтобы получать тот же набор заказов при каждом запуске с фиксированным seed

| Поле | Тип | Значение |
| --- | --- | --- |
| `id` | `str` | UUID заказа |
| `date` | `str` | Дата и время в формате `ДД.ММ.ГГГГ ЧЧ:ММ:СС` |
| `customer_id` | `str` | Идентификатор клиента |
| `total` | `str` | Сумма с десятичной запятой |
| `status` | `str` | Статус с возможными пробелами и разным регистром |

Пример исходной записи

```json
{
  "id": "a5aec797-8306-403b-b38b-2ffc80a4df5a",
  "date": "06.10.2026 18:47:05",
  "customer_id": "14",
  "total": "3360,03",
  "status": " PROCESSING "
}
```

## Целевая таблица

Таблица `stg.orders` создаётся при первом запуске PostgreSQL с пустым томом — [init/init.sql](init/init.sql)

| Столбец | Тип PostgreSQL |
| --- | --- |
| `order_id` | `UUID PRIMARY KEY` |
| `order_date` | `TIMESTAMP` |
| `user_id` | `INTEGER` |
| `amount` | `NUMERIC(10, 2)` |
| `status` | `VARCHAR(50)` |
| `loaded_at` | `TIMESTAMPTZ` |

## Пайплайн

```text
Faker → приведение типов и нормализация статусов → PostgreSQL (stg.orders) → COUNT(*) и первые 5 строк
```

## Запуск

Нужны Python 3.10+ и запущенный Docker с Compose

```bash
git clone https://github.com/7marianaai/first-etl-pipeline.git dz1
cd dz1
cp .env.example .env
docker compose up -d --wait
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m notebook
```

Если порт `15432` занят, меняем `POSTGRES_PORT` в `.env` перед запуском Docker Compose

Открываем `notebooks/etl.ipynb` и выполняем **Kernel → Restart Kernel and Run All Cells**

Проверяем число строк в отдельном терминале из папки `dz1`

```bash
docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT COUNT(*) FROM stg.orders;"'
```

## Результат

Первый запуск добавляет 1 000 заказов, повторный добавляет 0 благодаря `ON CONFLICT DO NOTHING`

![Число строк и первые пять заказов](docs/etl-result.png)

## Что можно улучшить

- добавить журнал с числом вставленных и пропущенных заказов
