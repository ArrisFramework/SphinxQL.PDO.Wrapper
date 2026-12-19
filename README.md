# Arris µFramework SphinxQL PDO Wrapper

Обёртка для полной перестройки RT-индексов **ManticoreSearch** (SphinxQL через PDO):
читает данные из исходной MySQL-таблицы и построчно вставляет их в RT-индекс Manticore
через `REPLACE INTO`, с поддержкой MVA-атрибутов.

Проверено на Manticore 17.5.1. Требования: PHP `^8.2`, расширения `ext-pdo` и `pdo_mysql`.

## Установка

```bash
composer require karelwintersky/arris.toolkit.sphinxql-pdo-wrapper
```

## Подключение

Нужны два PDO-коннекта:

1. к MySQL/MariaDB — источник данных (`SELECT ...`);
2. к ManticoreSearch (порт `9306` по протоколу MySQL) — приёмник (`SHOW TABLES`, `TRUNCATE RTINDEX`, `REPLACE INTO`).

```php
use Arris\Toolkit\SphinxQL\PDOWrapper;

$mysql_connection = new \Arris\Database\DBWrapper([
    'driver'    =>  'mysql',
    'hostname'  =>  getenv('DB.HOST'),
    'username'  =>  getenv('DB.USERNAME'),
    'password'  =>  getenv('DB.PASSWORD'),
    'database'  =>  getenv('DB.NAME'),
    'charset'   =>  'utf8',
    'charset_collate'   =>  'utf8_general_ci',
    'slow_query_threshold'  => 1
]);

$sphinx_connection = new \Arris\Database\DBWrapper([
    'driver'            =>  'mysql',
    'hostname'          =>  getenv('SEARCH.HOST'),
    'database'          =>  NULL,
    'username'          =>  getenv('SEARCH.USER'),
    'password'          =>  getenv('SEARCH.PASSWORD'),
    'port'              =>  getenv('SEARCH.PORT'),
    'charset'           =>  NULL,
    'charset_collate'   =>  NULL
]);

$toolkit = new PDOWrapper($mysql_connection, $sphinx_connection);
```

### Важно про PDO и Manticore

ManticoreSearch не поддерживает native prepared statements (запрос падает с
`1047 unknown command`), поэтому для коннекта к searchd должна быть включена эмуляция
подготовленных выражений. Обёртка выставляет это сама в конструкторе:

```php
$sphinx_connection->setAttribute(PDO::ATTR_EMULATE_PREPARES, true);
```

Отдельный коннект к Manticore не влияет на настройки MySQL-коннекта.
`$logger` необязателен; по умолчанию используется `Psr\Log\NullLogger`.

## Опции

```php
$toolkit->setOptions([
    'chunk_length'          => 500,   // размер чанка выборки из MySQL (целое > 0), по умолчанию 500
    'log_rows_inside_chunk' => false, // логировать каждую строку (debug в логгер + вывод в messenger)
    'log_total_rows_found'  => true,  // выводить общее число найденных строк
    'log_before_chunk'      => true,  // выводить сообщение перед обработкой чанка
    'log_after_chunk'       => true,  // выводить сообщение после обработки чанка
    'sleep_after_chunk'     => true,  // делать паузу после каждого чанка
    'sleep_time'            => 1,     // длительность паузы в секундах (int)
    'log_before_index'      => true,  // выводить заголовок индекса
    'log_after_index'       => true,  // выводить итог по индексу
]);
```

`setOptions()` каждый раз задаёт полный набор опций с дефолтами для неуказанных ключей.
Если `sleep_time == 0`, `sleep_after_chunk` принудительно отключается.

> Старое имя `setRebuildIndexOptions()` больше не существует — используйте `setOptions()`.

## Консольный вывод (messenger)

По умолчанию сообщения просто выводятся в `echo`. Можно задать свой обработчик:

```php
use Arris\Toolkit\CLIConsole;

$toolkit->setConsoleMessenger([CLIConsole::class, 'say']);
```

`messenger` — отдельный консольный канал; он не заменяет PSR-3 логгер.

## Логгер

В конструктор можно передать любой `Psr\Log\LoggerInterface`. Обёртка пишет:

- `info` — начало перестройки (таблица, индекс, условие), найденное количество записей, итог;
- `debug` — обработка чанков, строк (при `log_rows_inside_chunk`), завершение чанка;
- `error` — перед `PDOWrapperException` и при ошибках выполнения PDO-запросов.

```php
$toolkit = new PDOWrapper($mysql_connection, $sphinx_connection, [], $logger);
```

## Перестройка RT-индекса

### Сигнатура

```php
rebuildAbstractIndex(
    string $mysql_table,
    string $searchd_index,
    Closure $make_updated_set_method,
    string $condition = '',
    bool $mva_columns_used = false,
    array $mva_indexes_list = []
): int
```

- `$mysql_table` — исходная таблица MySQL;
- `$searchd_index` — имя RT-индекса (таблицы) в Manticore;
- `$make_updated_set_method` — замыкание, преобразующее строку из MySQL в массив данных для вставки в индекс;
- `$condition` — условие выборки из MySQL **без `WHERE`**;
- `$mva_columns_used` — использовать ли MVA-атрибуты;
- `$mva_indexes_list` — имена MVA-атрибутов (их значения подставляются в запрос как `(...)` и не биндятся через плейсхолдеры);
- возвращает количество обновлённых записей.

### Пример без MVA

```php
$rt_index = getenv('SEARCH.RT_INDEX.ARTICLES');

$count_rebuilt = $toolkit->rebuildAbstractIndex(
    'articles',
    $rt_index,
    static function ($item) {
        return [
            'id'         => $item['id'],
            'title'      => $item['title'],
            'short'      => $item['short'],
            'text'       => $item['text_bb'],
            'date_added' => (new DateTime($item['cdate']))->getTimestamp(),
            'author'     => $item['author'],
            'cdate'      => $item['cdate'],
            'url'        => $item['url'],
        ];
    },
    's_draft = 0'
);
```

### Пример с MVA и JSON

Для MVA-атрибутов (тип `multi` в Manticore) значение можно передать строкой
`'1,2,3'` или массивом целых `[1, 2, 3]`. Допускаются только неотрицательные целые;
пустое или нечисловое значение приведёт к `PDOWrapperException`.

```php
$count_rebuilt = $toolkit->rebuildAbstractIndex(
    'articles',
    getenv('SEARCH.RT_INDEX.ARTICLES'),
    static function ($item) {
        return [
            'id'         => $item['id'],
            'title'      => $item['title'],
            'short'      => $item['short'],
            'text'       => $item['text_bb'],
            'date_added' => strtotime($item['cdate']),
            'author'     => $item['author'],
            'meta'       => json_encode(['rubric' => $item['rubric_id']]),
            'cdate'      => $item['cdate'],
            'url'        => $item['url'],
            'rubrics'    => implode(',', array_keys($item['rubrics'])),
            'districts'  => [1, 2, 3],
        ];
    },
    's_hidden = 0 AND s_draft = 0',
    true,
    ['rubrics', 'districts']
);
```

### Проверка наличия индекса

```php
$exists = $toolkit->checkIndexExist('rt_47newsru_articles');
```

## Поведение и ограничения Manticore

- Перестройка начинается с `TRUNCATE RTINDEX <index> WITH RECONFIGURE`, затем данные
  читаются чанками из MySQL (`ORDER BY id DESC LIMIT offset, size`) и вставляются через
  `REPLACE INTO`. Если процесс прервётся посередине, индекс останется частично заполненным:
  транзакций в Manticore нет.
- `REPLACE INTO` полностью заменяет документ по `id`; набор ключей, возвращаемый замыканием,
  должен соответствовать схеме индекса (поля, атрибуты, MVA, JSON).
- Условие `$condition` и имена таблицы/индекса подставляются в запрос как есть и должны
  формироваться доверенным кодом.
- `checkIndexExist()` и `rebuildAbstractIndex()` проверяют наличие индекса через
  `SHOW TABLES LIKE '...'`.
- Ошибки PDO пробрасываются (при `ERRMODE_SILENT` обёртка сама проверяет результат
  `query()` и бросает `PDOWrapperException`); перед `PDOWrapperException` пишется запись
  в логгер с уровнем `error`.

## Исключения

Класс `Arris\Toolkit\SphinxQL\PDOWrapperException` наследует `\RuntimeException`.
Основные случаи:

- не задан индекс или исходная таблица;
- индекс отсутствует в Manticore;
- `chunk_length` не является положительным целым;
- некорректное MVA-значение (пустое, нечисловое, отрицательное, неверный тип);
- ошибка выполнения PDO-запроса при `ERRMODE_SILENT`.

## Миграция со старых версий

| Было (старый `SphinxToolkit` / ранние версии) | Стало |
|---|---|
| `setRebuildIndexOptions(array $options)` | `setOptions(array $options)` |
| `rebuildAbstractIndexMVA($table, $index, $closure, $condition, $mva_list)` | `rebuildAbstractIndex($table, $index, $closure, $condition, true, $mva_list)` |
| `createInstance(...)`, `init(...)`, `rt_RebuildAbstractIndex(...)`, `EmulateBuildExcerpts(...)` | Не реализованы; используйте `PDOWrapper` и `rebuildAbstractIndex()` |

MVA-значения теперь можно передавать как строку `'1,2,3'` или массив целых и они
валидируются автоматически.
