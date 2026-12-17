# student-to-genius-project## Чеклист разработки (`v0.1-alpha`)

### Этап 1. Инициализация и базовые механики
- [x] **Задание 1.** Создание профиля студента (`Student`)
- [x] **Задание 2.** Калькулятор опыта (XP) и таблица уровней
- [x] **Задание 3.** Распределение стартовых очков
- [x] **Задание 4.** Генератор случайных стартовых бонусов (таланты)
- [x] **Задание 5.** Визуализация стартовых характеристик (grayscale radar chart)
- [x] **Задание 6.** Сохранение и загрузка прогресса (`data/student_profile.json`)
- [x] **Задание 7.** Система достижений (ачивки)
- [x] **Задание 8.** Дневник студента
- [x] **Задание 9.** Коммит в GitHub (`feature/initialization` -> `dev`)

### Этап 2. Геймплей, ветвления и валидация
- [x] **Задание 10.** Генератор случайных событий дня
- [x] **Задание 11.** Выбор специализации и коэффициенты опыта
- [x] **Задание 12.** Мини-игра «Угадай число»
- [x] **Задание 13.** Тест на профпригодность («потенциал гения»)
- [x] **Задание 14.** Система штрафов и бонусов («Выгорание», «Одарённый»)
- [x] **Задание 15.** Визуализация дерева решений специализаций (grayscale)
- [x] **Задание 16.** Обработка ошибок и валидация ввода (`try/except`)
- [x] **Задание 17.** Автоматическое логирование событий в `game_log.txt`
- [x] **Задание 18.** Слияние `dev` в `main` и выпуск релиза `v0.1-alpha`
### Этап 4. Алгоритмы, графы знаний и инвентарь (`v0.5-beta`)
- [x] **Задание 28.** База знаний (словарь из 20 тем и уровней владения 0–100%)
- [x] **Задание 29.** Алгоритм поиска пробелов (фильтрация тем < 50% и приоритизация)
- [x] **Задание 30.** Ручная сортировка навыков (алгоритм сортировки выбором `Selection Sort`)
- [x] **Задание 31.** Алфавитная сортировка и бинарный поиск (`Binary Search`) в Базе знаний
- [x] **Задание 32.** Направленный граф зависимостей навыков (grayscale DAG)
- [x] **Задание 33.** Алгоритм Дейкстры — поиск кратчайшего пути до цели «Стать Гением»
- [x] **Задание 34.** Классы «Инструмент» (`Tool`) и «Инвентарь» (`Inventory`)
- [x] **Задание 35.** Визуализация RPG-сетки инвентаря в `matplotlib` (grayscale)
- [x] **Задание 36.** Документирование архитектуры в `README.md` и выпуск тега `v0.5-beta`

---

## Архитектура системы

Ядро симулятора построено на объектно-ориентированной модели. Центральной сущностью выступает класс **`Student`**, который хранит характеристики, прогресс обучения, базу знаний и владеет объектом **`Inventory`**, управляющим набором инструментов (**`Tool`**).

```mermaid
%%{init: {'theme': 'neutral'}}%%
classDiagram
    class Student {
        +str name
        +int age
        +int level
        +int experience
        +int intelligence
        +int creativity
        +int persistence
        +str talent
        +str specialization
        +dict xp_multipliers
        +list achievements
        +list diary
        +list statuses
        +dict skills
        +dict knowledge_base
        +Inventory inventory
        +display_profile()
    }

    class Inventory {
        +int capacity
        +list~Tool~ items
        +add_item(tool: Tool) bool
        +remove_item(tool_name: str) bool
        +use_item(tool_name: str, student: Student) bool
        +display_bw()
    }

    class Tool {
        +str name
        +str description
        +str effect_stat
        +int effect_value
        +int uses
    }

    class SimulationEngine {
        +calculate_xp_for_next_level(level: int) int
        +trigger_daily_event(student: Student)
        +simulate_semester(student: Student, days: int) DataFrame
        +optimize_study_plan(student: Student, hours: int)
        +find_shortest_path_to_genius(deps: dict, kb: dict)
    }

    Student "1" *-- "1" Inventory : владеет
    Inventory "1" o-- "0..*" Tool : хранит
    SimulationEngine ..> Student : изменяет состояние
```
