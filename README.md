## Задание 1: Юнит-тесты

### Автотесты для проверки программы, которая помогает заказать бургер в Stellar Burgers

### Реализованные сценарии

Созданы юнит-тесты, покрывающие классы `Bun`, `Burger`, `Ingredient`, `Database`.

В тестах используются:
- моки (`unittest.mock`) для изоляции зависимостей класса `Burger`
- параметризация (`pytest.mark.parametrize`) для проверки разных наборов данных

Процент покрытия не ниже 70% (отчёт: `htmlcov/index.html`).

### Структура проекта

- `praktikum` — пакет с кодом программы
- `tests` — пакет с тестами, разделёнными по классам: `bun_test.py`, `burger_test.py`, `ingredient_test.py`, `database_test.py`

### Запуск автотестов

**Установка зависимостей**

> `$ pip install -r requirements.txt`

**Запуск автотестов и создание HTML-отчёта о покрытии**

> `$ pytest --cov=praktikum --cov-report=html`
