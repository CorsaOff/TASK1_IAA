``` mermaid
gantt
    title Разработка мобильного приложения
    dateFormat  YYYY-MM-DD
    section Подготовка
    Анализ требований   :a1, 2024-01-01, 5d
    section Дизайн
    UI/UX дизайн        :a2, after a1, 7d
    section Разработка
    Фронтенд            :a3, after a2, 10d
    Бэкенд              :a4, after a1, 12d
    section Тестирование
    Тестирование        :a5, after a3 a4, 5d

```