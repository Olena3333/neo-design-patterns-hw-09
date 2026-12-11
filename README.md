# Поведінкові патерни: Шаблонний метод (Template Method) та Ітератор (Iterator)

У цьому проєкті реалізовано завантаження даних користувачів із зовнішнього API (`https://jsonplaceholder.typicode.com/users`), їх експорт у формати CSV, JSON та XML, а також послідовний обхід збережених файлів.

## Структура проєкту

```text
/
└── src/
    ├── exporters/
    │   ├── DataExporter.ts     # Базовий клас із шаблонним методом
    │   ├── CsvExporter.ts      # Експорт у CSV
    │   ├── JsonExporter.ts     # Експорт у JSON
    │   └── XmlExporter.ts      # Експорт у XML
    ├── iterators/
    │   ├── CsvIterator.ts      # Ітератор для CSV-файлу
    │   ├── JsonIterator.ts     # Ітератор для JSON-файлу
    │   └── XmlIterator.ts      # Ітератор для XML-файлу
    ├── data/
    │   └── UserData.ts         # Тип даних користувачів
    ├── main.ts                 # Демонстрація експорту даних
    └── main-iterate.ts         # Демонстрація обходу файлів через ітератори
```

## Реалізація патернів

### 1. Шаблонний метод (`src/exporters/`)
Базовий клас `DataExporter` визначає фіксований алгоритм експорту (`export()`): завантаження даних з API, перетворення у структуру `UserData`, форматування даних у конкретному підкласі (`CsvExporter`, `JsonExporter`, `XmlExporter`) та збереження результату у папку `dist/`.

### 2. Ітератори (`src/iterators/`)
Для послідовного читання експортованих файлів без розкриття деталей їхнього парсингу реалізовано три окремі класи ітераторів:
- **`CsvIterator`** — читає `./dist/users.csv` та парсить рядки у масив об'єктів `UserData`.
- **`JsonIterator`** — читає `./dist/users.json` та парсить JSON-масив у `UserData`.
- **`XmlIterator`** — читає `./dist/users.xml` та витягує дані користувачів із XML-тегів у `UserData`.

Усі три класи реалізують інтерфейс `Iterable<UserData>` через генератор `*[Symbol.iterator]()`, що забезпечує однаковий послідовний обхід користувачів через цикл `for...of` без зміни початкових даних.

## Встановлення та запуск

1. Встановіть залежності:
```bash
npm install
```

2. Згенеруйте файли експорту (`dist/users.csv`, `dist/users.json`, `dist/users.xml`):
```bash
npx ts-node ./src/main.ts
```

3. Запустіть обхід згенерованих файлів через ітератори:
```bash
npx ts-node ./src/main-iterate.ts
```
