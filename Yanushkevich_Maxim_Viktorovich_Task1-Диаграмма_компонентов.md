## Описание диаграммы компонентов

Диаграмма показывает физическую структуру проекта — из каких файлов он состоит и как они зависят друг от друга.

**Компоненты проекта:**
- `main.c` — точка входа, содержит главное меню.
- `auth.c / auth.h` — модуль аутентификации.
- `car_management.c / car_management.h` — CRUD для автомобилей.
- `insurance_management.c / insurance_management.h` — CRUD для страховок.
- `db_interface.c / db_interface.h` — обёртка над SQLite.
- `reports.c / reports.h` — агрегатные функции и статистика.

**Внешние компоненты:**
- `car_insurance.db` — файл базы данных SQLite.
- `sqlite3` — внешняя библиотека SQLite.

**Зависимости (пунктирные стрелки):**
- `main` зависит от `auth`, `car_management`, `reports`.
- `car_management` и `insurance_management` зависят от `db_interface`.
- `db_interface` зависит от `sqlite3` и `car_insurance.db`.

Такая структура соответствует модели КИС (папки bin, build, includes, src) и обеспечивает разделение ответственности между модулями.
<img width="921" height="281" alt="Диаграмма компонентов drawio" src="https://github.com/user-attachments/assets/73a89430-db6d-4ab0-ae70-a91e0f9d484a" />
