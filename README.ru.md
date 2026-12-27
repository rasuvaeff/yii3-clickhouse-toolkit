# rasuvaeff/yii3-clickhouse-toolkit

[![Stable Version](https://poser.pugx.org/rasuvaeff/yii3-clickhouse-toolkit/v/stable)](https://packagist.org/packages/rasuvaeff/yii3-clickhouse-toolkit)
[![Total Downloads](https://poser.pugx.org/rasuvaeff/yii3-clickhouse-toolkit/downloads)](https://packagist.org/packages/rasuvaeff/yii3-clickhouse-toolkit)
[![Build](https://github.com/rasuvaeff/yii3-clickhouse-toolkit/actions/workflows/build.yml/badge.svg)](https://github.com/rasuvaeff/yii3-clickhouse-toolkit/actions)
[![Static analysis](https://github.com/rasuvaeff/yii3-clickhouse-toolkit/actions/workflows/static-analysis.yml/badge.svg)](https://github.com/rasuvaeff/yii3-clickhouse-toolkit/actions)
[![Psalm Level](https://shepherd.dev/github/rasuvaeff/yii3-clickhouse-toolkit/level.svg)](https://shepherd.dev/github/rasuvaeff/yii3-clickhouse-toolkit)
[![License](https://poser.pugx.org/rasuvaeff/yii3-clickhouse-toolkit/license)](https://packagist.org/packages/rasuvaeff/yii3-clickhouse-toolkit)
[English version](README.md)

Yii3 config-bridge для [`rasuvaeff/clickhouse-toolkit`](https://github.com/rasuvaeff/clickhouse-toolkit).
Установите его — и ClickHouse-клиент, migration-runner и три консольные команды
миграций подключаются к контейнеру прямо из переменных окружения `CLICKHOUSE_*`
— без ручного шаблонного `config/di.php`.

Пакет поставляет **только конфигурацию** (`config/di.php` + `config/params.php`)
и небольшую parameter-фабрику. Вся реальная ClickHouse-механика находится в
`rasuvaeff/clickhouse-toolkit`; это связка, делающая установку однострочной в
Yii3-приложении.

> Используете AI-ассистента для написания кода? В [llms.txt](llms.txt) — компактный
> API-справочник.

## Требования

- PHP 8.3–8.6
- [`rasuvaeff/clickhouse-toolkit`](https://github.com/rasuvaeff/clickhouse-toolkit) `^1.10` (подтягивается автоматически)
- [`rasuvaeff/context`](https://github.com/rasuvaeff/context) `^0.5` или `^1.0` (подтягивается автоматически)
- Yii3-приложение, использующее [`yiisoft/config`](https://github.com/yiisoft/config)
  со стандартной настройкой `RecursiveMerge::groups('params', …)` (дефолт app-template'а)
- PSR-18 HTTP-клиент + PSR-17 фабрики (например `guzzlehttp/guzzle`)

## Установка

```bash
composer require rasuvaeff/yii3-clickhouse-toolkit
```

`yiisoft/config` автоматически обнаруживает bundled config-plugin.

## Что подключается

После установки следующие container-entries разрешаются из смерженного конфига:

| Container id | Разрешается в | Заметки |
|---|---|---|
| `Rasuvaeff\ClickHouseToolkit\ClickHouseConfig` | `ClickHouseConfig` | строится из params ниже |
| `Rasuvaeff\ClickHouseToolkit\ClickHouseClientFactory` | `ClickHouseClientFactory` | подхватывает app-bound PSR-18 клиент / PSR-17 фабрики, если они есть |
| `SimPod\ClickHouseClient\Client\PsrClickHouseClient` | live client | через `ClickHouseClientFactory::create()` |
| `Rasuvaeff\ClickHouseToolkit\ContextClickHouseClient` | context-aware decorator | проверяет отмену/deadline и передаёт остаток времени в `max_execution_time` |
| `Rasuvaeff\Context\Context` | по умолчанию background context | замените binding на текущий context запроса/job |
| `SimPod\ClickHouseClient\Client\ClickHouseClient` | alias → `ContextClickHouseClient` | type-hint интерфейса |
| `Rasuvaeff\ClickHouseToolkit\ClickHouseMigrationRunner` | migration runner | требует `migrationsPath` (см. ниже) |
| `Rasuvaeff\ClickHouseToolkit\ClickHouseMigrationRunnerInterface` | alias → runner | |
| `Rasuvaeff\ClickHouseToolkit\ClickHouseMigrationGenerator` | migration generator | требует `migrationsPath` |
| `Rasuvaeff\ClickHouseToolkit\ClickHouseMutationBuilder` | mutation builder | `ALTER … UPDATE/DELETE`, поверх live-клиента |
| `Rasuvaeff\ClickHouseToolkit\ClickHousePartitionManager` | partition manager | drop/attach/freeze/move partition'ов, поверх live-клиента |

Три консольные команды регистрируются в `yiisoft/yii-console`:

| Команда | Действие |
|---|---|
| `clickhouse:migrations:generate <description>` | создать следующий `NNN_*.sql` файл |
| `clickhouse:migrations:status` | показать applied / pending / missing / diverged |
| `clickhouse:migrations:migrate` | применить pending-миграции |

## Конфигурация

Дефолты берутся из переменных окружения. Переопределите любой из них,
переопределив params-ключ `rasuvaeff/yii3-clickhouse-toolkit` в конфиге приложения.

| Param | Env var | По умолчанию |
|---|---|---|
| `host` | `CLICKHOUSE_HOST` | `127.0.0.1` |
| `port` | `CLICKHOUSE_PORT` | `8123` |
| `database` | `CLICKHOUSE_DB` | `default` |
| `username` | `CLICKHOUSE_USER` | `default` |
| `password` | `CLICKHOUSE_PASSWORD` | `''` |
| `secure` | `CLICKHOUSE_SECURE` | `false` (принимает `1/true/on/yes`) |
| `migrationsPath` | `CLICKHOUSE_MIGRATIONS_PATH` | *unset — требуется для миграций, если не задан `migrationsNamespace`* |
| `migrationsNamespace` | — | *unset — PSR-4 namespace, резолвится в каталог миграций* |
| `migrationsTable` | `CLICKHOUSE_MIGRATIONS_TABLE` | `_migrations` |
| `migrationPlaceholders` | — | `[]` |

### Откуда читаются значения

Каждая переменная ищется сначала в `getenv()`, затем в `$_ENV`, затем в
`$_SERVER`; побеждает первое непустое значение, а умолчание применяется, только
если его нет нигде.

Запасной путь важен для развёртываний на `.env`. `Dotenv::createImmutable()` из
`vlucas/phpdotenv` — вариант, который рекомендует сама библиотека — намеренно не
вызывает `putenv()`: он пишет только в `$_ENV` и `$_SERVER`. Поэтому чтение
через один `getenv()` ничего не видит на обычном PHP-FPM/CLI-развёртывании,
которое полагается на файл `.env` (типичный случай — cron-запись
`php yii some:command`), и пакет молча взял бы свои умолчания —
`127.0.0.1:8123`, база `default`, пустой пароль — вместо сообщения об ошибке
конфигурации. Под Docker Compose это работает случайно: `env_file:` кладёт
значения в окружение процесса контейнера.

Пустое значение считается незаданным и передаёт очередь следующему источнику;
`"0"` — нет, поэтому `CLICKHOUSE_SECURE=0` читается как заданное.

У `migrationsPath` **нет безопасного дефолта**: резолв migration runner'а или
generator'а без него бросает явное `RuntimeException`, а не молча работает
относительно рабочего каталога. Установите env-переменную или укажите param на
ваш каталог миграций:

```php
// config/common/params.php
return [
    'rasuvaeff/yii3-clickhouse-toolkit' => [
        'migrationsPath' => dirname(__DIR__, 2) . '/resources/clickhouse-migrations',
    ],
];
```

### Поиск миграций по namespace

`migrationsNamespace` — альтернатива явному пути. Он резолвится через
PSR-4-карту композера (`vendor/composer/autoload_psr4.php`) — так же, как
`yiisoft/db-migration` резолвит свои namespace'ы миграций:

```php
// config/common/params.php
return [
    'rasuvaeff/yii3-clickhouse-toolkit' => [
        'migrationsNamespace' => 'App\\Infrastructure\\ClickHouse\\Migration',
    ],
];
```

С точки зрения PHP namespace фиктивный — классов в `*.sql` нет, — но каталог
лежит внутри PSR-4-дерева приложения, поэтому карта композера и есть верный
источник. Два преимущества перед путём:

- namespace — свойство кода, одинаковое на всех окружениях, а не строка в `.env`
  каждого стенда, которую ни один локальный запуск не проверит;
- он не съезжает при переносе файла конфигурации, в отличие от
  `dirname(__DIR__, 2)`.

| Правило | Детали |
|---|---|
| Приоритет | Явный непустой `migrationsPath` перекрывает namespace. Приложения, уже настроенные так, не затронуты, а каталог миграций вне PSR-4-дерева остаётся доступным. |
| Не задано ничего | Без изменений: `RuntimeException`, называющее оба способа. |
| Namespace не резолвится | `RuntimeException` с namespace **и каждым проверенным путём** — ровно та диагностика, которой нет у варианта с путём. |
| Побеждает длиннейший префикс | Вложенный префикс (`App\Billing\`) может указывать не туда, куда родительский; namespace принадлежит длиннейшему совпадению, к более короткому переходим, только если длинный не указывает ни на один существующий каталог. |
| Переименованный vendor | Карта ищется как `vendor/composer/autoload_psr4.php` выше этого пакета. Приложение, переименовавшее каталог vendor, настраивает `migrationsPath`. |

Оба потребителя — `ClickHouseMigrationRunner` и `ClickHouseMigrationGenerator` —
строят путь из одного и того же DI-замыкания, поэтому namespace резолвится в
одном месте и доходит до обоих.

### Служебная таблица миграций

`migrationsTable` задаёт таблицу, в которой раннер записывает применённые
миграции. Имя, отличное от `_migrations`, нужно в двух случаях:

- **Переход на этот пакет там, где `_migrations` уже существует** с другой
  схемой — например, самописная `(name, applied_at)`. `CREATE TABLE IF NOT
  EXISTS` раннера находит её и ничего не делает, а первое же чтение падает на
  отсутствующей колонке `checksum` — *до* чтения любого файла миграции, поэтому
  починку нельзя поставить самой миграцией. Направьте раннер на свежее имя,
  дайте ему заново применить (идемпотентные) миграции, а старую таблицу удалите
  когда удобно.
- **Два приложения на одной базе ClickHouse** — каждому своя.

```dotenv
CLICKHOUSE_MIGRATIONS_TABLE=app_schema_migrations
```

Имя подставляется в SQL, а не биндится, поэтому `clickhouse-toolkit` проверяет
его как простой идентификатор и иначе бросает исключение; форма с базой,
`analytics._migrations`, тоже отвергается. Параметр не-строка откатывается к
умолчанию, а не попадает в строковый аргумент.

### Плейсхолдеры миграций

`migrationPlaceholders` передаётся раннеру как подстановки `{{key}}`,
применяемые к каждому файлу миграции **до** вычисления контрольной суммы и
выполнения. Так пакет может поставлять DDL, имя таблицы в котором настраивает
приложение, а не хардкодит сам пакет:

```php
// config/common/params.php
'rasuvaeff/yii3-clickhouse-toolkit' => [
    'migrationPlaceholders' => [
        'exposures_table' => 'ab_exposures',
    ],
],
```

Нестроковые ключи и нескалярные значения отбрасываются, не доходя до
`str_replace()`. Неразрешённый `{{…}}` заставляет раннер бросить исключение с
именем файла и токена — опечатка не уезжает в ClickHouse. Изменение значения
после применения миграции сообщается как расхождение; что с этим делать —
в README пакета `rasuvaeff/clickhouse-toolkit`.


## Использование

Type-hint'ьте клиент (или интерфейс) в любом месте приложения:

```php
use SimPod\ClickHouseClient\Client\ClickHouseClient;

final readonly class ReportService
{
    public function __construct(private ClickHouseClient $client) {}

    public function activeUsers(): int
    {
        return (int) $this->client->select('SELECT count() FROM events')->getRows()[0]['count()'];
    }
}
```

Bridge оборачивает live-клиент в `ContextClickHouseClient`. По умолчанию
используется background context, поэтому существующие установки продолжают
работать. Keppio или другое Yii3-приложение может передать context текущего
запроса/job через свой DI:

```php
use Rasuvaeff\Context\Context;

return [
    Context::class => static fn (): Context => $currentContext,
];
```

Context проверяется до и после каждой операции ClickHouse. Если задан deadline,
оставшийся бюджет передаётся в ClickHouse как `max_execution_time`.

Запустите миграции из консоли Yii3:

```bash
./yii clickhouse:migrations:generate "create events table"
./yii clickhouse:migrations:migrate
./yii clickhouse:migrations:status
```

### Кастомный PSR-18 клиент (timeouts / TLS)

Забиндите собственный сконфигурированный PSR-18 клиент в приложении; bridge
автоматически инжектирует его в `ClickHouseClientFactory` (он читает
`Psr\Http\Client\ClientInterface` и PSR-17 фабрики из контейнера, когда они
привязаны, иначе fallback'ает на auto-discovery):

```php
// config/common/di.php
use Psr\Http\Client\ClientInterface;
use GuzzleHttp\Client;

return [
    ClientInterface::class => static fn (): Client => new Client(['timeout' => 5.0]),
];
```

### Композиция с backend-пакетами

Этот bridge — **единственный** биндер toolkit client/config. Backend-пакеты
наподобие [`rasuvaeff/yii3-outbox-clickhouse`](https://github.com/rasuvaeff/yii3-outbox-clickhouse)
потребляют `ClickHouseClientFactory`, но никогда не биндят его, поэтому установка
обоих проходит без конфликтов (проверено против реального `yiisoft/config`
merge). Их консольные команды и params сосуществуют под стандартным рекурсивным
`params` merge.

## Безопасность

- Учётные данные подключения передаются через переменные окружения и
  `X-ClickHouse-*` headers, никогда в URI. Храните `CLICKHOUSE_PASSWORD` в вашем
  secret-store, а не в закоммиченном конфиге.
- Вся безопасность запросов (parameterized queries, identifier validation) —
  ответственность `rasuvaeff/clickhouse-toolkit` — см. его README.

## Примеры

Запускаемые, server-independent примеры лежат в [`examples/`](examples/).

## Разработка

На хосте нет PHP/Composer — всё запускается в Docker через образ `composer:2`.

```bash
make install
make build          # validate → normalize → require-checker → cs → psalm → test
make cs-fix
make mutation       # minMsi 100
make release-check
```

## Лицензия

BSD-3-Clause. См. [LICENSE.md](LICENSE.md).
