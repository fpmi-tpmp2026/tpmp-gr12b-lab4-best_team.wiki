## Диаграмма классов

### Описание диаграммы классов

Диаграмма классов показывает статическую структуру системы «Абитуриент»: классы, их атрибуты, методы и связи между ними.

**Классы:**

| Класс | Атрибуты | Методы |
|-------|----------|--------|
| **Abitura** | id, lastName, firstName, birthDate, ctScores, passingScore | getFullName(), calculateTotalScore() |
| **Vuz** | id, name, description | getName() |
| **DatabaseManager** | dbConnection | connect(), executeQuery(), close() |
| **AuthService** | - | login(), logout() |

**Связи между классами:**

- **Ассоциация** между Abitura и Vuz (многие ко многим) — абитуриент может поступать в несколько вузов, вуз имеет много абитуриентов.
- **Зависимость** от DatabaseManager к Abitura и Vuz — менеджер базы данных работает с этими сущностями.
- **Зависимость** от AuthService к DatabaseManager — сервис аутентификации использует базу данных.

### Диаграмма классов

<img width="741" height="651" alt="Диаграмма классов" src="https://github.com/user-attachments/assets/a9040740-f860-4411-b14e-d5d7e598e7d2" />
