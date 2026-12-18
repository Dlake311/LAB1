# Лабораторная работа №1

## Эксперименты по внедрению ИИ в обнаружение DDoS-атак

Настольное приложение для регистрации экспериментов и результатов запусков моделей машинного обучения. Это учебная MLOps-система учёта метрик, а не инструмент проведения атак или обучения моделей.

**Стек:** Python 3.12+, PySide6, psycopg2, PostgreSQL 13+. Графический интерфейс рассчитан на Windows, Linux и macOS.

## Запуск

1. Установите Python 3.12+ и PostgreSQL 13+ (сервер должен быть запущен).
2. Скачайте проект или выполните:

   ```bash
   git clone https://github.com/Dlake311/LAB1.git
   cd LAB1
   python -m venv .venv
   ```

3. Активируйте виртуальное окружение и установите зависимости.

   Windows (PowerShell):

   ```powershell
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   .\.venv\Scripts\python.exe main.py
   ```

   Linux/macOS (если команда python отсутствует, используйте python3 при создании venv):

   ```bash
   source .venv/bin/activate
   python -m pip install -r requirements.txt
   python main.py
   ```

4. В главном окне укажите параметры подключения (по умолчанию localhost:5432, БД postgres, пользователь postgres), введите собственный пароль. Роль БД должна иметь права на создание схемы и таблиц. При необходимости создайте отдельную БД в pgAdmin:
   
   ```sql
   CREATE DATABASE lab1;
   ```

   Затем укажите lab1 в поле «База данных».

5. Нажмите **«Создать схему и таблицы»**. Повторный запуск DDL не удаляет существующие данные.
6. Нажмите **«Внести данные» → «Добавить эксперимент»**. Например:

   | Поле | Пример |
   |---|---|
   | Название | RF: обнаружение UDP |
   | Тип атаки | UDP_FLOOD |
   | Набор данных | CIC-DDoS2019 (пример названия) |
   | Признаки | packets, bytes, duration |
   | Активен | Да |

7. В том же окне выберите **«Добавить запуск модели»**. Выберите созданный эксперимент, модель Random Forest, номер 1, статус COMPLETED, Accuracy 0.97, F1 0.94, задержку 12.5 мс. По желанию укажите заметку. Значения приведены для демонстрации, это не результаты реального обучения.
8. Откройте **«Показать данные»**, примените фильтры по атаке, дате или минимальному F1. Закройте окно, чтобы вернуться к главному меню.
9. Нажмите **«Проверить ссылочную целостность и ограничения»**. Программа выполнит восемь проверок в реальном PostgreSQL и выведет результат каждой.

## Структура БД

```mermaid
erDiagram
    EXPERIMENTS ||--o{ RUNS : "содержит"
    RUNS ||--o{ RUN_NOTES : "имеет"
    EXPERIMENTS {
        bigint id PK
        varchar name UK
        enum attack
        text dataset
        text_array features
        date start_date
        boolean active
    }
    RUNS {
        bigint id PK
        bigint experiment_id FK
        varchar model_name
        integer run_number
        enum status
        numeric accuracy
        numeric f1_score
        float latency_ms
        timestamptz recorded_at
    }
    RUN_NOTES {
        bigint id PK
        bigint run_id FK
        text note
    }
```

Таблицы находятся в пользовательской схеме `mlops`.

| Требование | Реализация |
|---|---|
| Текстовые типы | VARCHAR, TEXT |
| Числовые | BIGINT, INTEGER, NUMERIC, DOUBLE PRECISION |
| Булевы | BOOLEAN (active) |
| Дата/время | DATE и TIMESTAMPTZ |
| ENUM | attack_type, run_status |
| Массивы | TEXT[] (features) |
| CREATE и INSERT | schema.sql и параметризованные INSERT в db.py |
| PRIMARY KEY / FOREIGN KEY | PK всех таблиц; FK runs.experiment_id и run_notes.run_id |
| NOT NULL / UNIQUE / CHECK | обязательные поля, уникальное имя и номер запуска в рамках эксперимента, диапазоны метрик |
| ON DELETE / ON UPDATE | RESTRICT и CASCADE для удаления; CASCADE для обновления ключей |
| GUI | отдельные модальные формы ввода и вывода |
| JOIN и фильтры | LEFT JOIN экспериментов и запусков, фильтрация по ENUM, дате, F1 |
| Транзакции | COMMIT при успехе, ROLLBACK при исключении |
| Логирование | app.log с временными метками, INFO/ERROR, SQL и результатами проверок |

## Проверки ограничений

Демонстрация создаёт временные записи внутри транзакции. Для каждого отрицательного сценария применяется SAVEPOINT и ROLLBACK TO SAVEPOINT. В конце временные данные отменяются (значения последовательностей ID могут увеличиться).

| Проверка | Ожидаемый результат |
|---|---|
| Повтор названия эксперимента | UNIQUE, 23505 |
| NULL вместо имени | NOT NULL, 23502 |
| Accuracy > 1 | CHECK, 23514 |
| Неверное значение ENUM | 22P02 |
| Запуск с несуществующим экспериментом | FOREIGN KEY, 23503 |
| Удаление эксперимента с запусками | ON DELETE RESTRICT, 23503 |
| Изменение ID эксперимента | ON UPDATE CASCADE: FK запуска меняется |
| Удаление запуска с заметкой | ON DELETE CASCADE: заметка удаляется |

## Тестирование

Для интеграционных тестов создайте **отдельную** пустую БД `lab1_test` и задайте параметры подключения. Тесты создают схему и временные записи, затем очищают свои данные.

PowerShell:

```powershell
$env:LAB1_TEST_DB = "lab1_test"
$env:PGUSER = "postgres"
$env:PGPASSWORD = "ВАШ_ПАРОЛЬ"
.\.venv\Scripts\python.exe -m unittest -v
```

Linux/macOS:

```bash
export LAB1_TEST_DB=lab1_test
export PGUSER=postgres
read -rs PGPASSWORD
export PGPASSWORD
python -m unittest -v
```

Без переменной LAB1_TEST_DB интеграционные тесты пропускаются. Тесты покрывают вставку, JOIN, фильтры, уникальность, ограничения метрик, атомарность вставки запуска и заметки, ссылочную целостность.

## Файлы

- `main.py` — окна и формы PySide6.
- `db.py` — подключение, SQL, транзакции, ошибки и проверки целостности.
- `schema.sql` — DDL PostgreSQL.
- `test_db.py` — интеграционные тесты.
- `requirements.txt` — зависимости Python.
- `app.log` — создаётся при запуске (исключён из Git).

Пароль не хранится в репозитории. Его можно ввести в приложении или задать через стандартную переменную окружения PGPASSWORD. Журнал не содержит строки подключения с паролем.

