<p align="center"><sub><b>Русский</b> · <a href="#english">English</a></sub></p>

# Optional

[![CI](https://github.com/Shikaree68/Optional/actions/workflows/ci.yml/badge.svg)](https://github.com/Shikaree68/Optional/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Собственная реализация `std::optional` на C++17: значение хранится в
выровненном буфере, поддерживаются конструкторы копирования и перемещения,
присваивание, `Emplace`, `Reset`, `Value` и исключение `BadOptionalAccess`.

## Возможности

- Хранение объекта в выровненном буфере без динамической памяти.
- Конструкторы от `const T&` и `T&&`, копирование и перемещение.
- Присваивание значения и другого `Optional`, `Emplace`, `Reset`, `HasValue`.
- Доступ через `Value`, `operator*` и `operator->`; `BadOptionalAccess` для
  пустого значения.
- Тесты на `assert`: создание, копирование, перемещение, присваивание, `Reset`
  и подсчёт живых объектов.

## Сборка и тесты

```bash
g++ -std=c++17 -Wall -Wextra -pedantic main.cpp -o optional_tests
./optional_tests
```

Проверки построены на `assert`: успешный запуск завершается с кодом 0 и ничего
не печатает.

## Структура

- `optional.h` — реализация `Optional<T>` и `BadOptionalAccess`.
- `main.cpp` — тесты.

## English

A from-scratch C++17 `std::optional`: aligned in-place storage, copy and move
construction and assignment, `Emplace`, `Reset`, `Value`, `operator*`,
`operator->` and `BadOptionalAccess`. Build and run the assert-based tests with
`g++ -std=c++17 main.cpp -o optional_tests && ./optional_tests`.

## Лицензия

MIT — см. [LICENSE](LICENSE).
