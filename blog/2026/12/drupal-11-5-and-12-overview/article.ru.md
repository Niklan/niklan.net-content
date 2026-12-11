В этом обзоре я собрал самые интересные для меня изменения в Drupal 11.5 и 12, а также руководство по обновлению с 11 на 12. Полный список обновлений вы найдёте на страницах релизов.[^drupal-11-5-release][^drupal-12-release]

::: important [Жизненный цикл версий сокращён до 8 месяцев]
Раньше каждый минорный релиз поддерживался 12 месяцев — теперь 8[^psa-2026-11-02]. Последний релиз с годичной поддержкой — 11.3; начиная с 11.4 график такой: 6 месяцев баг-фиксов, затем 2 месяца поддержки безопасности.

То есть 11.5 и 12.0, выпущенные в декабре, будут поддерживаться до августа 2027, а не до декабря, как было раньше. Значит, после выхода следующей минорной версии у вас останется 2 месяца на обновление — а не 6, как при прежней годичной поддержке.
:::

## Drupal 11.5

Drupal 11.5 выходит в паре с 12.0 и во многом готовит к нему. Здесь объявлены устаревшими модули Telephone, Settings Tray, Shortcut, Toolbar и Search, темы Olivero и Claro, а также поле «Long text with summary» (`text_with_summary`) — всё то, что исчезнет из ядра в Drupal 12. Подготовиться стоит уже сейчас: подключить контриб-версии или найти замену.

Помимо подготовки к мажорному обновлению, 11.5 приносит и самостоятельные улучшения:

- атрибут `#[HookDependsOnModule]`, который делает ООП-хуки такими же мягкими зависимостями, как процедурные;
- PHP-константы и перечисления в YAML;
- ООП-определения схемы базы данных;
- управление агрегатами библиотек;
- мгновенная обработка очередей;
- явное управление порядком загрузки библиотек;
- Design Tokens API для типизированных CSS-переменных.

### Атрибут `#[HookDependsOnModule]` для условной регистрации хуков

[Хуки][hooks] позволяют внедряться в работу стороннего кода при необходимости. В формате функций это мягкая зависимость — функция не будет вызываться, если модуля, объявляющего хук, нет или он отключён. С ООП-хуками на основе атрибута `#[Hook]` такие классы по умолчанию регистрируются в сервис-контейнере, даже если целевой модуль отключён.

Хук в виде сервиса вычисляет свои зависимости через конструктор и требует их наличия. Так зависимость от целевых модулей становится жёсткой.

Решений несколько, но все они сводятся к тому, что такие реализации усложняются на ровном месте. Приходится тем или иным способом проверять нужные зависимости, не объявляя их явно, — иначе это может привести к ненужной жёсткой зависимости или даже к циклической.

Предположим, есть модуль `foo` с хуком `hello_world` и сервисом `HelloWorldBuilder`, а также модуль `bar`, который реализует этот хук и нуждается в этом сервисе, но не имеет явной зависимости от `foo`.

::::: figure
::: figcaption
**Листинг 1** — Пример подхода с опциональной зависимостью
:::
```php
#[Hook('hello_world')]
final readonly class HelloWorld {

  public function __construct(
    protected readonly ?HelloWorldBuilder $builder = NULL,
  ) {}

  public function __invoke(): void {
    if (!$this->builder) {
      return;
    }
    // ...
  }

}
```
:::::

Если не сделать зависимость от `HelloWorldBuilder` опциональной, сборка контейнера упадёт с ошибкой автосвязывания, когда этого сервиса нет. Но если сделать её опциональной, вы раздуваете код, а при нескольких зависимостях это выглядит уже нелепо.

Новый атрибут `#[HookDependsOnModule]`[^hook-depends-on-module] решает эту проблему. Если разместить его на классе, Drupal регистрирует класс хука в контейнере, только когда указанный модуль включён:

::::: figure
::: figcaption
**Листинг 2** — Решение через `#[HookDependsOnModule]`: класс регистрируется только при включённом `foo`
:::
```php
#[Hook('hello_world')]
#[HookDependsOnModule(module: 'foo')]
final readonly class HelloWorld {

  public function __construct(
    protected readonly HelloWorldBuilder $builder,
  ) {}

  public function __invoke(): void {
    // ...
  }

}
```
:::::

Зависимость от `HelloWorldBuilder` стала обязательной, но при этом осталась мягкой: если модуль `foo` отключён, сервиса просто не будет.

Атрибут можно размещать на двух уровнях:

- **На классе** — применяется ко всем хукам в классе. Удобно, когда весь класс работает с зависимостями одного модуля;
- **На методе** — применяется к конкретному хуку. Подходит, когда разные методы класса зависят от разных модулей.

::: note [Обязательные зависимости при атрибуте на методе]
Атрибут на методе исключает из регистрации только этот метод (и все объявленные на нём хуки). Если в классе остался хотя бы один активный хук, класс всё равно попадает в контейнер, и все зависимости его конструктора должны разрешаться — даже те, что нужны только пропущенному методу. Поэтому сервисы отключённых модулей придётся объявлять опциональными (`?Service $service = NULL`) либо выносить хуки в отдельные классы с атрибутом на классе. Второй вариант предпочтительнее: обязательные зависимости остаются обязательными, а классы не смешивают зоны ответственности ([SRP](https://ru.wikipedia.org/wiki/Принцип_единственной_ответственности)).
:::

Если хук должен выполняться только тогда, когда включено несколько модулей, достаточно добавить несколько атрибутов:

::::: figure
::: figcaption
**Листинг 3** — Несколько атрибутов требуют включённости обоих модулей (AND)
:::
```php
#[Hook('hello_world')]
#[HookDependsOnModule(module: 'foo')]
#[HookDependsOnModule(module: 'baz')]
final readonly class HelloWorld {
  // ...
}
```
:::::

### `SYMFONY_DEPRECATIONS_HELPER` заменён расширением `DeprecationHandler`

Переменная окружения `SYMFONY_DEPRECATIONS_HELPER` объявлена устаревшей, а настройка обработки сообщений об устаревании переехала в параметры расширения `DeprecationHandler` в `phpunit.xml`.[^symfony-deprecations-helper-deprecated] В 11.5 старая переменная ещё работает: `disabled` выключает обработку, `ignoreFile=...` задаёт файл паттернов, остальные её опции игнорируются. Применяется она после параметров из `phpunit.xml` и потому перекрывает их. В 12.0 поддержку переменной удалили — она больше ни на что не влияет.

::::: figure
::: figcaption
**Листинг 4** — Конфигурация `DeprecationHandler` в `phpunit.xml`
:::
```xml {"header":"phpunit.xml"}
<extensions>
  <bootstrap class="Drupal\TestTools\Extension\DeprecationBridge\DeprecationHandler">
    <parameter name="enableProjectIgnores" value="true"/>
    <parameter name="projectIgnoreFile" value="core/.deprecation-ignore.txt"/>
    <parameter name="enableDebugClassLoader" value="true"/>
  </bootstrap>
</extensions>
```
:::::

Расширение принимает три параметра:

- `enableProjectIgnores` — включает фильтрацию устаревших вызовов на уровне проекта; отфильтрованные вызовы не передаются в PHPUnit для обработки;
- `projectIgnoreFile` — путь к файлу с паттернами игнорирования относительно корня Drupal (абсолютный тоже подойдёт); читается, только когда включён `enableProjectIgnores`, а отсутствие файла — исключение;
- `enableDebugClassLoader` — включает `DebugClassLoader` из Symfony, который при загрузке классов сообщает об изменениях сигнатур в наследниках и реализациях интерфейсов (новые параметры, нативные возвращаемые типы).

Все три параметра включает `core/phpunit.xml.dist`: само расширение по умолчанию их не включает, и если параметр не указан, соответствующий флаг считается выключенным. В Drupal 12 вместо Symfony-класса включается его обёртка `Drupal\TestTools\ErrorHandler\DrupalDebugClassLoader`.

Файл с паттернами игнорирования поддерживает комментарии через `#` и содержит регулярные выражения в формате `%паттерн%`, по одному на строку (подробнее — в [документации Symfony PHPUnit Bridge](https://symfony.com/doc/current/components/phpunit_bridge.html#ignoring-deprecations)):

::::: figure
::: figcaption
**Листинг 5** — Примеры паттернов в `.deprecation-ignore.txt`
:::
```text {"header":".deprecation-ignore.txt"}
# Игнорировать все устаревшие вызовы из пространства имён модуля
%Drupal\\my_module\\%

# Игнорировать конкретное сообщение об устаревшем методе
%The Drupal\\my_module\\MyService::oldMethod method is deprecated%

# Игнорировать предупреждения из сторонней библиотеки-зависимости
%org\\vendor\\SomeLibrary\\%
```
:::::

Параметры из `phpunit.xml` можно переопределить на время одного запуска без правки файла — через переменную `DRUPAL_DEPRECATION_FILTER_CONFIG` с JSON-строкой перед вызовом PHPUnit:

```bash
DRUPAL_DEPRECATION_FILTER_CONFIG='{"enableDebugClassLoader":false}' ./vendor/bin/phpunit
```

Если в окружении при этом задана `SYMFONY_DEPRECATIONS_HELPER`, в 11.5 её настройки применяются последними и перекрывают остальные источники.

### Поддержка PHP-констант и перечислений в YAML

Drupal вызывает YAML-парсер Symfony с флагом `PARSE_CONSTANT`, поэтому в YAML-файлах теперь можно ссылаться на PHP-константы и <abbr title="Enum">перечисления</abbr>. Раньше флаг не включался, и тег `!php/const` приводил к ошибке разбора — значение приходилось дублировать вручную.[^yaml-php-const-support]

::::: figure
::: figcaption
**Листинг 6** — Использование `!php/const` в YAML
:::
```yaml
parameters:
  # обычная строка
  foo: PHP_INT_MAX
  # PHP-константа
  bar: !php/const PHP_INT_MAX
```
:::::

В листинге 6 `foo` останется строкой `"PHP_INT_MAX"` — это обычный YAML-скаляр. `bar` же получит значение константы: для `PHP_INT_MAX` — целое `9223372036854775807`. Подставить можно любую константу, определённую на момент разбора, в том числе глобальную.

Для расширений, которые ещё не установлены, но уже есть в кодовой базе, есть отдельное правило. При разборе `recipe.yml` и при чтении конфигурации таких расширений Drupal на время разбора регистрирует дополнительный автозагрузчик, который подхватывает классы из `src/` этого расширения. Поэтому константы классов и перечисления оттуда подставить можно, а глобальные константы из `.module` — нет: файл не загружается, и разбор падает с ошибкой «The constant … is not defined». В других YAML-файлах, например `.libraries.yml`, такого автозагрузчика нет: разбор идёт обычным `Yaml::decode()`, и ссылка на класс из неустановленного расширения даст ту же ошибку.

Перечисления читаются тегом `!php/enum`, а `Yaml::encode()` записывает объект перечисления обратно в нотацию `!php/enum`. Форма `->value` работает только при чтении и сразу возвращает скалярное значение backed-перечисления:

::::: figure
::: figcaption
**Листинг 7** — YAML с перечислениями через `!php/enum`
:::
```yaml
# Unit enum — читается как PHP-объект перечисления
suit: !php/enum Drupal\my_module\Suit::Hearts

# Backed enum — можно извлечь сырое значение через ->value
priority_value: !php/enum Drupal\my_module\Priority::High->value
```
:::::

В [схемах конфигурации][configuration-schema] для перечислений появился одноимённый тип данных: в определении указываются `type: enum` и `enum_class`, а constraint `Enum` проверяет, что значение — элемент именно этого перечисления.

### ООП-определения схемы базы данных

Исторически структура таблиц в Drupal описывалась вложенными массивами в `hook_schema()`. Новый API вводит <abbr title="Immutable Value Objects">неизменяемые объекты-значения</abbr> из пространства имён `Drupal\Core\Database\SchemaDefinition` — замену этих массивов, не зависящую от платформы.[^database-schema-definition]

::::: figure
::: figcaption
**Листинг 8** — Старый способ: массив в `hook_schema()`
:::
```php
function system_schema(): array {
  $schema['config'] = [
    'description' => 'The base table for configuration data.',
    'fields' => [
      'collection' => [
        'type' => 'varchar_ascii',
        'length' => 255,
        'not null' => TRUE,
        'default' => '',
      ],
      'name' => [
        'type' => 'varchar_ascii',
        'length' => 255,
        'not null' => TRUE,
        'default' => '',
      ],
    ],
    'primary key' => ['collection', 'name'],
  ];
  return $schema;
}
```
:::::

::::: figure
::: figcaption
**Листинг 9** — Новый способ: объекты-значения в `hook_schema()`
:::
```php
use Drupal\Core\Database\SchemaDefinition\Column;
use Drupal\Core\Database\SchemaDefinition\PrimaryKey;
use Drupal\Core\Database\SchemaDefinition\Schema;
use Drupal\Core\Database\SchemaDefinition\SchemaDefinitionType;
use Drupal\Core\Database\SchemaDefinition\StringValue;
use Drupal\Core\Database\SchemaDefinition\Table;

function system_schema(): Schema {
  $tables[] = new Table(
    name: 'config',
    description: 'The base table for configuration data.',
    columns: [
      Column::varcharAscii(
        name: 'collection',
        length: 255,
        notNull: TRUE,
        default: new StringValue(''),
      ),
      Column::varcharAscii(
        name: 'name',
        length: 255,
        notNull: TRUE,
        default: new StringValue(''),
      ),
    ],
    primaryKey: new PrimaryKey(['collection', 'name']),
  );
  return new Schema(
    type: SchemaDefinitionType::Module,
    name: 'system',
    tables: $tables,
  );
}
```
:::::

::: note [Ошибка в примере change record]
В change record схема показана с `new Column(...)`, но у `Column` конструктор закрыт — такой код падает с ошибкой `Call to private Drupal\Core\Database\SchemaDefinition\Column::__construct()`. Столбцы создаются через фабрики: именованные вроде `Column::varcharAscii()` или универсальный `Column::create()`.[^schema-column-private-constructor]
:::

Новый API даёт ряд преимуществ по сравнению с массивами: именованные параметры позволят в будущем гибче добавлять и менять аргументы, не ломая обратную совместимость, неизменяемость исключает случайные изменения структуры, а платформонезависимые типы (`ColumnType`, `ColumnSize`) в будущем откроют поддержку специфических возможностей драйверов — например, GIN- и GIST-индексов PostgreSQL. Для создания таблиц из объектной схемы добавлен метод `Connection::schema()->createSchemaFromDefinition()`. Старый подход на основе массивов в `hook_schema()` продолжает работать.

Также добавлена поддержка вычисляемых столбцов через `Column::generated()`. Вычисляемые столбцы бывают двух видов: хранимые (`GeneratedColumnStorage::Stored` — значение вычисляется при записи и хранится на диске как обычный столбец) и виртуальные (`::Virtual` — вычисляются при каждом чтении и не занимают места). Выражение задаётся через `GeneratedColumnExpression`; поддерживаются числовые и строковые типы, кроме `serial`. Вычисляемый столбец не может иметь значение по умолчанию, ограничение `NOT NULL` и не может входить в первичный ключ. В индексы его включать можно, но PostgreSQL индексирует только хранимые столбцы (виртуальные он поддерживает с версии 18), поэтому для переносимого кода документация советует `Stored`.[^db-schema-generated-columns]

### Целевой агрегат для библиотек через `aggregate_target`

Определения библиотек получили новый ключ `aggregate_target`, позволяющий управлять тем, как файлы библиотеки объединяются при агрегировании.[^library-aggregate-target]

По умолчанию Drupal объединяет CSS и JS всех подключённых на странице библиотек в общие агрегаты. Состав этих агрегатов меняется в зависимости от набора библиотек на каждой конкретной странице, что снижает эффективность CDN и браузерного кеша. Новый ключ решает эту проблему двумя способами.

**Выделенный агрегат** (`true`) — файлы библиотеки не смешиваются с файлами других библиотек. Агрегация при этом не отключается: файлы библиотеки по-прежнему склеиваются и минифицируются, просто в агрегат попадают только они. Для CSS такой агрегат создаётся отдельно на каждую категорию (`base`, `layout`, `component`…), для JS — один на библиотеку. Подходит для крупных библиотек, подключаемых на большинстве страниц:

::::: figure
::: figcaption
**Листинг 10** — Выделенный агрегат для библиотеки
:::
```yaml
global-styling:
  aggregate_target:
    css: true
  version: VERSION
  css:
    base:
      css/global.css: {}
```
:::::

**Именованный агрегат** — несколько библиотек объявляют одно и то же имя цели, и их файлы попадают в общий агрегат (если между ними в итоговом порядке не оказывается других библиотек). Главное — URL такого агрегата зависит только от списка библиотек, а не от остального содержимого страницы. Подходит для библиотек, всегда подключаемых вместе через зависимости:

::::: figure
::: figcaption
**Листинг 11** — Общий именованный агрегат для нескольких библиотек
:::
```yaml
drupal:
  aggregate_target:
    js: 'drupal'
  version: VERSION
  js:
    misc/drupal.js: {}

drupalSettings:
  aggregate_target:
    js: 'drupal'
  version: VERSION
  js:
    misc/drupalSettingsLoader.js: {}
```
:::::

Именованный CSS-агрегат, как и выделенный, делится по категориям: файлы `base` и `component` с одним именем цели
попадут в разные агрегаты. Соседство проверяется внутри категории и определяется итоговым порядком файлов после
раскладки по зависимостям, весам и машинным именам, а не порядком в `#attached`.

Стабильный URL (`?libraries=...`) строится, только когда все файлы библиотеки попадают в одну группу. Если её файлы
оказались в разных группах — например, из-за `media: print` у части CSS-файлов или весов, поставивших между ними
файлы другой библиотеки, — агрегатор не может описать её одним параметром `libraries`, и остаются `delta` и
`include`. Когда между библиотеками с общим именем цели встаёт другая, общий агрегат не собирается, но каждая
библиотека сохраняет свой стабильный URL (если её файлы не разнесены) — запросов просто становится больше. При этом
`libraries` в URL — не признак того, что сработал ключ. У JS он появляется и без `aggregate_target`, если группа
целиком состоит из библиотек; у CSS без ключа агрегат всегда получает `delta` и `include`, а `libraries` — только
при заданном `aggregate_target`, в том числе при `true`.

Ключ действует только при включённой агрегации CSS/JS и не влияет на файлы с `preprocess: false`, внешние ресурсы и файлы с query string; `css` и `js` настраиваются независимо, поэтому цель можно объявить только для нужного типа.

### Управление порядком загрузки библиотек через `before` и `after`

Чтобы явно управлять порядком загрузки библиотек, не добавляя зависимости, в `.libraries.yml` добавили ключи `before` и `after`.[^library-before-after-ordering]

Раньше тонкую очерёдность обычно выставляли числовым `weight` у отдельных файлов — вдобавок к зависимостям и порядку объявления файлов внутри библиотеки. При большом числе одновременно загружаемых библиотек такие веса оказывались хрупкими и ломались.

::::: figure
::: figcaption
**Листинг 12** — Объявление порядка загрузки через `before` и `after`
:::
```yaml
before_main:
  js:
    before_main.js: {}
  before:
    - my_module/main

main:
  js:
    main.js: {}

after_main:
  js:
    after_main.js: {}
  after:
    - my_module/main
```
:::::

Библиотека `before_main` загрузится до `main`, а `after_main` — после. Зависимость для этого объявлять не нужно: `before` и `after` задают порядок напрямую, но библиотеки не подключают. Если такие указания противоречат зависимостям, возникает цикл, и порядок становится неопределённым. Ключи принимают список библиотек в формате `module/library`.

Они меняют порядок библиотек, а не файлов внутри библиотеки: CSS-категории (`base`, `layout`, `component`…) и JS-группа `header` по-прежнему влияют на итоговый порядок. Указание срабатывает, только если обе библиотеки уже загружаются на странице, — иначе оно молча игнорируется.

::: note [before и after не подключают библиотеки]
Обе библиотеки должны уже быть в списке загрузки — явно или через `dependencies`. Если на странице подключена лишь `my_module/main`, библиотеки `before_main` и `after_main` не загрузятся: их нужно подключать отдельно.
:::

::: note [Ключ `weight` объявлен устаревшим]
Раньше порядок файлов внутри библиотеки задавали числовым `weight`. В 11.5 этот ключ объявлен устаревшим: поддержку удалят в Drupal 13, а взамен предлагают зависимости и `before`/`after`. Отрицательные веса ядро уже игнорирует, поэтому модули, которые поднимали так свои стили выше ядра, могут получить другой порядок. Положительные веса для CSS пока учитываются, а положительный вес у JavaScript, как и раньше, приводит к исключению. Ядро убрало веса из своих библиотек.[^library-before-after-ordering]
:::

### Свойство `title` в атрибуте `#[Route]`

С [появлением маршрутов на основе атрибута][drupal-11-4-overview] `#[Route]` возникла проблема: атрибут поддерживает большинство свойств маршрута на верхнем уровне, но заголовок страницы по-прежнему приходилось вкладывать в `defaults`.

::::: figure
::: figcaption
**Листинг 13** — Старый способ: заголовок страницы в `defaults`
:::
```php
use Symfony\Component\Routing\Attribute\Route;

#[Route(
  path: '/admin/config/system/site-information',
  name: 'system.site_information_settings',
  defaults: ['_title' => 'Basic site settings'],
)]
public function overview(): array {
  // ...
}
```
:::::

Для улучшения DX был создан собственный одноимённый атрибут `Drupal\Core\Routing\Attribute\Route`, который расширяет оригинальный атрибут из Symfony и добавляет свойство `title`, задающее заголовок страницы вместо `defaults['_title']`.[^route-title-attribute]

`title` поддерживает:

- **строку** — как и `defaults['_title']`, проходит через `t()`: переводится, а аргументы и контекст можно задать через `_title_arguments` и `_title_context` в `defaults`;
- **`TranslatableMarkup`** — используется как есть, без повторного перевода; аргументы и контекст задаются в самом объекте;
- **статическое замыкание** (только с PHP 8.5: замыкания в аргументах атрибутов, то есть константных выражениях, разрешены начиная с этой версии; `static`, без `use()`) — вызывается при каждом запросе, аргументы резолвятся как у `_title_callback`, но без доступа к контейнеру: если заголовок зависит от сервисов, оставляйте `_title_callback`.

::: note [`\Stringable` в сигнатуре `title`]
Тип `string|\Stringable|\Closure` в конструкторе атрибута не означает, что заголовком может быть любой объект, реализующий `__toString()`. Для статического заголовка `TitleResolver` распознаёт только `TranslatableMarkup` и его наследников (например, `PluralTranslatableMarkup`) — такой объект используется как есть. Остальные `\Stringable`, скажем `FormattableMarkup`, доходят до резолва заголовка и падают с `InvalidArgumentException`: `$string ("…") must be a string`.[^route-title-stringable] Из замыкания или `_title_callback`, наоборот, можно вернуть любой `\Stringable` — он используется как есть.
:::

::::: figure
::: figcaption
**Листинг 14** — Новый способ: свойство `title` на верхнем уровне
:::
```php
use Drupal\Core\Routing\Attribute\Route;
use Drupal\Core\StringTranslation\TranslatableMarkup;

#[Route(
  path: '/admin/config/system/site-information',
  name: 'system.site_information_settings',
  title: new TranslatableMarkup('Basic site settings'),
)]
public function overview(): array {
  // ...
}
```
:::::

::::: figure
::: figcaption
**Листинг 15** — Заголовок через статическое замыкание
:::
```php
use Drupal\block_content\BlockContentTypeInterface;
use Drupal\Core\Routing\Attribute\Route;
use Drupal\Core\StringTranslation\TranslatableMarkup;

#[Route(
  path: '/block/add/{block_content_type}',
  name: 'block_content.add_form',
  title: static function (BlockContentTypeInterface $block_content_type) {
    return new TranslatableMarkup('Add %type content block', [
      '%type' => $block_content_type->label(),
    ]);
  },
)]
public function addForm(BlockContentTypeInterface $block_content_type): array {
  // ...
}
```
:::::

### Мгновенная обработка очередей через `InstantQueueRunner`

По умолчанию [очереди][queue-api] обрабатываются только во время крона. Для чувствительных ко времени асинхронных операций (например, отправки уведомлений) это означает задержку. Чтобы сократить её, добавлен новый сервис `Drupal\Core\Queue\InstantQueueRunnerInterface`.[^instant-queue-runner]

Он обрабатывает элементы явно зарегистрированных очередей в конце запроса — в `DrupalKernel::terminate()`, после отправки ответа браузеру, после обработчиков события `kernel.terminate`, но до завершения PHP-процесса. На время ответа это не влияет: браузер получает страницу, а сервер в это время обрабатывает очередь.

Чтобы сервис знал, какие очереди обрабатывать, используется `::registerQueue()`: он регистрирует конкретную очередь для обработки в текущем запросе. Без него ничего не происходит: сервис не обходит очереди автоматически. Чтобы обработать несколько очередей, каждую регистрируют отдельно — они обрабатываются независимо.

При этом каждый вызов `::registerQueue()` увеличивает внутренний счётчик для указанной очереди. При завершении запроса сервис попытается обработать до `min(maximumItems, счётчик)` элементов на каждую очередь — лимит не общий. Например, четыре вызова для `send_email` и четыре для `send_sms` при `maximumItems: 5` дадут до восьми обработанных элементов; если готовых элементов меньше или воркер приостанавливает очередь (`SuspendQueueException`), будет обработано меньше. Типичный паттерн — вызывать `::registerQueue()` по разу на каждый созданный элемент. Тогда, если в рамках одного запроса метод вызван трижды, сервис постарается обработать три элемента; если десять раз — не более `maximumItems`:

::::: figure
::: figcaption
**Листинг 16** — Регистрация очереди для мгновенной обработки
:::
```php
use Drupal\Core\Queue\InstantQueueRunnerInterface;
use Drupal\Core\Queue\QueueFactory;

final readonly class MyService {

  public function __construct(
    private QueueFactory $queueFactory,
    private InstantQueueRunnerInterface $instantQueueRunner,
  ) {}

  public function doSomething(string $data): void {
    // Создаём элемент очереди и регистрируем очередь — один вызов на элемент.
    $this->queueFactory->get('my_module_queue')->createItem($data);
    $this->instantQueueRunner->registerQueue('my_module_queue');
  }

}
```
:::::

Очередь должна быть очередью [QueueWorker API][queue-worker]: сервис создаёт воркер по имени очереди, и без плагина `#[QueueWorker(id: 'my_module_queue')]` обработка упадёт с `PluginException`.

По умолчанию `maximumItems` равен 5. Лимит настраивается через `services.yml`:

::::: figure
::: figcaption
**Листинг 17** — Настройка лимита элементов
:::
```yaml
parameters:
  instant_queue.config:
    maximumItems: 10
```
:::::

::: note [Без гарантий на конкретные элементы]
Сервис не гарантирует, что будут обработаны именно те элементы, которые созданы в текущем запросе: другой воркер или крон мог их забрать раньше. Порядок выдачи элементов зависит от реализации очереди — стандартная реализация работает по [FIFO](https://ru.wikipedia.org/wiki/FIFO), кастомные реализации могут вести себя иначе. Механизм лишь повышает вероятность быстрой обработки — используйте его там, где задержка нежелательна, но не критична.
:::

::: warning [Нагрузка на пул php-fpm]
При использовании php-fpm процесс остаётся занятым до завершения всех обработчиков `kernel.terminate`, включая обработку очереди. Если обработчики медленные, процессы пула блокируются на это время — при высокой нагрузке пул может быть исчерпан. Крон из CLI и `drush queue:run` выполняются в отдельных процессах и пул не занимают. Automated Cron и веб-крон работают в том же процессе, что и запрос.
:::

### Design Tokens API — типизированные CSS-переменные

Темы давно используют CSS custom properties, но до сих пор это были просто строки в CSS-файлах: без типов, без стандарта объявления, без способа переопределить значение программно или привязать его к конкретному CSS-контексту.

Чтобы устранить эти ограничения, Design Tokens API вводит структуру.[^design-tokens-api] Токен — именованное значение с типом и иерархическим путём: `font_size.base` с типом `dimension` и значением `16px`. Путь становится именем CSS-переменной, когда токен описан конфигурационной сущностью: `font_size.base` → `--font-size-base` (см. ниже).

Структура не произвольная: API следует стандарту [W3C Design Token Community Group (DTCG)](https://www.designtokens.org/) — тому же формату, который используют Figma, Style Dictionary и другие инструменты дизайн-систем.

::: warning [API экспериментальный]
В ядре API помечен `@internal` и экспериментальный: контракт может меняться до стабилизации, для продакшена ядро его не рекомендует.
:::

#### Объявление токенов

Модули и темы объявляют токены в файле `<name>.tokens.yml`. Формат соответствует стандарту W3C DTCG: вложенные группы, ключ `$value` у токена, `$type` — у токена или группы, опциональный `$description`:

::::: figure
::: figcaption
**Листинг 18** — Объявление токенов размеров в `my_theme.tokens.yml`
:::
```json  {"header":"*.tokens.yml"}
{
  "font_size": {
    "base": {
      "$type": "dimension",
      "$value": { "value": 16, "unit": "px" }
    },
    "lg": {
      "$type": "dimension",
      "$value": { "value": 24, "unit": "px" }
    }
  }
}
```
:::::

Содержимое файла записано в JSON — для `.tokens.yml` это корректно.[^tokens-json-yaml]

Несколько ключевых моментов:

- **Группы** — любой ключ без `$value` является группой. Вложение может быть произвольной глубины.
- **Путь** — формируется объединением имён групп и самого токена через точку: `font_size.base`, `font_size.lg`.
- **CSS-переменная** — из пути строится имя переменной: точки, подчёркивания и пробелы заменяются дефисами, добавляется `--`. Итог: `--font-size-base`, `--font-size-lg`. Имя берётся из `path` сущности `design_token` (см. ниже), а не из файла токенов: сам `.tokens.yml` CSS не генерирует.
- **Ссылки** — DTCG-синтаксис `"{group.token}"` пока не поддерживается: ядро не подставляет значение другого токена.

Ядро поставляет пять встроенных типов значений, для которых реализована CSS-генерация: `dimension` (число + единица; встроены только `px` и `rem`; другие единицы — только через собственный enum, реализующий `DimensionUnitInterface`, а из конфигурации строкой их не задать), `fontFamily` (шрифтовой стек), `fontWeight` (числовой вес или псевдоним вроде `"bold"`), `number` (число без единицы — для `line-height` и подобных), `typography` (составной: семейство, размер, вес, межбуквенный интервал и высота строки в одном токене; в CSS выводится сокращением `font` — `700 42px/1.2 Roboto`, поэтому `letterSpacing` в CSS не попадает).

Цветовые токены (`"$type": "color"`) тоже можно объявить для совместимости с DTCG, но встроенного плагина для CSS-генерации цветов пока нет: такие токены ядро пропускает.

#### Переопределения и CSS-контексты

Базовые значения из `.tokens.yml` служат определениями для инструментов и документации. Для реального вывода CSS используется конфигурационная сущность `design_token`. Главная возможность — **scopes**: один токен может иметь разные значения для разных CSS-селекторов.

::::: figure
::: figcaption
**Листинг 19** — Конфигурационная сущность с глобальным значением и переопределением
:::
```yaml
id: my_theme_font_size_base
path: font_size.base
type: dimension
scopes:
  ':root':
    value: 16
    unit: px
  '%compact-layout':
    value: 14
    unit: px
```
:::::

В экспортированной конфигурации точка в селекторе заменяется на `%`, чтобы ключ конфига не содержал точку. При создании сущности через API можно передавать обычный селектор `.compact-layout` — `preSave()` преобразует его сам.

Из набора таких сущностей статический метод `\Drupal\Core\Theme\Entity\DesignToken::toCss([$token1, $token2])` собирает готовый CSS, сгруппированный по селекторам. Ядро само его никуда не подставляет — строку нужно вывести из библиотеки темы:

::::: figure
::: figcaption
**Листинг 20** — CSS, сгенерированный из конфигурационных сущностей
:::
```css
:root{--font-size-base:16px;}.compact-layout{--font-size-base:14px;}
```
:::::

Scopes — это произвольные CSS-селекторы: `:root`, `.card`, `.dark-mode`, `[data-theme="contrast"]`. Сущности `design_token` отдаются через REST и JSON:API (тип ресурса `design_token--design_token`) — при включённом ресурсе и разрешении `administer design tokens`.

#### Собственные типы токенов

Новые типы значений регистрируются как плагины с атрибутом `#[DesignTokenValue]`. Плагин реализует `toCss()` — метод, возвращающий строку для подстановки в CSS-переменную:

::::: figure
::: figcaption
**Листинг 21** — Плагин для типа `color`
:::
```php
use Drupal\Core\StringTranslation\TranslatableMarkup;
use Drupal\Core\Theme\DesignToken\Attribute\DesignTokenValue;
use Drupal\Core\Theme\DesignToken\DesignTokenValuePluginBase;

#[DesignTokenValue(
  id: 'color',
  label: new TranslatableMarkup('Color'),
)]
final class Color extends DesignTokenValuePluginBase {

  public function toCss(): string {
    return (string) ($this->configuration['value'] ?? '');
  }

}
```
:::::

Файл плагина размещается в `src/Plugin/DesignTokenValue/` модуля или темы.

### Атрибут `#[ShareEnvironment]` для ускорения Kernel-тестов

Kernel-тесты по умолчанию собирают тестовое окружение заново для каждого метода: разворачивают схему БД, поднимают контейнер, готовят временный каталог сайта. При большом количестве методов в классе это существенно замедляет прогон. Атрибут `#[ShareEnvironment]` (`Drupal\TestTools\Attribute\ShareEnvironment`) позволяет построить окружение один раз на класс — но между методами разделяется только состояние БД. Каждый метод по-прежнему идёт в отдельном процессе со своим каталогом сайта: свойства из `::setUpEnvironment()` не сохраняются, а записанные там файлы к следующему методу исчезают, поэтому общие данные нужно перечитывать из БД.[^share-environment-kernel-tests]

При использовании атрибута инициализацию схемы БД и конфигурации нужно перенести из `::setUp()` в новый метод `::setUpEnvironment()`, который вызывается один раз для всего класса. При этом сам `::setUp()` остаётся для подготовки, необходимой перед каждым отдельным тестом.

::: warning [Ограничения общего окружения]
Состав модулей фиксируется на весь класс: `::enableModules()` и `::disableModules()` в общем режиме бросают `\LogicException`, в том числе из `::setUpEnvironment()`. Менять веса модулей и профиль установки в `::setUpEnvironment()` тоже нельзя: сразу после его выполнения Drupal сверяет `core.extension` и бросает `\LogicException`. Задавайте их в `::setUp()` — изменения весов и профиля из тестового метода не проверяются, а `::bootKernel()` перед следующим методом всё равно перезапишет `core.extension` из `static::$modules` — с весом 0 и без профиля.

Схему таблиц общего окружения менять нельзя: конфигурация и key-value, которые их описывают, останутся, и следующие методы увидят рассогласованное состояние. Удаление такой таблицы проверка заметит и завалит тест. Создать таблицу можно, но удалить её нужно в `::resetEnvironment()` — иначе тест упадёт из-за забытой таблицы. Метод `::setUpEnvironment()` должен быть детерминированным: он выполняется один раз, и его результат используют все методы класса.
:::

::::: figure
::: figcaption
**Листинг 22** — пример Kernel-теста с `#[ShareEnvironment]`
:::
```php
use Drupal\Core\Entity\EntityStorageInterface;
use Drupal\Core\Entity\EntityTypeManagerInterface;
use Drupal\KernelTests\KernelTestBase;
use Drupal\TestTools\Attribute\ShareEnvironment;
use PHPUnit\Framework\Attributes\RunTestsInSeparateProcesses;

#[RunTestsInSeparateProcesses]
#[ShareEnvironment]
final class MyKernelTest extends KernelTestBase {

  protected static $modules = ['node'];
  protected EntityStorageInterface $nodeStorage;

  protected function setUpEnvironment(): void {
    parent::setUpEnvironment();
    $this->installEntitySchema('node');
    $this->installConfig(['node']);
    $this->container->get(EntityTypeManagerInterface::class)
      ->getStorage('node_type')
      ->create(['type' => 'page', 'name' => 'Page'])
      ->save();
  }

  protected function setUp(): void {
    parent::setUp();
    $this->nodeStorage = $this->container->get(EntityTypeManagerInterface::class)->getStorage('node');
  }

  public function testNodeIsSaved(): void {
    $node = $this->nodeStorage->create(['type' => 'page', 'title' => 'Test']);
    $this->assertSame(\SAVED_NEW, $node->save());
    $this->assertNotNull($this->nodeStorage->load($node->id()));
  }

}
```
:::::

::: note [Атрибут не наследуется]
`ShareEnvironment` действует только на тот класс, где объявлен: в дочернем классе его нужно указать заново. Без атрибута каждый метод, как и раньше, получает своё окружение.

`#[ShareEnvironment(FALSE)]` — отказ от общего окружения: каждому методу класса нужен свой чистый набор. Сейчас это то же самое, что не указывать атрибут, но в Drupal 13 общий режим планируют сделать поведением по умолчанию — тогда `FALSE` будет его отключать.
:::

Если вы ранее писали приёмочные тесты, например с использованием [Drupal Test Traits](https://git.drupalcode.org/project/dtt), то подводные камни вам уже известны. Если же вы не уходили за пределы базового набора тестирования Drupal, вам стоит иметь в виду, что повторное использование окружения потребует немного изменить подход к тестированию: нужно всегда держать в уме, что состояние или данные соседних тестовых методов окажутся в текущем тестовом сценарии.

Например, если раньше у вас было два метода — один создавал сущность и проверял корректное сохранение (как в примере выше), а второй делал другие тесты, но впоследствии вызывал подсчёт сущностей в БД, — то он как раз может упасть, если метод на проверку сохранения вызовется раньше него: сущность останется в базе. И если вы раньше ожидали 10 сущностей, которые сами и создали, то тут уже может оказаться 11.

В связи с чем вам либо нужно следить за очисткой мусора в тестах типа проверки сохранения, либо учитывать, что соседние методы могут захламлять окружение.

Для очистки мусора добавлен новый метод `::resetEnvironment()`. Он вызывается после каждого тестового метода — в `::tearDown()`.

::::: figure
::: figcaption
**Листинг 23** — пример очистки окружения после тест-метода (продолжение листинга 22)
:::
```php
protected function resetEnvironment(): void {
  $this->nodeStorage->delete($this->nodeStorage->loadMultiple());
  parent::resetEnvironment();
}
```
:::::

Сейчас `::resetEnvironment()` сразу выходит, если окружение общее, поэтому `parent::resetEnvironment()` можно не вызывать. Без атрибута та же реализация удаляет все таблицы с префиксом теста — если `#[ShareEnvironment]` убрать или добавить `#[ShareEnvironment(FALSE)]`, родительский вызов понадобится. Поэтому смотрите сами, нужен он или нет; для консистентности я бы оставил его в самом конце: метод в ядре могут поменять.

### Дополнительные улучшения и изменения

#### API и разработка

- Для генерации одноразовых ссылок входа через CLI добавлена консольная команда `user:login` (псевдоним `uli`). Принимает аргумент `path` (страница назначения после успешной авторизации) и параметры `--name`, `--uid`, `--mail`; при отсутствии параметров использует `uid=1`.[^user-login-cli-command]
- Классы, реализующие `FormInterface` из пространства имён `Form` модуля, теперь могут объявлять маршрут через атрибут `#[Route]` вместо YAML-конфигурации.[^php-attributes-form-route-discovery]
- Чтобы устранить ошибки `Permission denied` при перестройке кеша и ускорить сканирование в модулях с большим числом вложенных файлов, обнаружение хуков теперь учитывает настройку `file_scan_ignore_directories`. Директории вроде `node_modules` пропускаются при поиске legacy-хуков.[^hook-discovery-ignore-directories]
- PHPStan и IDE теперь корректно выводят возвращаемый тип `T` вместо `object` при передаче аргумента типа `class-string<T>` в `\Drupal::classResolver()` и `ClassResolverInterface::getInstanceFromDefinition()`.[^class-resolver-return-typehint]
- Чтобы отклонять невалидные параметры на уровне маршрутизации до вызова `::convert()` и ускорять ответ 404 без лишней загрузки сущностей, добавлен интерфейс `ParamConverterRequirementsInterface`. Конвертеры параметров, реализующие его, могут задавать regex-требование к маршруту через метод `::getRouteRequirement()`; `ParamConverterManager` автоматически применяет их при построении маршрутов.[^param-converter-route-requirement]
- В `Upsert` появился `UpsertUpdateExpression`: раньше, если строка уже существовала, она обновлялась теми же значениями, что и при вставке; теперь для столбца можно задать SQL-выражение — например, инкрементировать счётчик: `new UpsertUpdateExpression('{cachetags}.[invalidations] + 1')`.[^upsert-update-expression]
- В рамках подготовки к PHP 8.6, где `spl_object_hash()` объявлена устаревшей, внутренние вызовы заменены на `spl_object_id()`.[^spl-object-hash-replaced]
- Игнорирование возвращаемого значения `CacheableMetadata::merge()` — распространённая ошибка, которая нарушает кеширование: метод не изменяет объект, а возвращает новый. Чтобы IDE и статические анализаторы предупреждали об этом, метод помечен атрибутом `#[NoDiscard]`.[^cacheable-metadata-no-discard]
- Поведение `TRUNCATE` на PostgreSQL приведено в соответствие с MySQL и SQLite: теперь запросы всегда выполняются как `TRUNCATE`, в том числе внутри транзакций. Ранее при активной транзакции `Truncate::__toString()` подменял запрос на `DELETE FROM` — это была избыточная мера предосторожности, так как PostgreSQL поддерживает `TRUNCATE` внутри транзакций.[^pgsql-truncate-in-transaction]
- Приведение `::text` к полям с операторами `LIKE` и регулярных выражений теперь добавляется при компиляции условия через механизм `field_suffix`, а не через `preg_replace()` по каждому запросу. Из-за этого автоматическое приведение в сырых SQL-строках объявлено устаревшим: для Query Builder API ничего менять не нужно, а в сырых запросах следует использовать `$connection->getConditionFieldSuffix('LIKE')`.[^pgsql-like-cast-deprecated]
- `RouteSubscriberBase` теперь умеет определять новые маршруты через метод `::buildRoutes()` — это заменяет использование `route_callbacks` в `*.routing.yml`. При этом `::alterRoutes()` больше не абстрактный: подклассы могут его не реализовывать.[^route-subscriber-build-routes]
- `UpdateRegistry` теперь кеширует обнаруженные расширения, что сокращает число повторных сканирований. Для этого конструктор получил новый опциональный параметр `MemoryCacheInterface|string|null $memoryCache = NULL` на шестой позиции (перед `$updateType`). Прямые вызовы конструктора с позиционными аргументами нужно обновить.[^update-registry-memory-cache]
- Для централизованного извлечения загруженных файлов из запросов добавлен сервис `Drupal\Core\File\UploadedFilesExtractor`. Прямые вызовы `$request->files->get()`, разбросанные по нескольким местам ядра, заменены на его использование.[^uploaded-files-extractor]
- У функции, возвращаемой `Drupal.debounce()`, появился метод `cancel()`: он позволяет отменить отложенный вызов до его срабатывания. Это полезно, когда элемент удаляется со страницы раньше, чем истекает задержка.[^debounce-cancel]
- В `#value_callback` элементов формы теперь, помимо статических методов и массивов, поддерживается нотация сервиса (`my.service:method`), а невалидный callback выбрасывает исключение вместо того, чтобы молча игнорироваться. Резолвится он через `CallableResolver::getCallableFromDefinition()` — аналогично `#process`, `#after_build` и `#submit`.[^value-callback-callable-resolver]
- Чтобы загрузить конфигурационную сущность без контекстных переопределений (переводы, per-domain и пр.) — именно такую загрузку требует изменение и сохранение конфигурации, чтобы не затереть данные перевода, — у `ConfigEntityBase` появились два статических вспомогательных метода: `::loadOverrideFree()` и `::loadMultipleOverrideFree()`. Теперь вместо явного обращения к хранилищу достаточно вызвать `Role::loadOverrideFree($id)`.[^config-entity-load-override-free]
- Чтобы получить упорядоченный список расширений, которые будут установлены (с учётом зависимостей), без запуска самой установки, в интерфейсы `ModuleInstallerInterface` и `ThemeInstallerInterface` добавлены методы `::getModulesToInstall()` и `::getThemesToInstall()`.[^installer-get-modules-themes]
- Добавлен `TasksInterface` — ООП-замена хуков `hook_install_tasks()` и `hook_install_tasks_alter()` для профилей установки (оба хука объявлены устаревшими). Реализация помещается в `Drupal\имя_профиля\Install\Tasks` и должна предоставить методы `::getTasks()` и `::alter()`. При наличии ООП-версии процедурный вариант не вызывается — это позволяет сохранить старый код для обратной совместимости с более ранними версиями Drupal.[^tasks-interface-profile]
- Трейт `DeprecatedServicePropertyTrait` теперь принимает для каждого свойства-сервиса массив с `service_id`, `deprecation_version`, `removed_version` и опциональным `change_record` вместо строки с ID сервиса — так контриб-модули задают собственные сроки устаревания и удаления. Передача сервиса строкой устарела и будет удалена в Drupal 13.[^deprecated-service-property-trait-versions]

#### Производительность и кеширование

- Чтобы снизить накладные расходы при массовых операциях записи в кеш, `ChainedFastBackend` больше не инвалидирует весь быстрый бэкенд (APCu) при добавлении нового элемента. Инвалидация теперь выполняется только при обновлении уже существующего элемента.[^chained-fast-backend-no-invalidate-on-miss]
- При загрузке сущностей с несколькими множественными полями база данных теперь возвращает меньше данных при одновременной выборке нескольких таблиц полей.[^load-multiple-cardinality-smaller-result]
- Чтобы устранить заметное замедление первого запроса к только что установленному сайту, вызванное построением Twig-шаблонов и других компонентов в момент первого обращения, на последнем шаге установщика теперь выполняется прогрев кеша.[^prewarm-caches-installer]
- Чтобы при повторном запросе несуществующего ID не обращаться к базе данных, неудачные попытки загрузки сущностей теперь кешируются статически. Особенно полезно для конфигурационных сущностей, которые существуют не для каждого бандла — например, настройки перевода содержимого.[^static-cache-not-loaded-entities]
- Разбор YAML-определений для `*.links.task.yml`, `*.links.action.yml` и `*.links.menu.yml` теперь откладывается до момента фактического обращения и кешируется эффективнее: обнаружение переведено на `YamlCacheCollectorDiscovery`, заменивший `FileCache`.[^yaml-cache-collector-discovery-tasks]
- Устранена утечка памяти при пересборке контейнера: старый контейнер теперь освобождается всегда, а не только в установщике.[^container-rebuild-memory-free]
- Приоритет обработчика `ParamConversionEnhancer::onException()` повышен с 75 до 250: `ParamNotConvertedException` теперь превращается в `NotFoundHttpException` до остальных подписчиков исключений, поэтому быстрая 404-страница (`Fast404ExceptionHtmlSubscriber`) снова срабатывает, например для несуществующих стилей изображений. Подписчикам исключений с приоритетом от 75 до 250, ожидающим `ParamNotConvertedException`, следует проверять `NotFoundHttpException` и `$exception->getPrevious()`.[^param-conversion-enhancer-priority]
- `RouteProvider` больше не кеширует поиск маршрутов для запросов с query-параметрами: он не ищет готовый результат в кеше и не сохраняет новый. Результаты без совпадений (404) тоже больше не попадают в кеш. Раньше кеш разрастался до тысяч записей с низким процентом попаданий, которые часто инвалидировались по тегу `route_match`, например при изменении алиасов. Переопределив защищённый метод `::useRouteCache()`, подкласс может отключить кеширование полностью или включить его для нужных query-параметров.[^route-cache-query-strings]
- Ускорен поиск URL-алиасов внутри рабочего пространства: выборка идёт из `path_alias_revision` с join по идентификатору и отбором ревизии в `WHERE`, вместо чтения всей таблицы `path_alias`. На PostgreSQL и SQLite поиск стал быстрее на 20–50%.[^workspace-alias-lookup-performance]

#### Устаревшая функциональность и изменения в обратной совместимости

- Модуль **Telephone** объявлен устаревшим и будет удалён в Drupal 12.[^telephone-module-deprecated]
- Модуль **Settings Tray** объявлен устаревшим и будет удалён в Drupal 12.[^settings-tray-deprecated]
- Модуль **Shortcut** объявлен устаревшим и будет удалён в Drupal 12.[^shortcut-module-deprecated]
- Модуль **Toolbar** объявлен устаревшим и будет удалён в Drupal 12. Рекомендуется перейти на модуль Navigation, который является его современной заменой.[^toolbar-module-deprecated]
- Модуль **Search** объявлен устаревшим и будет удалён в Drupal 12.[^search-module-deprecated]
- Тема **Olivero** объявлена устаревшей и будет удалена в Drupal 12. Чтобы сохранить функциональность, перейдите на контрибную версию темы.[^olivero-theme-deprecated]
- Тема **Claro** объявлена устаревшей и будет удалена в Drupal 12. Рекомендуется перейти на тему Default Admin, которая является её современной заменой.[^claro-theme-deprecated]
- Класс `\Drupal\navigation\Plugin\Block\NavigationShortcutsBlock` объявлен устаревшим; вместо него используется `\Drupal\shortcut\Plugin\Block\ShortcutNavigationBlock`. Блок `NavigationShortcutsBlock` перемещён из модуля Navigation в модуль Shortcut.[^navigation-shortcuts-block-deprecated]
- Вместо специфичных для установщика реализаций списков расширений — `InstallerModuleExtensionList`, `InstallerThemeExtensionList` и трейта `ExtensionListTrait` из пространства имён `Drupal\Core\Installer\` — следует использовать `ModuleExtensionList` и `ThemeExtensionList` напрямую: эти реализации объявлены устаревшими. Специальные обёртки для установщика больше не нужны, потому что базовый класс `ExtensionList` теперь сохраняет пути, добавленные через `::setPathname()`, при вызове `::reset()`.[^installer-extension-list-deprecated]
- Для реализации `hook_form_system_theme_settings_alter()` перейдите на ООП-версию хука (доступна с [Drupal 11.3][drupal-11-3-overview]): файл `theme-settings.php` как место для этого объявлен устаревшим.[^theme-settings-php-deprecated]
- Плагины и функциональность поля «Long text with summary» (`text_with_summary`) выделены в отдельный одноимённый модуль ядра и объявлены устаревшими: классы перемещены в пространство имён `Drupal\text_with_summary\`. В Drupal 12 модуль будет удалён из ядра и перенесён в контриб.[^text-with-summary-deprecated]
- Плагин поиска пользователей перемещён из модуля User в отдельный подмодуль (Search User) модуля Search. Сайтам, использующим поиск по пользователям, нужно включить подмодуль .[^search-user-plugin-moved]
- Объявлены устаревшими функции модуля Locale. `locale_system_set_config_langcodes()` → `LocaleConfigManager::updateDefaultConfigLangcodes()`. Обработчики `locale_form_language_admin_add_form_alter_submit()` и `locale_form_language_admin_edit_form_alter_submit()` перенесены в класс `LocaleFormHooks`. Для `locale_system_update()` и `locale_system_remove()` замен нет.[^locale-submit-callbacks-deprecated]
- Объявлены устаревшими ещё несколько функций модуля Locale: `locale_string_is_safe()` → `LocaleXss::stringIsSafe()`, `locale_translatable_language_list()` → `LocaleLanguages`, `locale_js_translate()` → `LocaleJs`, `locale_is_translatable()` → `Language::isTranslatable()`. Функции `locale_translation_language_table()` и `locale_translation_use_remote_source()` устарели без замены.[^locale-functions-deprecated]
- Объявлена устаревшей ещё одна группа underscore-функций модуля Locale: `_locale_refresh_translations()` → `LocaleJs::refreshTranslations()`, `_locale_invalidate_js()` → `LocaleJs::invalidate()`, `_locale_parse_js_file()` → `LocaleJs::parseJsFile()` — internal, `_locale_rebuild_js()` → `LocaleJs::rebuild()` — internal. Функции `_locale_refresh_configuration()` и `_locale_strip_quotes()` устарели без замены.[^locale-underscore-functions-deprecated]
- Функция `locale_get_plural()` объявлена устаревшей. Вместо неё в `TranslationInterface` добавлен метод `::selectPluralForm($count, $langcode)` — он возвращает индекс формы множественного числа для заданного языка. Ранее функция была частью внутреннего механизма модуля locale; теперь логика перенесена в `TranslationManager`.[^locale-get-plural-deprecated]
- Глобальные константы модуля `locale` объявлены устаревшими: `LOCALE_NOT_CUSTOMIZED`, `LOCALE_CUSTOMIZED`, `LOCALE_TRANSLATION_USE_SOURCE_LOCAL`, `LOCALE_TRANSLATION_USE_SOURCE_REMOTE_AND_LOCAL` и ряд JS-констант. Для констант перевода замена — `TranslationStatus` и `SourceType` enum; класс `LocaleTranslationSource` получил вспомогательные методы `::getType()`, `::getFile()`, `::isUpdateAvailable()`.[^locale-constants-deprecated]
- Методы класса `\Drupal\Core\Htmx\Htmx`, связанные с атрибутами и заголовками, объявлены устаревшими — HTMX v4 убрал их из своего API.[^htmx-methods-deprecated]
- Файл `module.inc` и его функции объявлены устаревшими: `module_set_weight()` → `ModuleWeight::set()`, `module_config_sort()` → `ModuleWeight::sort()`.[^module-inc-deprecated]
- Функции `drupal_static()` и `drupal_static_reset()` объявлены устаревшими — их удалят в Drupal 13. Вместо них используйте кеш `\Drupal::cache('memory')`: `::get()` и `::set()` для чтения и записи значения, `::delete()` для сброса.[^drupal-static-deprecated]
- Методы `::pdoToFetchAs()`, `::clientFetchColumn()`, `::clientFetchObject()`, `::clientQueryString()` и свойство `$fetchModeLiterals` трейта `PdoTrait` объявлены устаревшими.[^pdo-trait-deprecated]
- Базовая реализация `Insert::execute()` объявлена устаревшей — все драйверы ядра переопределяли её, оставляя базовый код непротестированным. В Drupal 12 метод станет абстрактным; авторам кастомных драйверов баз данных нужно добавить собственную реализацию.[^insert-execute-deprecated]
- [Сервисы блокировки][drupal-lock] больше не объявляются ленивыми — соответствующие записи `lazy: true` убраны из `core.services.yml`. Вместе с этим удалены сгенерированные proxy-классы `\Drupal\Core\ProxyClass\Lock\DatabaseLockBackend` и `\Drupal\Core\ProxyClass\Lock\PersistentDatabaseLockBackend`.[^lock-proxy-classes-removed]
- Метод `Truncate::execute()` теперь возвращает `void` вместо `int|null` — класс реализует интерфейс `QueryExecutionVoidInterface`. Код, полагающийся на возвращаемое значение `Truncate::execute()`, нужно обновить.[^truncate-query-execution-void]
- Класс `\Drupal\Core\Config\FileStorageFactory` объявлен устаревшим: его единственный метод `::getSync()` заменён сервисом `config.storage.sync`.[^file-storage-factory-deprecated]
- Статический метод `FileStorageFactory::getSync()` заменён нестатическим `::get()`. Модулям, использующим фабрику в сервисах, нужно обновить ключ `factory`: было `Drupal\Core\Config\FileStorageFactory::getSync`, стало `['@config.file_storage_factory', 'get']`. Заодно конфиг-хранилище файловой синхронизации переведено с `FileCache` на `YamlCacheCollector` — разбор YAML теперь откладывается до первого обращения и кешируется эффективнее.[^file-storage-factory-getsync-replaced]
- Функции модуля Options `options_allowed_values()` и `_options_values_in_use()` объявлены устаревшими. Вместо `options_allowed_values()` используйте сервис `OptionsAllowedValuesInterface::getAllowedValues()`.[^options-allowed-values-deprecated]
- Удалена функция `resetForm()` из внутренней библиотеки `core/jquery.form` — она содержала потенциальную уязвимость XSS. Библиотека является internal и не предназначена для использования в сторонних модулях и темах. Замены нет — если зависимость всё же есть, придётся искать альтернативу самостоятельно.[^jquery-form-reset-removed]
- Неявный коммит транзакций при деструкции объекта `Transaction` объявлен устаревшим — весь код ядра переведён на явный `Transaction::commitOrRelease()`. Вместе с этим объявлены устаревшими: `Connection::commitAll()`, `Database::commitAllOnShutdown()`, `TransactionManagerBase::commitAll()`, а для драйвера PostgreSQL — `Connection::addSavepoint()`, `::releaseSavepoint()` и `::rollbackSavepoint()`.[^transaction-explicit-commit]
- Настройка `update_fetch_with_http_fallback` в `settings.php` объявлена устаревшей. Она позволяла откатываться на HTTP при неудачных HTTPS-запросах к updates.drupal.org — это открывало путь для атак типа «[человек посередине](https://ru.wikipedia.org/wiki/Атака_посредника)». В Drupal 12 настройка будет удалена.[^update-fetch-http-fallback-deprecated]
- Расширение `.theme` объявлено устаревшим: все хуки должны быть перенесены в ООП-классы с поддержкой автосвязывания, а вспомогательные функции — в утилитарные классы или методы класса хука. Если расширение поддерживает несколько версий ядра одновременно, предупреждения об устаревании подавляет атрибут `ExtensionFileIsConverted`, размещённый на функции в `.theme`-файле.[^theme-file-extension-deprecated]
- Процедурные функции `user_login_finalize()` и `user_logout()` объявлены устаревшими. Их заменяют сервисы с выделенными интерфейсами: `LoginFinalizerInterface` (`user.login_finalizer`) и `LogoutFinalizerInterface` (`user.logout_finalizer`).[^user-login-logout-deprecated]
- Процедурные функции модуля `update` объявлены устаревшими: `update_get_available()`, `update_create_fetch_task()`, `update_refresh()`, `update_fetch_data()`, `update_fetch_data_finished()`, `update_storage_clear()`, `_update_message_text()`, `_update_no_data()`, `_update_project_status_sort()`. Их функциональность перенесена в сервисы `update.manager` и `update.processor`.[^update-module-functions-deprecated]
- Функции из `update.compare.inc` объявлены устаревшими: `update_process_project_info()`, `update_calculate_project_data()`, `update_calculate_project_update_status()`. Их функциональность перенесена в сервис `UpdateCalculator` и метод `UpdateManagerInterface::calculateProjectData()`. Данные между ними теперь передаются через value-объекты `UpdateProject` и `UpdateServerProjectInfo` — типизированно, а не в виде массивов.[^update-compare-functions-deprecated]
- Функция `user_picture_enabled()` объявлена устаревшей. Прямой замены нет, но вместо неё можно проверять определение поля: получить определения через сервис `entity_field.manager` и проверить `isset($field_definitions['user_picture'])`.[^user-picture-enabled-deprecated]
- Процедурные функции управления правами ролей объявлены устаревшими: `user_role_grant_permissions()` → `RoleInterface::grantPermissions()`, `user_role_revoke_permissions()` → `RoleInterface::revokePermissions()`, `user_role_change_permissions()` → `RoleInterface::changePermissions()`. Перед вызовом этих методов роль нужно загрузить через `Role::loadOverrideFree()`, чтобы сохранить её базовую конфигурацию без контекстных переопределений.[^user-role-permissions-deprecated]
- Процедурные функции аннулирования аккаунтов пользователей объявлены устаревшими: `user_cancel()` → `AccountCancellation::cancel($edit, $uid, $method)`, `user_cancel_methods()` → `AccountCancellation::cancelMethods()`. Для `_user_cancel()` и `_user_cancel_session_regenerate()` замен нет.[^user-cancel-functions-deprecated]
- Процедурные функции загрузки файлов объявлены устаревшими: `file_save_upload()` → `FormFileUploader::saveFormUploadedFiles()`; `file_managed_file_save_upload()` → `ManagedFileElementHelper::managedFileSaveUpload()`; `_file_save_upload_from_form()` → `ManagedFileElementHelper::saveFileUploads()`.[^file-upload-functions-deprecated]
- Функция `views_invalidate_cache()` объявлена устаревшей. Для инвалидации кеша Views используйте статический метод `Views::invalidateCache()`; для принудительной пересборки маршрутов — инжектируйте сервисы `router.builder` и `views.route_subscriber` напрямую. Чтобы не пересобирать роутер огульно, в API плагинов Views (handlers и displays) появился метод `::postSave(ViewEntityInterface $view, bool $update)`: он вызывается при сохранении view и позволяет плагину точечно инициировать нужный вид инвалидации.[^views-invalidate-cache-deprecated]
- Функции из `includes/update.inc` объявлены устаревшими и заменены методами класса `\Drupal\Core\Update\DatabaseUpdate`. Теперь они доступны через сервис `DatabaseUpdate`.[^update-inc-deprecated]
- На странице управления отображением сущности User объявлено устаревшим дополнительное поле `member_for` («Участник с») — оно будет удалено в Drupal 13. Взамен поле `created` стало настраиваемым: его можно добавить через этот интерфейс и задать произвольную метку.[^user-member-for-deprecated]
- Функция `drupal_attach_tabledrag()` объявлена устаревшей. Вместо неё используйте статический метод `Table::attachTabledrag($element, $options)`. Метод ищет элемент не по HTML-атрибуту `id`, а по атрибуту `data-drupal-...`.[^drupal-attach-tabledrag-deprecated]
- Использование целочисленных значений для ключей и целей подключения к базе данных объявлено устаревшим: такие значения никогда не поддерживались, но строгая типизация в классе `Database` теперь явно сигнализирует об ошибке вместо того, чтобы принимать их молча.[^db-integer-connection-keys-deprecated]
- Константа `TrustedCallbackInterface::TRIGGER_SILENCED_DEPRECATION` объявлена устаревшей и больше не подавляет предупреждения о ненадёжных колбэках.[^trusted-callback-silenced-deprecation]
- Сериализация объектов запросов к БД больше не поддерживается — методы `Query::__sleep()` и `Query::__wakeup()` объявлены устаревшими.[^query-sleep-wakeup-deprecated]
- Расширение `.profile` объявлено устаревшим — автозагрузка `.profile`-файлов будет удалена в Drupal 13. Весь процедурный код следует перевести на ООП-альтернативы: хуки — через атрибут `#[Hook]`, задачи установки — через `TasksInterface`. Атрибут `#[ExtensionFileIsConverted]` позволяет заглушить предупреждения до окончания миграции.[^profile-extension-deprecated]
- Метод `DateTimePlus::prepareFormat()` объявлен устаревшим без замены — он не использовался ни в ядре, ни в контрибе и всегда возвращал аргумент `$format` без изменений. Вызовы следует удалить.[^datetimeplus-prepare-format-deprecated]

#### Пользовательский интерфейс и UX

- Терминология «Promoted to front page» переименована в «Promoted» в административном интерфейсе. API изменений нет — программный уровень уже использовал только `promoted`.[^promoted-to-front-page-renamed]
- Настройка светлой/тёмной темы в административном интерфейсе теперь по умолчанию имеет значение «Авто» вместо «Светлая». Это позволяет учитывать системные и браузерные настройки пользователя без ручного вмешательства.[^admin-theme-auto-dark-mode]
- Сообщения об ошибках валидации поля Link стали конкретнее. Раньше все три типа нарушений возвращали одно и то же «The path '@uri' is invalid.». Теперь каждый тип имеет отдельное сообщение: недоступный путь, недопустимый протокол или несуществующий внутренний путь.[^link-field-validation-messages]
- Страница статуса теперь отображает все подключения к базе данных, а не только соединение по умолчанию.[^status-page-db-connections]
- Переключение компактного режима на административных страницах (например, `/admin/people/permissions`) теперь не вызывает перезагрузку страницы — видимость описаний управляется JavaScript через `localStorage`. Функция `system_admin_compact_mode()` устарела и всегда возвращает `FALSE`, поэтому модулям, которые условно скрывали описания через эту функцию, теперь нужно всегда передавать их в шаблон и добавить атрибут `data-admin-compact-collapsible` к соответствующему элементу — скрытие и показ возьмёт на себя JS.[^admin-compact-mode-frontend]
- При ручном создании аккаунта через административную форму теперь по умолчанию включена опция отправки письма с инструкциями по настройке пароля, поэтому при её выборе поля пароля и статуса скрываются — пользователь завершит настройку по одноразовой ссылке из письма.[^user-creation-email-default]
- В числовых фильтрах Views (включая фильтры по дате) стали настраиваемыми метки полей минимального и максимального значений. Числовые фильтры по умолчанию используют «Minimum» и «Maximum», фильтры по дате — «Start date» и «End date». Метки можно переопределить для каждого фильтра.[^views-numeric-filter-labels]
- Административная тема **Admin** вышла из экспериментального статуса: из `admin.info.yml` удалена метка `lifecycle: experimental`.[^admin-theme-stable]

#### Темы и фронтенд

- SDC API больше не добавляет тип `object` автоматически ко всем пропсам компонента. Ранее `type: integer` в схеме неявно превращался в `type: ['integer', 'object']` — теперь тип остаётся таким, каким объявлен.[^sdc-prop-object-type-removed]
- В шаблоне `status-messages.html.twig` исправлено использование ARIA-ролей. Роль `contentinfo` (зарезервирована для подвала страницы) заменена на `role="status"` для обычных сообщений и `role="alert"` для сообщений об ошибках; внутренняя обёртка ошибок убрана.[^status-messages-aria-roles]
- Исправлена ошибка JS-агрегации: библиотеки, подключённые в `<head>` только как зависимости других библиотек, теперь корректно агрегируются. Раньше при включённой агрегации запросы к этим библиотекам возвращали 400, из-за чего ломался JS — в частности, при использовании темы Admin с Navigation.[^js-aggregation-header-dependency-fix]
- Имена пропов и слотов в Single Directory Components теперь должны соответствовать правилам Twig для идентификаторов: только буквы, цифры и подчёркивания, причём начинаться имя может с буквы или подчёркивания. Дефисы больше не допускаются — Twig не поддерживает их в именах переменных.[^sdc-prop-slot-names-restricted]
- CSS-файлы библиотеки `system/base` перенесены из слоя `component` в `base`. Темы и модули, переопределяющие эту библиотеку, могут потребовать обновления.[^system-base-library-weight]
- В ядре появилась общая библиотека `core/font` с вариативным шрифтом Inter 4.0: Navigation и тема Admin больше не поставляют его копии, поэтому дублирующих загрузок нет. Библиотека включает предзагрузку латинского подмножества, сабсеттинг через `unicode-range`, `font-display: swap` и метрически подогнанные fallback-шрифты. Подключить её можно через `dependencies: [core/font]`, а готовый стек шрифтов доступен в `var(--drupal-font-inter)`.[^core-font-inter-library]

#### Модули и расширяемость

#### Конфигурация и развёртывание

- Стандартный профиль установки и рецепт `standard` больше не создают словарь таксономии «Tags» по умолчанию. При этом модуль Taxonomy по-прежнему включён в профиль.[^tags-vocabulary-removed-standard]
- Профили установки теперь могут автоматически удаляться после завершения установки. Для этого достаточно добавить `keep_profile: false` в `.info.yml` профиля — это удобно для профилей, которые только настраивают процесс установки и не содержат собственных модулей.[^install-profile-auto-uninstall]
- Профили установки теперь могут указывать список рецептов для автоматического применения через ключ `recipes` в `.info.yml`. Сейчас поддерживаются только рецепты из ядра.[^install-profile-recipes]
- Системные действия `user_add_role_action` и `user_remove_role_action` больше не создаются автоматически при создании роли пользователя через `hook_ENTITY_TYPE_insert()`. Теперь их нужно добавлять вручную через API конфигурации или интерфейс.[^system-actions-role-no-longer-auto-created]
- Настройка `allowed_html` плагина Filter HTML теперь сохраняется с тегами и атрибутами в алфавитном порядке. При первом деплое сайты увидят diff конфигурации — это ожидаемое поведение, содержимое не меняется, только порядок.[^allowed-html-sorted-config]
- Добавлен атрибут `#[MarkFutureUpdateEquivalent(futureUpdateNumber, futureVersionString)]` для функций `hook_update_N()`. Раньше эквивалентные обновления — механизм защиты от даунгрейда между мажорными версиями — можно было зарегистрировать только в момент запуска обновления базы данных. При свежей установке сайта `hook_update_N()` не выполняется, поэтому вызов `::markFutureUpdateEquivalent()` не срабатывал. Теперь Drupal проверяет атрибут через рефлексию при установке модуля и регистрирует эквивалентность автоматически — тело функции можно оставить пустым.[^mark-future-update-equivalent]
- Добавлена консольная команда `ex:install` для установки модулей и тем из CLI. Принимает список расширений через запятую, но смешивать модули и темы в одном вызове нельзя — для каждого типа нужен отдельный вызов. Перед установкой показывает список зависимостей и запрашивает подтверждение. Флаг `--yes`/`-y` пропускает подтверждение, `--dry-run` показывает, что будет сделано, без реальных изменений. После установки выводит ссылки на страницы справки, прав доступа и настроек расширения. Псевдонимы: `pm:install`, `pm:enable`, `en`.[^extension-install-command]

#### Тестирование и качество кода

- Классы Kernel-тестов теперь могут определять маршруты через атрибут `#[Route]`, размещённый на методах тест-класса. Маршруты, нужные только для тестирования, больше не требуют отдельных YAML-файлов и тест-модулей.[^kernel-test-route-attribute]
- Для проверки Twig-шаблонов на соответствие стандартам кодирования принят линтер `vincentlanglet/twig-cs-fixer`.[^twig-cs-fixer-adopted]
- Класс `StubPDO` для создания заглушек PDO-соединений в тестах объявлен устаревшим. Вместо него используйте `$this->createStub(\PDO::class)` напрямую.[^stub-pdo-deprecated]
- В конфигурации Stylelint удалён ограничительный список допустимых единиц измерения CSS (`unit-allowed-list`). Теперь разрешены все современные единицы — `pt`, `svh`, `dvh`, `cqi` и другие. Список не нужно обновлять вручную при появлении новых.[^stylelint-all-css-units]
- Образ `selenium/standalone-chrome` для браузерных тестов обновлён с версии 127 до 133.[^selenium-chrome-133]
- Добавлен атрибут `#[Skip]` для пропуска PHPUnit-тестов вместо вызова `$this->markTestSkipped()`. В Kernel- и Functional-тестах атрибут проверяется до бутстрапа Drupal, поэтому пропущенные тесты не тратят время на загрузку ядра.[^phpunit-skip-attribute]
- Добавлен трейт для тестирования Drupal на языке, отличном от английского. Раньше приходилось переопределять `installParameters()` и вручную создавать PO-файл переводов — трейт избавляет от этого бойлерплейта.[^test-different-language-trait]
- `PerformanceTestTrait` получил два новых метода: `::assertMetricsByName()` и `::assertQueriesByName()`. Ожидаемые значения теперь хранятся в отдельных YAML-файлах, а не прямо в коде теста. Это упрощает обновление — достаточно поправить файл, а не искать числа по всему тесту — и даёт чистые git-диффы.[^performance-test-metrics-by-name]

#### Содержимое и структура данных

#### Доступ и безопасность

- Метод `CsrfRequestHeaderAccessCheck::applies()` теперь определяет допустимые HTTP-методы маршрута по свойству `methods`, а не по устаревшему требованию `_method`. Благодаря этому маршруты с синтаксисом `methods:` корректно учитываются при проверке CSRF-заголовков.[^csrf-check-methods-property]
- В файл `.htaccess` добавлена защита от HTTP-доступа к `package-lock.json` — наряду с уже существующей защитой для `package.json` и `yarn.lock`. Ядро использует Yarn и не создаёт `package-lock.json`, однако контрибутные и кастомные темы на npm могут его иметь. Если `.htaccess` на сайте изменялся вручную, правило нужно добавить самому.[^htaccess-package-lock-json]
- Аргумент `$connection_options` метода `Connection::open()` помечен атрибутом `#[SensitiveParameter]`. Это предотвращает попадание учётных данных в трассировку стека при возникновении исключений.[^connection-open-sensitive-parameter]
- Опасные символы в именах загружаемых файлов (метасимволы командной оболочки и другие) теперь автоматически заменяются подчёркиваниями — это снижает риск уязвимостей в контрибном и кастомном коде, который может небезопасно обрабатывать имена файлов.[^dangerous-filenames-sanitized]
- Ссылки «Publish content» и «Merge content» в панели рабочего пространства теперь показываются только пользователям с доступом к формам публикации и объединения: у кнопок появилась проверка `#access` через `Url::access()`.[^workspace-publish-merge-access]

## Drupal 12

Drupal 12 — мажорный релиз, который убирает из ядра почти всё, что было объявлено устаревшим в 11.x: Toolbar, Settings Tray, Shortcut, Search, Contact, Telephone, Ban, History и Field Layout, модули миграции с предыдущих версий, модуль-заглушку Single-Directory Components (сам SDC API остаётся в ядре), а также темы Olivero, Claro и stable9. Для большинства из них есть контриб-версии с теми же машинными именами, поэтому обновление чаще сводится к тому, чтобы подключить их заранее.

Вместе с удалениями 12.0 обновляет системные требования и приближает полный переход на ООП: файлы `.module` объявлены устаревшими, а их автозагрузка исчезнет в Drupal 13, поэтому процедурные хуки и функции нужно переносить в классы и сервисы. Заодно HTMX обновлён до версии 4: если в проекте есть кастомный код на нём, проверьте совместимость. Требования и порядок обновления — в разделах ниже.

### Обновлённые системные требования для Drupal 12

Опубликованы минимальные требования к платформе для разработки и эксплуатации Drupal 12.[^drupal-12-system-requirements]

::: important [Перед обновлением до Drupal 12]
Для обновления до Drupal 12 необходимо предварительно обновить сайт до версии 11.3.0 или выше. В ядре удалены update hooks, добавленные до этой версии.[^update-11-3-before-12]
:::

**Веб‑сервер:**

- Apache 2.4.7 или выше;
- Nginx 1.1 или выше;
- любой другой веб‑сервер с поддержкой PHP (кроме IIS).

**База данных:**

- MySQL 8.0 или выше;
- MariaDB 10.11 или выше;
- PostgreSQL 18 или выше;
- SQLite 3.45 или выше.

Percona Server больше не поддерживается.[^percona-removed]

**PHP:**

- версия PHP: 8.5[^php-8-5-requirement] или выше, рекомендуется 8.5.13 или выше[^recommended-php-8-5-13];
- необходимые расширения: PDO, XML, GD‑library, OpenSSL, JSON, cURL, Mbstring, zlib (машинный список — в `core/composer.json`);
- по умолчанию пароли хешируются через `argon2id`, поэтому нужна сборка PHP с поддержкой argon2; если её нет, алгоритм можно вернуть на `bcrypt` параметрами ядра.[^password-argon2id]

**Память:**

- RAM: минимум 1 ГБ для работы Composer;
- PHP memory: минимум 64 МБ, обычно 128–256 МБ в продакшене.

**Composer:**

- рекомендуется версия 2.9.3.

**Веб‑браузеры:**

*Настольные браузеры:*

- последний релиз каждой из последних двух поддерживаемых основных версий:
  - Google Chrome;
  - Firefox;
  - Safari;
  - Microsoft Edge;
  - Opera;
- последний поддерживаемый релиз последней основной версии:
  - Firefox ESR.

*Мобильные браузеры:*

- последний релиз каждой из последних двух поддерживаемых основных версий:
  - Safari для iOS;
- последний поддерживаемый релиз последней основной версии:
  - Chrome для Android;
  - Chrome для iOS;
  - Opera Mini (за исключением режима «экстремальной экономии данных»);
  - Samsung Internet.

### Дополнительные улучшения и изменения

#### API и разработка

- CKEditor 5 переведён с устаревшей системы сборки DLL на UMD-билды. Модулям с кастомными CKEditor 5-плагинами нужно обновить конфигурацию webpack, заменив `DllReferencePlugin` на маппинг импортов в глобальный `window.CKEDITOR`.[^ckeditor5-umd-builds]
- Метод `DateTimePlus::checkArray()` стал `protected` вместо `public`. Вместо прямого вызова используйте `DateTimePlus::createFromArray()`, который выбрасывает `\InvalidArgumentException` при невалидном массиве.[^datetimeplus-check-array-protected]
- В репозиторий Drupal Core добавлен файл `AGENTS.md` с рекомендациями по использованию ИИ-инструментов при разработке. Документ устанавливает правила раскрытия информации об использовании ИИ и требования к качеству контрибуций, созданных с его помощью.[^agents-md-llm-guidelines]
- `ElementInfoManager` больше не перезаписывает `#value_callback`, объявленный в `getInfo()` элемента формы. Раньше менеджер безусловно устанавливал `[$class, 'valueCallback']` для любого элемента, реализующего `FormElementInterface`, игнорируя кастомное значение. Теперь значение по умолчанию применяется, только если элемент не объявил свой `#value_callback`.[^element-info-manager-value-callback]
- Добавлен трейт `EntityFieldValueTrait` с защищённым методом `::getFieldValue()`, который позволяет получить значение поля сущности напрямую, минуя создание объектов `FieldItemList` и typed data API. Метод помечен `@internal` и предназначен для случаев, когда накладные расходы typed data критичны.[^entity-field-value-trait]
- Для слотов SDC-компонентов добавлена возможность объявлять ожидаемые дочерние компоненты (`expected` — по ID или тегу) и ограничивать их количество (`minItems`, `maxItems`) в `*.component.yml`.[^sdc-slots-expectations-cardinality]
- Добавлен constraint конфигурационной схемы `NoFieldItemsExistWithHigherCardinality`, который проверяет, что кардинальность поля не снижается ниже максимального количества уже сохранённых элементов для любой сущности.[^no-field-items-higher-cardinality]
- Constructor property promotion применён ко всему коду ядра через Rector. Обратная совместимость сохранена, но код, создающий объекты с именованными аргументами, может потребовать обновления: часть аргументов переименована из `snake_case` в `camelCase`.[^constructor-property-promotion]
- Интерфейс `\Drupal\field\FieldConfigInterface` теперь расширяет `\Drupal\Core\Field\FieldConfigInterface` — общий интерфейс сущностей `field_config` и `base_field_override`.[^field-config-interface-extends]

#### Производительность и кеширование

- Параметры сборки с префиксом-точкой (например, `.hook_data`, `.theme_hook_data`) больше не попадают в кеш контейнера: они используются для передачи данных между compiler passes и теперь удаляются.[^remove-build-parameters-cached-container]
- Методы `CacheContextsManager::convertTokensToKeys()` и `::optimizeTokens()` оптимизированы: добавлен ранний возврат для единственного контекста и статический кеш — это снижает накладные расходы при частых вызовах.[^cache-contexts-manager-optimize]
- Чтобы при получении определений схемы сущностей на холодном кеше не было двойного обращения к кешу и базе данных, хранилища полей теперь кешируются при первом запросе всех определений.[^avoid-double-schema-query]
- На PostgreSQL `$connection->merge()` теперь выполняется одним нативным оператором `MERGE` вместо эмуляции через `SELECT` + `INSERT`/`UPDATE` — это вдвое сокращает число обращений к базе и устраняет гонки при параллельных запросах.[^pgsql-native-merge]
- Сервис `cache_tags.invalidator` переведён на tagged iterators: инвалидаторы и корзины кеша теперь передаются в конструктор и инициализируются лениво — только при вызове `invalidateTags()`. Код, наследующий `CacheTagsInvalidator` с переопределением конструктора, или подменяющий сервис `cache_tags.invalidator`, требует обновления.[^cache-tags-invalidator-tagged-iterators]

#### Устаревшая функциональность и изменения в обратной совместимости

- Модуль **Field Layout** удалён из ядра.[^field-layout-removed]
- Модуль **History** удалён из ядра.[^history-removed]
- Модуль **Ban** удалён из ядра.[^ban-removed]
- Модуль **Contact** удалён из ядра.[^contact-removed]
- Модуль **Telephone** удалён из ядра.[^telephone-module-removed]
- Модуль **Settings Tray** удалён из ядра.[^settings-tray-removed]
- Модуль **Toolbar** удалён из ядра.[^toolbar-module-removed]
- Модуль **Search** удалён из ядра.[^search-module-removed]
- Модуль **Migrate Drupal** удалён из ядра.[^migrate-drupal-removed]
- Модуль **Migrate Drupal UI** удалён из ядра.[^migrate-drupal-ui-removed]
- Модуль **Shortcut** удалён из ядра.[^shortcut-module-removed]
- Модуль **Single-Directory Components** удалён из ядра.[^sdc-module-removed]
- Тема **Olivero** удалена из ядра.[^olivero-theme-removed]
- Тема **Claro** удалена из ядра.[^claro-theme-removed]
- Тема `stable9` удалена из ядра.[^stable9-deprecated]
- Библиотеки **Backbone.js** и **Underscore.js** удалены из ядра. Toolbar был последним потребителем Backbone, а Underscore.js использовался только как его зависимость. Обе библиотеки были внутренними и не входили в публичный API с Drupal 10.[^backbone-underscore-removed]
- Установщик теперь проверяет наличие таблицы `key_value` вместо `sequences` — сама таблица `sequences`, как и функция `system_schema()`, удалены.[^sequences-table-removed]
- Функции `content_translation_translate_access()` и `_content_translation_install_field_storage_definitions()` объявлены устаревшими, их функциональность перенесена в сервис `content_translation.manager`.[^content-translation-functions-deprecated]
- Функции `content_translation_enable_widget()`, `content_translation_language_configuration_element_process()`, `content_translation_language_configuration_element_validate()` и `content_translation_language_configuration_element_submit()` объявлены устаревшими, их функциональность перенесена в сервис `ContentTranslationEnableTranslationPerBundle`.[^content-translation-widget-deprecated]
- Функции `user_load_by_mail()` и `user_load_by_name()` объявлены устаревшими. Вместо них загружайте пользователей через `EntityTypeManager::getStorage('user')->loadByProperties()`: например, `loadByProperties(['mail' => $mail])` вместо `user_load_by_mail($mail)`.[^user-load-by-deprecated]
- Демонстрационный профиль Umami скрыт из интерфейса установки и помечен как тестовый. Drupal CMS со своими шаблонами сайтов теперь служит демонстрацией возможностей вместо Umami.[^umami-profile-hidden]
- Константы `CommentItemInterface::HIDDEN`, `::OPEN` и `::CLOSED` объявлены устаревшими. Вместо них используйте enum `CommentingStatus`.[^comment-item-interface-constants-deprecated]
- Функция `views_add_contextual_links()` объявлена устаревшей. Вместо неё используйте `ContextualLinksHelper::addLinks()`.[^views-add-contextual-links-deprecated]
- Функции `image_path_flush()` и `image_style_options()` объявлены устаревшими; вместо них используйте `ImageDerivativeUtilities::pathFlush()` и `ImageDerivativeUtilities::styleOptions()`. Константа `IMAGE_DERIVATIVE_TOKEN` устарела — её заменяет `ImageStyleInterface::TOKEN`.[^image-path-flush-style-options-deprecated]
- Метод `CssOptimizer::loadFile()` стал `protected`. Раньше он был `public`, потому что использовался модулем Color — а тот удалён из ядра.[^css-optimizer-loadfile-protected]
- Использование `md5()`, `sha1()`, `crc32()` и `hash()` с алгоритмами `md5`, `sha1`, `crc32`, `crc32b` теперь запрещено PHPStan как ошибка. Для хеширования данных используйте `hash()` с быстрыми алгоритмами (например, `xxh128`), для генерации идентификаторов — `bin2hex(random_bytes())`.[^disallow-weak-hashes]
- Legacy-хуки (процедурные) теперь обнаруживаются только в главном файле расширения: `.module`, `.theme` или `theme-settings.php`. Хуки в инклуд-файлах (`.inc`, `.views.inc` и т.д.) больше не собираются, поскольку поддержка `hook_hook_info()` для автозагрузки инклудов уже удалена.[^legacy-hooks-no-include-files]
- Поля entity reference теперь используют PHP property hooks для свойств `entity` и `target_id`. Из-за этого присваивание этим свойствам typed data объекта (результата `->get('entity')` или `->first()->get('entity')`) больше не работает — присваивать нужно саму сущность или её ID.[^entity-reference-property-hooks]
- Настройка `update_fetch_with_http_fallback` удалена — запросы к updates.drupal.org теперь выполняются только через HTTPS.[^update-fetch-http-fallback-removed]
- Удалены демонстрационные представления (Views), поставлявшиеся с модулем Node: архив публикаций, глоссарий и блок последних материалов. Они создавались для примера и не предназначались для продакшен-сайтов.[^demo-views-removed]
- Удалены встроенные представления модуля User: «Новые пользователи» (Who's new) и «Сейчас на сайте» (Who's online).[^whos-new-online-views-removed]
- Composer scaffolding больше не добавляет в корень проекта файлы `.csslintrc`, `.eslintignore` и `.eslintrc.json`: CSSLint заменён Stylelint ещё в Drupal 8.4, а ESLint-конфиги устарели с переходом экосистемы на flat config. Проектам, полагавшимся на эти файлы, нужно добавить собственные конфигурации линтеров.[^csslint-eslint-scaffold-removed]
- JavaScript-библиотека transliteration обновлена с 2.3.5 до 2.6.1 — глобальная функция `transliterate()` заменена объектом `transliteration` со свойствами `transliterate()` и `slugify()`. Код, использующий `core/transliteration` и вызывающий `transliterate()` напрямую, нужно обновить: было `transliterate(text)`, стало `transliteration.transliterate(text)`.[^transliteration-global-renamed]
- При обновлении автоматически удаляется конфигурация блока Syndicate (`block.block.olivero_syndicate`), если она ещё присутствует на сайте. Конфигурация удаляется, только если провайдер блока — модуль `node`.[^syndicate-block-config-removed]
- Скрытый устаревший модуль-флаг `navigation_top_bar` полностью удалён из ядра.[^navigation-top-bar-module-removed]
- Из `robots.txt` удалены правила блокировки страниц поиска (`/search/`, `/search?` и их вариации через `index.php`), поскольку модуль Search удалён.[^robots-search-removed]
- Расширение `.module` объявлено устаревшим: автозагрузка `.module`-файлов будет удалена в Drupal 13. Весь код следует перевести на ООП: хуки — через атрибут `#[Hook]`, остальные функции — в сервисы. Атрибут `#[ExtensionFileIsConverted]` заглушает предупреждения, если `.module`-файл нужно сохранить для обратной совместимости.[^module-extension-deprecated]
- Методы, у которых `@return void` раньше был только в PHPDoc, теперь объявляют нативный тип `: void`. Классам, которые реализуют или переопределяют такие методы, нужно добавить `: void` в сигнатуру. Иначе PHP выбросит фатальную ошибку.[^native-void-return-types]

#### Конфигурация и развёртывание

- Настройка `allow_authorize_operations` в `settings.php` объявлена устаревшей — интерфейс обновления через `authorize.php` уже удалён.[^allow-authorize-operations-deprecated]
- Профили установки могут полностью отказаться от собственной установки через ключ `opt_out_install: true` в `.info.yml`. Профиль не устанавливается как модуль — ни временно, ни постоянно. Это отличает `opt_out_install` от `keep_profile: false`, при котором профиль устанавливается (и может выполнять хуки), а затем удаляется. `opt_out_install` подходит для профилей, которые только перечисляют модули и конфигурацию без собственной логики.[^install-profile-opt-out]
- Установка модуля `system` и драйверов базы данных перенесена из `drupal_install_system()` в `install_recipe_required_modules()` и `install_profile_modules()`. Теперь они устанавливаются вместе с остальными модулями, а не отдельным шагом до них. Кастомным установщикам, которые полагаются на порядок установки `drupal_install_system()`, нужно обновиться.[^drupal-install-system-modules-moved]
- Удалён откат к PHP-настройке `sendmail_from` при отправке почты. Теперь адрес отправителя берётся только из конфигурации `system.site:mail`.[^sendmail-from-removed]
- Добавлена валидация структуры индексов в конфигурации `field.storage.*.*` — новый constraint проверяет корректность массива индексов при сохранении хранилища полей.[^field-storage-indexes-validation]
- Файлы переводов JavaScript теперь хранятся по пути `assets://` вместо `public://` — так же, как агрегированные CSS и JS. Это позволяет разделять загружаемые и генерируемые файлы при специальных требованиях к хранилищу.[^js-translation-files-assets-path]
- В стандартном профиле главная страница по умолчанию — `/admin/welcome` (страница приветствия Standard), а не `/node`; на существующих сайтах при обновлении она не меняется.[^standard-profile-homepage-user]
- Релизные пакеты Drupal Core больше не включают тесты, поэтому CI-пайплайнам, запускающим тесты против тегированного релиза, нужно использовать `composer install --prefer-source`.[^core-releases-no-tests]
- Package Manager больше не проверяет Composer-плагины на доверие и не исключает нераспознанные файлы из корня проекта: удалены `ComposerPluginsValidator`, `UnknownPathExcluder` и настройки `additional_trusted_composer_plugins` и `include_unknown_files_in_project_root`. Post-update удаляет эти настройки из конфигурации.[^package-manager-guardrails-removed]

#### Тестирование и качество кода

- Метод `UnitTestCase::getContainerWithCacheTagsInvalidator()` теперь требует, чтобы тест действительно обращался к созданному контейнеру — вызов `::setUp()` без обращения к контейнеру приведёт к ошибке.[^cache-tags-invalidator-must-be-used]
- `DebugClassLoader` расширен для обнаружения отсутствующих типов возврата в коде пространства имён `\Drupal`. Тесты теперь сообщают о них через уведомления об устаревании.[^missing-return-types-detection]
- Тесты теперь обязаны использовать атрибуты вместо аннотаций: Drupal 12 требует PHPUnit 12, в котором поддержка аннотаций удалена.[^phpunit-attributes-required]
- Трейт `TestRequirementsTrait` объявлен устаревшим — его метод `::getDrupalRoot()` больше не нужен: в тестах, расширяющих базовые классы Drupal, корень доступен через свойство `$this->root`.[^test-requirements-trait-deprecated]
- Свойства `$entityDefinitionUpdateManager` и `$state` перенесены из отдельных тест-классов в трейт `EntityDefinitionTestTrait`. Тест-классы, использующие трейт, могут убрать дублирующие объявления этих свойств.[^entity-definition-test-trait-properties]
- Тестовый профиль установки больше не включает модули `page_cache` и `dynamic_page_cache`. Functional- и FunctionalJavascript-тестам, рассчитывающим на работу этих слоёв кеширования, нужно явно подключать нужные модули через `$modules` или `::setUp()`.[^testing-profile-no-page-cache]
- Метод `FunctionalTestSetupTrait::installModulesFromClassProperty()` объявлен устаревшим без замены — модули из свойства `$modules` тест-класса теперь устанавливаются вместе с остальными через установщик, а не отдельным шагом после. Некоторым тест-классам потребуется явно объявить `$defaultProfile`.[^install-modules-from-class-property-deprecated]
- PHPStan в ядре повышен с уровня 1 до уровня 3: добавлены проверки вызовов методов на всех выражениях, PHPDoc, типов возвращаемых значений и свойств.[^phpstan-level-3][^phpstan-prophecy]
- Ядро перешло на ESLint 10 и `eslint-plugin-import-x` вместо `eslint-plugin-import`: в конфиге ядра и в комментариях `eslint-disable` правила `import/` теперь называются `import-x/`.[^eslint-10]

#### Пользовательский интерфейс и UX

- HTML5-валидация форм отключена по умолчанию. При необходимости её можно включить через настройку `enable_html5_validation` в `settings.php` — серверная валидация Drupal полностью заменяет клиентскую, а это улучшает доступность и отображение ошибок.[^html5-validation-disabled-12]
- В форматер HTML5-видео добавлена поддержка poster-изображения — заставки, отображаемой до начала воспроизведения, — для которой можно указать поле источника и стиль изображения.[^video-poster-image]
- Форма выбора профиля установки удалена из UI-инсталлятора. Если профиль не задан заранее в `settings.php` или доступно несколько профилей, по умолчанию используется `standard`.[^installer-no-profile-selection]
- Библиотека HTMX обновлена до версии 4 — полный рерайт с рядом несовместимых изменений: `fetch()` вместо `XMLHttpRequest`, явное наследование, `hx-delete` больше не включает данные формы, убран кеш истории, изменён порядок OOB-свопа, удалён модификатор очереди `hx-trigger`, появился 60-секундный таймаут и новый механизм загрузки расширений. Сайтам с кастомным кодом на HTMX нужно проверить совместимость — подробное руководство по миграции доступно в change record.[^htmx-v4]
- Для модуля Inline Form Errors добавлен отдельный Twig-шаблон `inline-form-errors-summary.html.twig` для вывода сводки ошибок формы. Поддерживаются theme suggestions по `form_id`: `inline_form_errors_summary__{form_id}`.[^inline-form-errors-template]
- CKEditor 5 обновлён до версии 49.1.0 — новый внешний вид редактора и переменные оформления применяются автоматически, без правок конфигурации форматов текста. Темам с кастомными стилями CKEditor стоит сверить переопределения с руководством по миграции: например, `var(--ck-spacing-small)` больше не разрешается, вместо неё используется `var(--ck-spacing-sm)`.[^ckeditor5-49]

#### Доступ и безопасность

- Алгоритм хеширования паролей по умолчанию изменён на `argon2id` — если нужен `bcrypt`, его можно включить через параметры ядра в `services.yml`.[^password-argon2id]

#### Системные требования

- Drupal 12 переведён на Symfony 8.2: основное обновление с Symfony 7 до 8.1, а перед релизом 12.0.0 зависимость поднята до стабильной 8.2.0.[^symfony-8-update][^symfony-8-1-update][^symfony-8-2-update]
- Зависимость Guzzle обновлена с 7.x до 8.x.[^guzzle-8-update]
- Прекращена поддержка `justinrainbow/json-schema:^5`. Drupal 12 требует только версию 6.x этой библиотеки для валидации JSON Schema.[^json-schema-v5-dropped]
- Рекомендуемая версия PHP повышена до 8.5.13: она учитывает два критических релиза безопасности PHP.[^recommended-php-8-5-13]

## Производительность 11.4 vs 11.5 vs 12

Сравнил 11.4.14, 11.5.0-beta1 и 12.0.0-rc1 тем же нагрузочным тестом, что и [в обзоре 11.4][drupal-11-4-overview]: Demo Umami, пять страниц, сценарии без кеша, с динамическим и полным кешированием, плюс первый запрос после `drush cr`. Разница между версиями укладывается в погрешность измерений: отклонения в пределах ±3% во всех сценариях, холодный старт — около 555 мс у всех трёх версий. Поэтому, задерживаться здесь не будем.

## Руководство по обновлению Drupal 11 до Drupal 12

В этой секции собраны советы и рекомендации по подготовке проекта на Drupal 11 к обновлению до Drupal 12. Основная работа при обновлении — заменить вызовы старого API и обновить зависимости. Процесс делится на два этапа: подготовка проекта на Drupal 11.5 и переход на Drupal 12.

::: important [Обновляйтесь на парную минорную версию]
Не обновляйтесь сразу на самую свежую 12.x. По текущей политике релизы Drupal 12 и 11 выходят парами: 12.0 — пара для 11.3–11.5, 12.1 — для 11.6, 12.2 — для 11.7. Каждая 12.x содержит обновления начиная со своей пары 11.x — всё, что было раньше, из неё уже удалено.[^upgrade-process-overview] Поэтому обновление с 11.5 сразу на 12.1 почти гарантированно не сработает: нужен промежуточный шаг через 11.6 или 12.0. Судя по опыту 10 → 11, подход, вероятно, сохранится.
:::

### Подготовка

Перед началом сделайте резервную копию проекта и базы данных и обновляйтесь на локальном или тестовом окружении.

1. **Обновите ядро до 11.5.** Минимальная версия для перехода на Drupal 12 — 11.3.0: в 12.0 удалены хуки обновления (update hooks), добавленные до неё.[^update-11-3-before-12] Но обновиться до 11.5 всё равно стоит: большинство контриб-замен удалённых модулей требуют ядро 11.4 или 11.5 (исключения — Ban, Shortcut и Stable 9, которым достаточно 11.2–11.3).

2. **Проверьте системные требования.** Drupal 12 требует PHP 8.5, MySQL 8.0 / MariaDB 10.11 / PostgreSQL 18 / SQLite 3.45; Composer 2.9.3 рекомендуется. Полный список — в разделе «Обновлённые системные требования для Drupal 12».[^drupal-12-system-requirements] Проверьте все окружения: dev, stage и production. Если обновляетесь через Drush, понадобится Drush 15: Drush 13 с Drupal 12 несовместим, а ветка Drush 14 так и не была выпущена.[^drush-15]

3. **Обновите сторонние расширения.** Сначала обновите все контриб-проекты до последних версий, совместимых с Drupal 11. Если для проекта ещё нет релиза с поддержкой Drupal 12, изучите его очередь задач: возможно, патч уже есть — тогда его стоит протестировать. Также проверьте, не вышел ли новый мажорный релиз, совместимый с Drupal 11 и 12.

4. **Запустите Upgrade Status.** Модуль автоматически найдёт большинство требуемых изменений:[^upgrade-status]

   ```bash
   composer require --dev drupal/upgrade_status
   drush en upgrade_status
   drush upgrade-status:report
   drush upgrade-status:analyze --all
   ```

   `upgrade-status:report` проверяет окружение и собирает сводку по проектам, `upgrade-status:analyze` сканирует код. Как читать группы отчёта, что делать с «Fix with rector» и когда отключать модуль — в разделе «Разбор отчёта Upgrade Status» ниже.

   Обе команды поставляет сам модуль как Drush-команды, а Drush 15 их больше не обнаруживает: своих команд для `dr` у модуля на момент публикации нет. Поэтому отчёт снимайте до перехода на Drush 15, а если уже перешли — запускайте сканирование из интерфейса на `/admin/reports/upgrade-status`.

5. **Приведите в порядок собственный код.** В `*.info.yml` укажите `core_version_requirement: ^11 || ^12`. Если модуль использует API, появившиеся в 11.5, — `^11.5 || ^12`. Затем устраните ошибки из группы «Fix now» и обновите требования в `composer.json` (`"drupal/core": "^11 || ^12"`). Отдельно проверьте:

   - хуки в `.inc` и `.views.inc`: в Drupal 12 они больше не обнаруживаются, перенесите их в классы с атрибутом `#[Hook]`;[^legacy-hooks-no-include-files]
   - `.module`, `.theme` и `.profile`: они объявлены устаревшими, а их автозагрузка будет удалена в Drupal 13. Для Drupal 12 переносить всё не обязательно, но лучше запланировать: хуки — в классы с `#[Hook]`, вспомогательные функции — в сервисы, атрибут `#[ExtensionFileIsConverted]` подавляет предупреждения на время миграции.[^module-extension-deprecated][^theme-file-extension-deprecated][^profile-extension-deprecated]
   - методы с `@return void`: добавьте нативный тип `: void`, иначе PHP выбросит фатальную ошибку;[^native-void-return-types]
   - присваивание typed data объектов свойствам `entity` и `target_id` у entity reference полей: теперь нужно присваивать сущность или её ID;[^entity-reference-property-hooks]
   - тесты: PHPUnit 12 больше не поддерживает аннотации, используйте атрибуты;[^phpunit-attributes-required]

   Переход на ООП-хуки можно делать постепенно. Начните с хуков, которые легко переносятся в классы `#[Hook]`, а вспомогательные функции вынесите в сервисы. В Drupal 13 автозагрузка `.module` будет удалена, поэтому завершить миграцию можно и после обновления до 12. Полный список изменений API — в разделе «Устаревшая функциональность и изменения в обратной совместимости» выше.

### Разбор отчёта Upgrade Status

В сводке отчёта проекты разложены по следующему шагу: **Remove**, **Update**, **Analyze**, **Collaborate with maintainers**, **Fix with rector**, **Fix manually**, **Update requirements** и **Nothing to do**. В результатах сканирования проблемы разложены по категориям, и там же есть общая плитка **Fix now** — это сумма «Fix now with rector» и «Fix now manually».

- **Fix with rector / Fix manually** — ошибки, которые нужно исправить до обновления: вызовы удалённых функций, хуки в неподдерживаемых файлах и т. п. Первые покрыты правилами drupal-rector, вторые придётся править руками;
- **Update requirements** — некорректные ограничения и зависимости в `*.info.yml`, `composer.json` и рецептах: `core_version_requirement`, требования к `drupal/core`, PHP и Symfony, зависимости от расширений, базовой темы и т. п. В сводке отчёта этот шаг получают проекты, у которых нет других известных проблем в коде;
- **Collaborate with maintainers** — у стороннего проекта нет релиза для Drupal 12;
- **Remove** — проекты в кодовой базе, которые не включены на этом сайте (выключенные модули и темы; профиль установки и рецепты сюда не попадают). Совместимость с Drupal 12 в этой группе не проверяется. Модуль предлагает такие проекты не переносить, а удалить — но сначала уточните, не используются ли они в другом окружении, о котором он не знает. Это рекомендация, а не требование к обновлению;
- **Update** — есть более новый релиз, обновитесь до него;
- **Analyze** — проект ещё не сканировали.

В результатах сканирования встречаются и такие категории:

- **After Drupal 12** — устаревший код, который удалят только в следующих мажорных версиях; для перехода на 12 его исправлять не обязательно;
- **Update core and fix / Raise core requirement and fix** — исправление возможно только на более новом ядре;
- **Consider contrib deprecations** — устаревшие API контриба;
- **Check manually** — сообщения без версии Drupal.

Перед обновлением ядра модуль `upgrade_status` уберите: официальная инструкция советует `drush pm:uninstall upgrade_status -y` и `composer remove drupal/upgrade_status --no-update`. На продакшене его быть не должно. Если модуль остаётся в кодовой базе, добавьте его в `$settings['config_exclude_modules']` — тогда его включённое состояние не попадёт в экспорт конфигурации; настройку нужно задавать на всех окружениях. Включать его после перехода смысла мало: удалённых API на Drupal 12 уже нет, и большинство проверок провести не получится — останутся только сохранённые результаты сканирования.

#### Исправление через Rector

Если в группе «Fix with rector» есть проекты, установите drupal-rector и запустите его на своих модулях:

```bash
composer require --dev palantirnet/drupal-rector
cp vendor/palantirnet/drupal-rector/rector.php .
vendor/bin/rector process web/modules/custom --dry-run
vendor/bin/rector process web/modules/custom
```

`palantirnet/drupal-rector` не входит в зависимости Upgrade Status: модуль определяет покрытие Rector по захардкоженному списку сообщений. Поэтому Rector нужно ставить отдельно, а группу «Fix with rector» воспринимать как подсказку — список может отставать от актуальной версии Drupal Rector.

Конфиг кладётся рядом с `composer.json` — так советуют и drupal-rector, и Upgrade Status. Запускать вендорную копию через `--config` можно, но тогда не подхватится `phpstan-drupal` и правил сработает меньше. Если у проекта уже есть свой `rector.php`, добавьте в него наборы Drupal Rector или соберите общий конфиг. Команда с `--dry-run` только показывает изменения, без флага — применяет их. Rector меняет код, поэтому создайте отдельную ветку или закоммитьте текущее состояние. Просмотрите diff: типовые замены он делает правильно, но в сложных конструкциях может ошибаться или делать «в лоб» (`\Drupal::service()`). После правок запустите `upgrade-status:analyze` ещё раз.

### Удалённые из ядра расширения

В Drupal 12 удалены модули и темы, объявленные устаревшими в Drupal 11.[^deprecated-extensions-doc] Для большинства из них есть контриб-версии с тем же машинным именем. Расширения из `core` имеют самый низкий приоритет: сканер находит их первыми, но копия в `modules/contrib` накладывается поверх, поэтому контриб-версия побеждает.[^replace-deprecated-core-module] Если установить её заранее, на Drupal 11.5, после `dr cr` сайт начнёт использовать контриб-версию, а конфигурация и имя модуля останутся прежними.

Например, для Contact:

```bash
composer require drupal/contact:^1.0
drush cr
drush updb -y
drush pm:list --filter=contact
```

На 11.5 у модуля появится версия контриб-релиза в `drush pm:list` (в группе он может остаться в Core — так объявлено в его `*.info.yml`). При обновлении ядра он просто продолжит работать: запись `contact` в `core.extension` не меняется, а ядро больше не поставляет этот модуль.

Если контриб-версию не установить, обновление не запустится: проверка требований Drupal потребует установить контриб-модуль.

```text
Removed core module
You must add the following contributed module and reload this page.
 * Contact
This module is installed on your site but is no longer provided by Core.
```

Такая же проверка срабатывает для тем: если на сайте включены Olivero и Claro, проверка требований попросит установить их контриб-версии.

Замены для Drupal 12:

- **Contact** → `drupal/contact:^1.0`;[^contact-removed]
- **History** → `drupal/history:^1.0`;[^history-removed]
- **Ban** → `drupal/ban:^1.1`;[^ban-removed]
- **Search** → `drupal/search:^1.0` (включает подмодуль Search User — включите его отдельно, если использовался поиск по пользователям);[^search-module-removed]
- **Shortcut** → `drupal/shortcut:^2.0`;[^shortcut-module-removed]
- **Toolbar** → `drupal/toolbar:^2.0`;[^toolbar-module-removed]
- **Field Layout** → `drupal/field_layout:^2.0`;[^field-layout-removed]
- **Telephone** → `drupal/telephone:^2.0`;[^telephone-module-removed]
- **Settings Tray** → `drupal/settings_tray:^1.0` (зависит от Toolbar);[^settings-tray-removed]
- **Text With Summary** → `drupal/text_with_summary:^1.0`;[^text-with-summary-deprecated]
- **Olivero** → `drupal/olivero:^2.0`;[^olivero-theme-removed]
- **Claro** → `drupal/claro:^3.0` (или перейдите на Default Admin);[^claro-theme-removed]
- **Stable 9** → `drupal/stable9:^1.0`.[^stable9-deprecated]

У нескольких расширений замены нет:

- **SDC** — модуль-заглушка, его функциональность давно в ядре. Обновление до 11.0+ удаляет его автоматически;[^sdc-module-removed]
- **Migrate Drupal** и **Migrate Drupal UI** — переноса в контриб не будет. В 12.0 они остаются в ядре пустыми obsolete-заглушками: установить их уже нельзя, а на существующих сайтах обновление само снимет их через post_update. Отдельно отключать их до перехода не нужно — они нужны только для миграции с Drupal 6 и 7;[^migrate-drupal-removed][^migrate-drupal-ui-removed]
- **Backbone.js** и **Underscore.js** — библиотеки удалены из ядра. Если ваш код явно зависит от `core/internal.backbone` или `core/internal.underscore`, добавьте библиотеку самостоятельно или замените её.[^backbone-underscore-removed]

::: note [Проверьте зависимости перед удалением]
Если установленный модуль зависит от устаревшего модуля ядра, тот будет включён. Чтобы использовать контриб-версию, её нужно явно подключить через Composer — удалять модуль ядра не требуется. Проверить зависимости можно на странице «Расширения» или в `dependencies` файла `*.info.yml`.

Префикс проекта в зависимости замене не мешает: Drupal сопоставляет зависимости по машинному имени модуля, поэтому `drupal:contact` удовлетворяется контриб-версией `contact`.
:::

### Обновление до Drupal 12

Перед обновлением проверьте:

- резервная копия сделана;
- окружение соответствует системным требованиям;
- ядро обновлено до 11.5, все обновления выполнены;
- сторонние расширения совместимы с Drupal 12 или удалены;
- модули и темы, удалённые из ядра (Ban, Contact, Field Layout, History, Migrate Drupal, Migrate Drupal UI), отключены или заменены контриб-версиями — см. раздел «Удалённые из ядра расширения»;
- в собственном коде не осталось ошибок из категорий «Fix now with rector» и «Fix now manually»;
- `upgrade_status` отключён.

Обновите зависимости:

```bash
composer require 'drupal/core-recommended:~12.0.0' 'drupal/core-composer-scaffold:~12.0.0' 'drush/drush:^15' --no-update
composer require --dev 'drupal/core-dev:~12.0.0' --no-update
composer update --dry-run
composer update --with-all-dependencies
```

Если в проекте используется `drupal/core-project-message` (он входит в `drupal/recommended-project`), обновите и его: `composer require 'drupal/core-project-message:~12.0.0' --no-update`. Этот пакет только выводит сообщение после установки — добавлять его туда, где его нет, не нужно.

`~12.0.0` разрешает только патчи 12.0.x. В примере указана пара для 11.5; если вы обновляетесь с 11.6, замените её на `~12.1.0`, с 11.7 — на `~12.2.0`.

`^12` разрешит любую 12.x, включая миноры, вышедшие позже. Каждая 12.x содержит хуки обновления начиная со своей пары 11.x, поэтому переход с 11.5 сразу на 12.2 пропустит обновления 11.6 и 11.7. Для перехода фиксируйте пару (`~12.0.0`), а на `^12` можно перейти после успешного обновления.

Версию ядра задаёт либо `drupal/core`, либо `drupal/core-recommended` — но не оба сразу: у `core-recommended` своя точная версия ядра, и дублирующее требование начнёт с ним расходиться. Официальная инструкция рекомендует `core-recommended`, поэтому явный `drupal/core` нужно удалить: `composer remove drupal/core --no-update`.

Drush 15 совместим и с Drupal 11.5, и с 12, поэтому поставить его можно ещё до перехода на Drupal 12. Ветка Drush 14 так и не будет выпущена: её оставили только для тех, кому нужно сохранить обнаружение Drush-команд контриба после обновления, и поддержки у неё нет.[^drush-15] На момент публикации вышел только `15.0.0-rc1` — если стабильного релиза ещё нет, добавьте флаг стабильности: `drush/drush:^15@rc`.

::: warning [Drush 15 меняет точку входа]
Drush 15 не поставляет обёртку `drush`: его команды регистрируются в консольном приложении ядра `dr` (`vendor/bin/dr`), которое появилось в Drupal 11.4.[^dr-cli] Вместе с обёрткой уходят site aliases, файлы `drush.yml`, обнаружение Drush-команд в контрибе и собственных модулях, а также часть редко используемых команд — `sql:sync`, `core:rsync`, `migrate:*`, `generate`, `views:*`.

Команды ниже вызываются через `dr`. Часть этих команд приходит из ядра (`cache:rebuild`, `config:export`, `cron`), часть — из Drush 15 (`updatedb`, `config:status`, `watchdog:tail`), без Drush их не будет.
:::

Затем выполните обновление базы данных, экспортируйте изменения в конфигурациях и пересоберите кеш:

```bash
dr updatedb:status
dr updatedb
dr config:export -y
dr cache:rebuild
```

### После обновления

- Проверьте «Отчёты» → «Отчёт о состоянии»: не должно остаться ошибок `Unresolved dependency` и предупреждений об obsolete/deprecated расширениях.
- Сравните активную конфигурацию с экспортированной (`dr config:status`), затем просмотрите diff экспорта в git (`git diff`). Часть изменений ожидаема: например, при обновлении с 11.4 и раньше появится diff в форматах Filter HTML — `allowed_html` теперь хранится отсортированным. Главная страница при обновлении не меняется: `/admin/welcome` — значение по умолчанию только для новых установок стандартного профиля.
- Если вы поддерживаете собственный `robots.txt`, проверьте правила для `/search/`, `/search?` и их вариантов через `index.php`. В поставляемом с ядром файле этих строк больше нет: они появились в 11.4.0 и удалены в 12 вместе с модулем Search. Если вы перешли на contrib-модуль Search, правила нужно вернуть вручную; при другом поиске или его отсутствии они, скорее всего, лишние.[^robots-search-removed]
- Прогоните тесты. Релизные пакеты ядра больше не содержат тесты, поэтому для тестов против тегированного релиза ставьте `drupal/core` из исходников: `composer config --global preferred-install.drupal/core source` (настройка действует на все проекты пользователя на машине; в CI выполните её в том же джобе до `composer install`). Остальные пакеты остаются на dist — в отличие от `composer install --prefer-source`, который клонирует всё.[^core-releases-no-tests]
- Прогоните крон и посмотрите свежие записи лога: `dr cron`, затем `dr watchdog:tail`. Ошибки из cron-хуков — например, обращение к сервису или функции удалённого модуля — попадают в watchdog. Если же включённый модуль отсутствует в кодовой базе целиком, `dr cron` упадёт уже на бутстрапе с ошибкой про `.info.yml`, и в watchdog ничего не будет.

[^drupal-11-5-release]: [Drupal 11.5.0](https://www.drupal.org/project/drupal/releases/11.5.0). _Релизы Drupal._ Не опубликовано на момент выхода материала.
[^drupal-12-release]: [Drupal 12.0.0](https://www.drupal.org/project/drupal/releases/12.0.0). _Релизы Drupal._ Не опубликовано на момент выхода материала.
[^hook-depends-on-module]: [HookDependsOnModule attribute allows to conditionally register hooks](https://www.drupal.org/node/3548805). _История изменений Drupal Core_. Дата обращения: 2026-06-16.
[^promoted-to-front-page-renamed]: ['Promoted to front page' terminology changed to 'Promoted'](https://www.drupal.org/node/3593641). _История изменений Drupal Core_. Дата обращения: 2026-06-10.
[^user-login-cli-command]: [Add user:login console command](https://git.drupalcode.org/project/drupal/-/commit/761f8a859d3f1b61572571d6caee408a79318d48). _Коммит в репозитории Drupal Core_.
[^telephone-module-deprecated]: [Telephone module is deprecated](https://www.drupal.org/node/3601472). _История изменений Drupal Core_. Дата обращения: 2026-06-24.
[^settings-tray-deprecated]: [Settings Tray is deprecated](https://www.drupal.org/node/3616220). _История изменений Drupal Core_. Дата обращения: 2026-08-18.
[^shortcut-module-deprecated]: [The Shortcut module is deprecated](https://www.drupal.org/node/3578141). _История изменений Drupal Core_. Дата обращения: 2026-08-24.
[^navigation-shortcuts-block-deprecated]: [NavigationShortcutsBlock is deprecated](https://www.drupal.org/node/3587759). _История изменений Drupal Core_. Дата обращения: 2026-08-18.
[^installer-extension-list-deprecated]: [Installer-specific extension list implementations are deprecated](https://www.drupal.org/node/3577846). _История изменений Drupal Core_. Дата обращения: 2026-08-18.
[^locale-submit-callbacks-deprecated]: [Locale submit callbacks have been deprecated](https://www.drupal.org/node/3595086). _История изменений Drupal Core_. Дата обращения: 2026-06-24.
[^locale-functions-deprecated]: [Several locale functions have been deprecated](https://www.drupal.org/node/3616293). _История изменений Drupal Core_. Дата обращения: 2026-08-27.
[^tags-vocabulary-removed-standard]: [The standard install profile and recipe does not include the tags vocabulary anymore](https://www.drupal.org/node/3606438). _История изменений Drupal Core_. Дата обращения: 2026-07-27.
[^php-attributes-form-route-discovery]: [PHP Attributes can be used for Form route definition and discovery](https://www.drupal.org/node/3585342). _История изменений Drupal Core_. Дата обращения: 2026-07-13.
[^truncate-query-execution-void]: [Truncate implements QueryExecutionVoidInterface](https://www.drupal.org/node/3569194). _История изменений Drupal Core_. Дата обращения: 2026-07-13.
[^install-profile-auto-uninstall]: [Install profiles can opt into being automatically uninstalled](https://www.drupal.org/node/3605597). _История изменений Drupal Core_. Дата обращения: 2026-07-13.
[^chained-fast-backend-no-invalidate-on-miss]: [Don't invalidate the entire fast backend on persistent backend cache misses](https://www.drupal.org/project/drupal/issues/3588547). _Задача на Drupal.org_. Дата обращения: 2026-07-13.
[^hook-discovery-ignore-directories]: [Hook discovery now respects file_scan_ignore_directories setting](https://www.drupal.org/node/3608804). _История изменений Drupal Core_. Дата обращения: 2026-07-13.
[^sdc-prop-object-type-removed]: [object JSON schema type is no longer added to every SDC prop](https://www.drupal.org/node/3589343). _История изменений Drupal Core_. Дата обращения: 2026-07-13.
[^status-messages-aria-roles]: [Status messages now use ARIA live region roles instead of the contentinfo landmark](https://www.drupal.org/node/3614882). _История изменений Drupal Core_. Дата обращения: 2026-08-13.
[^js-aggregation-header-dependency-fix]: [JS aggregation returns 400 for libraries loaded in the header only as dependencies](https://www.drupal.org/project/drupal/issues/3614911). _Задача на Drupal.org_. Дата обращения: 2026-08-24.
[^symfony-deprecations-helper-deprecated]: [SYMFONY_DEPRECATIONS_HELPER environment variable is deprecated](https://www.drupal.org/node/3594014). _История изменений Drupal Core_. Дата обращения: 2026-07-27.
[^class-resolver-return-typehint]: [Return the correct typehint when Drupal::classResolver() is called with a class string](https://www.drupal.org/project/drupal/issues/3606411). _Задача на Drupal.org_. Дата обращения: 2026-07-27.
[^param-converter-route-requirement]: [Param convertor can add a route requirement for the parameter](https://www.drupal.org/node/3582454). _История изменений Drupal Core_. Дата обращения: 2026-07-27.
[^kernel-test-route-attribute]: [Kernel test classes can define their own routes using the Route attribute](https://www.drupal.org/node/3605544). _История изменений Drupal Core_. Дата обращения: 2026-07-27.
[^htmx-methods-deprecated]: [Deprecate \Drupal\Core\Htmx\Htmx methods](https://www.drupal.org/project/drupal/issues/3607711). _Задача на Drupal.org_. Дата обращения: 2026-07-27.
[^module-inc-deprecated]: [module.inc, module_set_weight and module_config_sort are deprecated](https://www.drupal.org/node/3595653). _История изменений Drupal Core_. Дата обращения: 2026-07-27.
[^drupal-static-deprecated]: [Use of drupal_static() and drupal_static_reset() is deprecated](https://www.drupal.org/node/2661204). _История изменений Drupal Core_. Дата обращения: 2026-12-05.
[^twig-cs-fixer-adopted]: [Adopt vincentlanglet/twig-cs-fixer for Twig coding standards](https://www.drupal.org/project/drupal/issues/3284817). _Задача на Drupal.org_. Дата обращения: 2026-07-27.
[^install-profile-recipes]: [Install profiles can list recipes to apply automatically](https://www.drupal.org/node/3612237). _История изменений Drupal Core_. Дата обращения: 2026-07-27.
[^system-actions-role-no-longer-auto-created]: [System actions for adding/removing roles are no longer created via hook_ENTITY_TYPE_insert()](https://www.drupal.org/node/3522105). _История изменений Drupal Core_. Дата обращения: 2026-08-18.
[^pdo-trait-deprecated]: [pdoToFetchAs, clientFetchColumn, clientFetchObject, clientQueryString, \$fetchModeLiterals from PdoTrait are deprecated](https://www.drupal.org/node/3611848). _История изменений Drupal Core_. Дата обращения: 2026-07-27.
[^insert-execute-deprecated]: [The base class implementation of Insert::execute() is deprecated](https://www.drupal.org/node/3612421). _История изменений Drupal Core_. Дата обращения: 2026-07-27.
[^load-multiple-cardinality-smaller-result]: [Load multiple cardinality fields with a smaller result set](https://www.drupal.org/project/drupal/issues/3608184). _Задача на Drupal.org_. Дата обращения: 2026-07-27.
[^stub-pdo-deprecated]: [StubPDO is deprecated](https://www.drupal.org/node/3611435). _История изменений Drupal Core_. Дата обращения: 2026-07-27.
[^file-storage-factory-deprecated]: [\Drupal\Core\Config\FileStorageFactory is deprecated](https://www.drupal.org/node/3586484). _История изменений Drupal Core_. Дата обращения: 2026-07-28.
[^yaml-php-const-support]: [Support for enums and PHP constants in YAML files](https://www.drupal.org/node/3403883). _История изменений Drupal Core_. Дата обращения: 2026-07-28.
[^lock-proxy-classes-removed]: [Remove lazy declaration and proxy class for lock services](https://www.drupal.org/project/drupal/issues/3613241). _Задача на Drupal.org_. Дата обращения: 2026-07-28.
[^csrf-check-methods-property]: [Outdated _method requirement in CsrfRequestHeaderAccessCheck::applies()](https://www.drupal.org/project/drupal/issues/3585886). _Задача на Drupal.org_. Дата обращения: 2026-07-28.
[^transaction-explicit-commit]: [All transactions in core are converted to use explicit ::commitOrRelease(), implicit commit-on-destruct is deprecated](https://www.drupal.org/node/3524461). _История изменений Drupal Core_. Дата обращения: 2026-08-05.
[^stylelint-all-css-units]: [Allow all modern CSS units in our stylelint](https://www.drupal.org/project/drupal/issues/3601321). _Задача на Drupal.org_. Дата обращения: 2026-08-05.
[^selenium-chrome-133]: [Update to selenium/standalone-chrome:133](https://www.drupal.org/project/drupal/issues/3515403). _Задача на Drupal.org_. Дата обращения: 2026-08-05.
[^database-schema-definition]: [Database Schema Definitions added to replace array-based structure](https://www.drupal.org/node/3557405). _История изменений Drupal Core_. Дата обращения: 2026-08-05.
[^schema-column-private-constructor]: Конструктор `Column::__construct()` объявлен `private`: [Column.php, строка 79](https://git.drupalcode.org/project/drupal/-/blob/11.5.0-rc1/core/lib/Drupal/Core/Database/SchemaDefinition/Column.php#L79). Актуально на 11.5.0-rc1. _Репозиторий Drupal Core_. Дата обращения: 2026-12-05.
[^admin-theme-auto-dark-mode]: [Change default to auto for light/dark mode](https://www.drupal.org/project/drupal/issues/3604071). _Задача на Drupal.org_. Дата обращения: 2026-08-05.
[^library-before-after-ordering]: [Core library definitions support before/after ordering](https://www.drupal.org/node/3467489). _История изменений Drupal Core_. Дата обращения: 2026-08-06.
[^library-aggregate-target]: [Library definitions support specifying aggregate targets](https://www.drupal.org/node/3585548). _История изменений Drupal Core_. Дата обращения: 2026-12-05.
[^upsert-update-expression]: [Upsert can specify custom expressions for the update case](https://www.drupal.org/node/3607708). _История изменений Drupal Core_. Дата обращения: 2026-08-05.
[^spl-object-hash-replaced]: [replace usage of spl_object_hash() with spl_object_id()](https://www.drupal.org/project/drupal/issues/3616553). _Задача на Drupal.org_. Дата обращения: 2026-08-18.
[^cacheable-metadata-no-discard]: [Add #[NoDiscard] to CacheableMetadata::merge()](https://www.drupal.org/project/drupal/issues/3575492). _Задача на Drupal.org_. Дата обращения: 2026-08-18.
[^pgsql-truncate-in-transaction]: [PostgreSQL truncate queries now emit TRUNCATE inside transactions](https://www.drupal.org/node/3615246). _История изменений Drupal Core_. Дата обращения: 2026-08-18.
[^prewarm-caches-installer]: [Prewarm caches on the last step of the installer](https://www.drupal.org/project/drupal/issues/3603213). _Задача на Drupal.org_. Дата обращения: 2026-08-05.
[^connection-open-sensitive-parameter]: [Connection::open() should have SensitiveParameter](https://www.drupal.org/project/drupal/issues/3582506). _Задача на Drupal.org_. Дата обращения: 2026-08-18.
[^htaccess-package-lock-json]: [Drupal's .htaccess now blocks HTTP access to package-lock.json](https://www.drupal.org/node/3614259). _История изменений Drupal Core_. Дата обращения: 2026-08-05.
[^yaml-cache-collector-discovery-tasks]: [Use YamlCacheCollectorDiscovery for links, tasks, and actions](https://www.drupal.org/project/drupal/issues/3593485). _Задача на Drupal.org_. Дата обращения: 2026-08-05.
[^update-fetch-http-fallback-deprecated]: [update_fetch_with_http_fallback setting is deprecated](https://www.drupal.org/node/3591920). _История изменений Drupal Core_. Дата обращения: 2026-08-05.
[^theme-file-extension-deprecated]: [.theme file extensions have been deprecated](https://www.drupal.org/node/3581222). _История изменений Drupal Core_. Дата обращения: 2026-08-13.
[^route-title-attribute]: [Route attributes support a top level "title" property](https://www.drupal.org/node/3614321). _История изменений Drupal Core_. Дата обращения: 2026-08-13.
[^route-title-stringable]: [Route.php, строка 108](https://git.drupalcode.org/project/drupal/-/blob/11.5.x/core/lib/Drupal/Core/Routing/Attribute/Route.php#L108) принимает `\Stringable`, но лишь записывает значение в `defaults['_title']` ([строка 113](https://git.drupalcode.org/project/drupal/-/blob/11.5.x/core/lib/Drupal/Core/Routing/Attribute/Route.php#L113)). [TitleResolver.php, строка 67](https://git.drupalcode.org/project/drupal/-/blob/11.5.x/core/lib/Drupal/Core/Controller/TitleResolver.php#L67) отдельно обрабатывает только `TranslatableMarkup` и его наследников, а всё остальное передаёт в `t()` ([строка 91](https://git.drupalcode.org/project/drupal/-/blob/11.5.x/core/lib/Drupal/Core/Controller/TitleResolver.php#L91)), который создаёт `TranslatableMarkup`. Конструктор `TranslatableMarkup` ожидает `string` и на объекте с `__toString()` бросает `InvalidArgumentException` ([строка 127](https://git.drupalcode.org/project/drupal/-/blob/11.5.x/core/lib/Drupal/Core/StringTranslation/TranslatableMarkup.php#L127)). То есть падение — следствие того, что `\Stringable` попадает в API, рассчитанный только на строку. В 12.0.x логика та же, но номера строк в `TitleResolver` другие. Актуально на 11.5.x (проверено 2026-12-06). _Репозиторий Drupal Core_.
[^phpunit-skip-attribute]: [PHPUnit test methods can be set to be skipped by applying Skip attribute](https://www.drupal.org/node/3615361). _История изменений Drupal Core_. Дата обращения: 2026-08-13.
[^static-cache-not-loaded-entities]: [Static cache entities that aren't loaded](https://www.drupal.org/project/drupal/issues/3587565). _Задача на Drupal.org_. Дата обращения: 2026-08-05.
[^options-allowed-values-deprecated]: [The options_allowed_values() and _options_values_in_use() functions have been deprecated](https://www.drupal.org/node/3572185). _История изменений Drupal Core_. Дата обращения: 2026-08-13.
[^jquery-form-reset-removed]: [jQuery().resetForm() function removed](https://www.drupal.org/node/3613606). _История изменений Drupal Core_. Дата обращения: 2026-08-13.
[^route-subscriber-build-routes]: [RouteSubscriberBase can define routes as well as alter them](https://www.drupal.org/node/3613489). _История изменений Drupal Core_. Дата обращения: 2026-08-27.
[^link-field-validation-messages]: [Link field validation constraints are more specific and provides enough detail to editors](https://www.drupal.org/node/3614626). _История изменений Drupal Core_. Дата обращения: 2026-08-27.
[^status-page-db-connections]: [Show all DB Connections on Status Page](https://www.drupal.org/project/drupal/issues/345747). _Задача на Drupal.org_. Дата обращения: 2026-08-27.
[^allowed-html-sorted-config]: [Filters now store the allowed_html setting as a sorted string for better diffs](https://www.drupal.org/node/2884686). _История изменений Drupal Core_. Дата обращения: 2026-08-27.
[^update-registry-memory-cache]: [UpdateRegistry now caches discovered extensions and the constructor has changed](https://www.drupal.org/node/3618917). _История изменений Drupal Core_. Дата обращения: 2026-08-27.
[^locale-underscore-functions-deprecated]: [Several underscore locale functions have been deprecated](https://www.drupal.org/node/3619103). _История изменений Drupal Core_. Дата обращения: 2026-08-27.
[^uploaded-files-extractor]: [New service UploadedFilesExtractor added to extract the uploaded files from file field](https://www.drupal.org/node/3591900). _История изменений Drupal Core_. Дата обращения: 2026-08-27.
[^theme-settings-php-deprecated]: [theme-settings.php for hook_form_system_theme_settings_alter() has been deprecated](https://www.drupal.org/node/3587273). _История изменений Drupal Core_. Дата обращения: 2026-08-27.
[^instant-queue-runner]: [Instant queue runner and QueueProcessTrait](https://www.drupal.org/node/3617082). _История изменений Drupal Core_. Дата обращения: 2026-08-28.
[^debounce-cancel]: [A "cancel" method has been added to Drupal.debounce](https://www.drupal.org/node/3619513). _Change record for #3472624_. Дата обращения: 2026-09-04.
[^user-login-logout-deprecated]: [user_logout() and user_login_finalize() are deprecated](https://www.drupal.org/node/3379194). _Change record for #2012976_. Дата обращения: 2026-09-04.
[^file-storage-factory-getsync-replaced]: [FileStorageFactory::getSync() replaced with ::get()](https://www.drupal.org/node/3610720). _Change record for #3591680_. Дата обращения: 2026-09-04.
[^admin-compact-mode-frontend]: [Admin compact mode logic has been moved to the frontend](https://www.drupal.org/node/3588109). _Change record for #3584347_. Дата обращения: 2026-09-04.
[^text-with-summary-deprecated]: [Text with summary plugin is deprecated](https://www.drupal.org/node/3568381). _Change record for #3549134_. Дата обращения: 2026-09-04.
[^update-module-functions-deprecated]: [Functions in update.module have been deprecated](https://www.drupal.org/node/3592959). _Change record for #3580703_. Дата обращения: 2026-09-04.
[^user-picture-enabled-deprecated]: [user_picture_enabled is now deprecated](https://www.drupal.org/node/3619932). _Change record for #3151555_. Дата обращения: 2026-09-04.
[^value-callback-callable-resolver]: [#value_callback now resolved through the callable resolver](https://www.drupal.org/node/3618727). _Change record for #3616645_. Дата обращения: 2026-09-04.
[^user-creation-email-default]: [Manual user creation now emails users by default](https://www.drupal.org/node/3569591). _Change record for #3481627_. Дата обращения: 2026-09-04.
[^locale-constants-deprecated]: [Global constants in locale module are deprecated](https://www.drupal.org/node/3568156). _Change record for #2831617_. Дата обращения: 2026-09-04.
[^file-upload-functions-deprecated]: [file_managed_file_save_upload() and _file_save_upload_from_form() are deprecated and replaced with a service](https://www.drupal.org/node/3382414). _Change record for #3375423_. Дата обращения: 2026-09-04.
[^test-different-language-trait]: [It should be easier to test Drupal in a different language](https://www.drupal.org/project/drupal/issues/3613629). _Задача на Drupal.org_. Дата обращения: 2026-09-04.
[^performance-test-metrics-by-name]: [Performance tests can now store expected metrics and queries in separate files and update them](https://www.drupal.org/node/3618676). _Change record for #3618432_. Дата обращения: 2026-09-04.
[^pgsql-like-cast-deprecated]: [PostgreSQL type-casting of fields in raw SQL with LIKE and regex operators is deprecated](https://www.drupal.org/node/3615418). _Change record for #3615415_. Дата обращения: 2026-09-04.
[^search-module-deprecated]: [Search module is deprecated](https://www.drupal.org/node/3616233). _Change record for #3565781_. Дата обращения: 2026-09-04.
[^config-entity-load-override-free]: [ConfigEntityBase now has static helpers for loadOverrideFree and loadMultipleOverrideFree](https://www.drupal.org/node/3620269). _Change record for #3620216_. Дата обращения: 2026-09-04.
[^update-compare-functions-deprecated]: [Functions in update.compare.inc are deprecated](https://www.drupal.org/node/3587768). _Change record for #3580705_. Дата обращения: 2026-09-04.
[^user-role-permissions-deprecated]: [user_role_grant_permissions(), user_role_revoke_permissions() and user_role_change_permissions() are deprecated](https://www.drupal.org/node/3348027). _Change record for #2025089_. Дата обращения: 2026-09-07.
[^mark-future-update-equivalent]: [MarkFutureUpdateEquivalent attribute added to register equivalent updates on site install](https://www.drupal.org/node/3572245). _История изменений Drupal Core_. Дата обращения: 2026-09-08.
[^search-user-plugin-moved]: [User search plugin user_search has been moved to sub-module Search User in Search](https://www.drupal.org/node/3590230). _История изменений Drupal Core_. Дата обращения: 2026-09-08.
[^extension-install-command]: [Add a module and theme install command](https://www.drupal.org/project/drupal/issues/3594334). _Задача на Drupal.org_. Дата обращения: 2026-09-08.
[^user-cancel-functions-deprecated]: [Several user functions have been deprecated.](https://www.drupal.org/node/3620934). _История изменений Drupal Core_. Дата обращения: 2026-09-09.
[^locale-get-plural-deprecated]: [locale_get_plural() is deprecated, replaced by PluralIndexInterface service](https://www.drupal.org/node/3590542). _История изменений Drupal Core_. Дата обращения: 2026-09-09.
[^views-invalidate-cache-deprecated]: [`views_invalidate_cache()` is deprecated in favour of `Views::invalidateCache()`](https://www.drupal.org/node/3584050). _CR описывает устаревание функции и новый метод `::postSave()` для плагинов Views._ Дата обращения: 2026-09-10.
[^db-schema-generated-columns]: [Database Schema Definition API now supports creation of generated columns](https://www.drupal.org/node/3389683). _Change record for #3586688._ Дата обращения: 2026-09-16.
[^update-inc-deprecated]: [All update_* functions in update.inc are deprecated](https://www.drupal.org/node/3013060). _История изменений Drupal Core_. Дата обращения: 2026-09-16.
[^user-member-for-deprecated]: [The User entity 'member_for' extra field is deprecated](https://www.drupal.org/node/3611943). _История изменений Drupal Core_. Дата обращения: 2026-09-16.
[^design-tokens-api]: [New API for Design Tokens and CSS variables](https://www.drupal.org/node/3622344). _История изменений Drupal Core_. Дата обращения: 2026-09-16.
[^tokens-json-yaml]: JSON является подмножеством YAML, поэтому JSON-документ в файле `.tokens.yml` — не ошибка: ядро разбирает его через Symfony YAML. В тестовом модуле ядра `design_tokens_test` (11.5.x) токены хранятся именно в JSON-виде.
[^installer-get-modules-themes]: [getModulesToInstall() and getThemesToInstall() added to the installer interfaces](https://www.drupal.org/node/3623057). _История изменений Drupal Core_. Дата обращения: 2026-09-16.
[^toolbar-module-deprecated]: [Toolbar is deprecated](https://www.drupal.org/node/3616232). _История изменений Drupal Core_. Дата обращения: 2026-09-16.
[^drupal-attach-tabledrag-deprecated]: [drupal_attach_tabledrag() is deprecated](https://www.drupal.org/node/3035565). _История изменений Drupal Core_. Дата обращения: 2026-09-21.
[^views-numeric-filter-labels]: [Minimum and Maximum labels are now configurable in Views Numeric-based Filters like Dates](https://www.drupal.org/node/3560313). _История изменений Drupal Core_. Дата обращения: 2026-09-21.
[^olivero-theme-deprecated]: [Olivero theme is deprecated](https://www.drupal.org/node/3623805). _История изменений Drupal Core_. Дата обращения: 2026-09-21.
[^admin-theme-stable]: [Remove 'lifecycle: experimental' from Admin's info.yml](https://www.drupal.org/project/drupal/issues/3624359). _Задача на Drupal.org_. Дата обращения: 2026-09-21.
[^claro-theme-deprecated]: [Claro theme is deprecated](https://www.drupal.org/node/3623824). _История изменений Drupal Core_. Дата обращения: 2026-09-21.
[^drupal-12-system-requirements]: [Announcing Drupal 12.0.0 platform requirements](https://www.drupal.org/about/core/blog/announcing-drupal-1200-platform-requirements). _Блог разработчиков Drupal_. Дата обращения: 2026-01-15.
[^php-8-5-requirement]: [[12.x] Require PHP 8.5](https://www.drupal.org/project/drupal/issues/3537713). _Задача на Drupal.org_. Дата обращения: 2026-02-01.
[^percona-removed]: [MySQL no longer recommended and remove Percona](https://www.drupal.org/project/drupal/issues/3478097) (MySQL больше не помечается как рекомендуемая, но остаётся поддерживаемой). _Задача на Drupal.org_. Дата обращения: 2026-02-03.
[^field-layout-removed]: [The Field Layout module is removed](https://www.drupal.org/node/3571611). _История изменений Drupal Core_. Дата обращения: 2026-02-05.
[^history-removed]: [The History module is removed](https://www.drupal.org/node/3570700). _История изменений Drupal Core_. Дата обращения: 2026-02-11.
[^ban-removed]: [The Ban module is removed](https://www.drupal.org/node/3574837). _История изменений Drupal Core_. Дата обращения: 2026-02-24.
[^allow-authorize-operations-deprecated]: [The 'allow_authorize_operations' setting is deprecated](https://www.drupal.org/node/3571399). _История изменений Drupal Core_. Дата обращения: 2026-02-26.
[^contact-removed]: [The Contact module is removed](https://www.drupal.org/node/3573486). _История изменений Drupal Core_. Дата обращения: 2026-02-26.
[^sequences-table-removed]: [Drop sequences table in Drupal 12](https://www.drupal.org/project/drupal/issues/3335756). _Задача на Drupal.org_. Дата обращения: 2026-02-26.
[^migrate-drupal-ui-removed]: [The Migrate Drupal UI module is removed](https://www.drupal.org/node/3576114). _История изменений Drupal Core_. Дата обращения: 2026-03-03.
[^migrate-drupal-removed]: [The Migrate Drupal module is removed](https://www.drupal.org/node/3576115). _История изменений Drupal Core_. Дата обращения: 2026-03-03.
[^symfony-8-update]: [Update to Symfony 8](https://www.drupal.org/project/drupal/issues/3570077).
[^symfony-8-1-update]: [Update to Symfony 8.1](https://www.drupal.org/project/drupal/issues/3588847). _Задача на Drupal.org_. Дата обращения: 2026-07-28.
_Задача на Drupal.org_. Дата обращения: 2026-03-11.
[^comment-item-interface-constants-deprecated]: [CommentItemInterface constants HIDDEN, OPEN and CLOSED are deprecated](https://www.drupal.org/node/3547362).
_История изменений Drupal Core_. Дата обращения: 2026-03-11.
[^datetimeplus-check-array-protected]: [DateTimePlus::checkArray() is now protected](https://www.drupal.org/node/3577926).
_История изменений Drupal Core_. Дата обращения: 2026-03-12.
[^missing-return-types-detection]: [Tests will report missing return types in Drupal code](https://www.drupal.org/node/3579056).
_История изменений Drupal Core_. Дата обращения: 2026-03-16.
[^cache-tags-invalidator-must-be-used]: [The service created by getContainerWithCacheTagsInvalidator() must be used](https://www.drupal.org/node/3580268). _История изменений Drupal Core_. Дата обращения: 2026-03-22.
[^content-translation-functions-deprecated]: [The content_translation_translate_access() and _content_translation_install_field_storage_definitions() functions are deprecated](https://www.drupal.org/node/3567484). _История изменений Drupal Core_. Дата обращения: 2026-03-22.
[^content-translation-widget-deprecated]: [Functions providing a widget to enable content translation on bundle form are moved to a service](https://www.drupal.org/node/3566911). _История изменений Drupal Core_. Дата обращения: 2026-03-22.
[^user-load-by-deprecated]: [user_load_by_mail() and user_load_by_name() are deprecated](https://www.drupal.org/node/3555936). _История изменений Drupal Core_. Дата обращения: 2026-03-24.
[^entity-field-value-trait]: [Add a getFieldValue() method to bypass typed data overhead for specific use cases](https://www.drupal.org/project/drupal/issues/3574012). _Задача на Drupal.org_. Дата обращения: 2026-03-30.
[^stable9-deprecated]: [Remove the Stable 9 theme](https://www.drupal.org/project/drupal/issues/3586221). _Задача на Drupal.org_. Дата обращения: 2026-07-27.
[^password-argon2id]: [Default password hashing algorithm is now argon2id](https://www.drupal.org/node/3530196). _История изменений Drupal Core_. Дата обращения: 2026-03-30.
[^phpunit-attributes-required]: [Tests with PHPUnit 10 attributes are now required](https://www.drupal.org/node/3581981). _История изменений Drupal Core_. Дата обращения: 2026-03-30.
[^sendmail-from-removed]: [Fallback to sendmail_from ini setting removed](https://www.drupal.org/node/3579264). _История изменений Drupal Core_. Дата обращения: 2026-03-31.
[^field-storage-indexes-validation]: [Add validation to field.storage.*.* indexes](https://www.drupal.org/project/drupal/issues/3512962). _Задача на Drupal.org_. Дата обращения: 2026-04-28.
[^umami-profile-hidden]: [The Umami demonstration profile is now hidden](https://www.drupal.org/node/3587286). _История изменений Drupal Core_. Дата обращения: 2026-04-28.
[^html5-validation-disabled-12]: [HTML5 validation will be disabled in Drupal 12](https://www.drupal.org/node/3537128). _История изменений Drupal Core_. Дата обращения: 2026-04-28.
[^ckeditor5-umd-builds]: [CKEditor 5 uses UMD builds instead of DLL builds](https://www.drupal.org/node/3581531). _История изменений Drupal Core_. Дата обращения: 2026-04-28.
[^video-poster-image]: [Add poster image to HTML5 media videos](https://www.drupal.org/project/drupal/issues/2954834). _Задача на Drupal.org_. Дата обращения: 2026-04-28.
[^avoid-double-schema-query]: [Avoid querying for last installed schema definitions twice](https://www.drupal.org/project/drupal/issues/3587415). _Задача на Drupal.org_. Дата обращения: 2026-04-29.
[^test-requirements-trait-deprecated]: [TestRequirementsTrait is deprecated](https://www.drupal.org/node/3574112). _История изменений Drupal Core_. Дата обращения: 2026-05-12.
[^no-field-items-higher-cardinality]: [New config contraint: NoFieldItemsExistWithHigherCardinality](https://www.drupal.org/node/3516311). _История изменений Drupal Core_. Дата обращения: 2026-05-12.
[^js-translation-files-assets-path]: [JavaScript translation files are now stored in the assets:// path location](https://www.drupal.org/node/3592731). _История изменений Drupal Core_. Дата обращения: 2026-06-10.
[^installer-no-profile-selection]: [The Drupal installer no longer allows you to select a profile in the UI](https://www.drupal.org/node/3595589). _История изменений Drupal Core_. Дата обращения: 2026-06-15.
[^css-optimizer-loadfile-protected]: [CssOptimizer loadFile() Is Now a Protected Function](https://www.drupal.org/node/3600808). _История изменений Drupal Core_. Дата обращения: 2026-06-24.
[^agents-md-llm-guidelines]: [LLM harm reduction in Drupal core contribution, AGENTS.md guidelines](https://www.drupal.org/project/drupal/issues/3585894). _Задача на Drupal.org_. Дата обращения: 2026-06-29.
[^telephone-module-removed]: [The Telephone module is removed](https://www.drupal.org/node/3606383). _История изменений Drupal Core_. Дата обращения: 2026-07-13.
[^settings-tray-removed]: [Remove the Settings Tray module](https://www.drupal.org/project/drupal/issues/3586218). _Задача на Drupal.org_. Дата обращения: 2026-08-18.
[^disallow-weak-hashes]: [Use of md5(), sha1(), crc32() and hash() with weak algorithms is disallowed in Drupal code](https://www.drupal.org/node/3581605). _История изменений Drupal Core_. Дата обращения: 2026-07-13. CR был опубликован заблаговременно — до принятия коммита, из-за чего ошибочно попал в обзор 11.4.
[^cache-contexts-manager-optimize]: [Optimize CacheContextsManager:::convertTokensToKeys()/optimizeTokens()](https://www.drupal.org/project/drupal/issues/3457818). _Задача на Drupal.org_. Дата обращения: 2026-07-27.
[^image-path-flush-style-options-deprecated]: [image_path_flush(), image_style_options() and IMAGE_DERIVATIVE_TOKEN have been deprecated](https://www.drupal.org/node/3567619). _История изменений Drupal Core_. Дата обращения: 2026-07-27.
[^remove-build-parameters-cached-container]: [Strip dot-prefixed build parameters from cached container](https://www.drupal.org/project/drupal/issues/3583125). _Задача на Drupal.org_. Дата обращения: 2026-07-27.
[^sdc-slots-expectations-cardinality]: [SDCs can now declare expectations and cardinality for slots](https://www.drupal.org/node/3582722). _История изменений Drupal Core_. Дата обращения: 2026-07-27.
[^update-11-3-before-12]: [Sites must update to Drupal 11.3.0 or higher before updating to Drupal 12.x](https://www.drupal.org/node/3585783). _История изменений Drupal Core_. Дата обращения: 2026-07-27.
[^views-add-contextual-links-deprecated]: [views_add_contextual_links() has been deprecated](https://www.drupal.org/node/3382344). _История изменений Drupal Core_. Дата обращения: 2026-07-27.
[^standard-profile-homepage-user]: [The default homepage in the standard profile is now /user](https://www.drupal.org/node/3612431). _История изменений Drupal Core_. CR устарел: после #3590882 главная — `/admin/welcome` (проверено по 12.0.x, 2026-12-05).
[^guzzle-8-update]: [Update to Guzzle 8](https://www.drupal.org/project/drupal/issues/3612544). _Задача на Drupal.org_. Дата обращения: 2026-07-27.
[^json-schema-v5-dropped]: [Drop support for justinrainbow/json-schema:^5](https://www.drupal.org/project/drupal/issues/3562477). _Задача на Drupal.org_. Дата обращения: 2026-08-05.
[^demo-views-removed]: [Archive, glossary and recent content block views were removed](https://www.drupal.org/node/3614831). _История изменений Drupal Core_. Дата обращения: 2026-08-05.
[^whos-new-online-views-removed]: [Remove the who's new and who's online views](https://www.drupal.org/project/drupal/issues/3592672). _Задача на Drupal.org_. Дата обращения: 2026-08-18.
[^update-fetch-http-fallback-removed]: [Remove update_fetch_with_http_fallback](https://www.drupal.org/project/drupal/issues/3613344). _Задача на Drupal.org_. Дата обращения: 2026-08-05.
[^entity-definition-test-trait-properties]: [EntityDefinitionTestTrait now declares $entityDefinitionUpdateManager and $state properties](https://www.drupal.org/node/3601134). _История изменений Drupal Core_. Дата обращения: 2026-08-05.
[^testing-profile-no-page-cache]: [Testing profile no longer installs page cache and dynamic page cache](https://www.drupal.org/node/3615554). _История изменений Drupal Core_. Дата обращения: 2026-08-13.
[^shortcut-module-removed]: [Remove the Shortcut module](https://www.drupal.org/project/drupal/issues/3586214). _Задача на Drupal.org_. Дата обращения: 2026-08-27.
[^legacy-hooks-no-include-files]: [Drupal no longer collects legacy hooks outside of the main extension file](https://www.drupal.org/node/3613767). _История изменений Drupal Core_. Дата обращения: 2026-08-27.
[^install-profile-opt-out]: [Install profiles can opt out of being installed](https://www.drupal.org/node/3615565). _История изменений Drupal Core_. Дата обращения: 2026-08-27.
[^install-modules-from-class-property-deprecated]: [FunctionalTestSetupTrait::installModulesFromClassProperty() is deprecated](https://www.drupal.org/node/3616201). _История изменений Drupal Core_. Дата обращения: 2026-08-27.
[^entity-reference-property-hooks]: [Assigning typed data objects to entity or target_id no longer supported](https://www.drupal.org/node/3615589). _История изменений Drupal Core_. Дата обращения: 2026-08-27.
[^drupal-install-system-modules-moved]: [Database driver modules and system module are no longer installed by drupal_install_system()](https://www.drupal.org/node/3615563). _История изменений Drupal Core_. Дата обращения: 2026-08-27.
[^element-info-manager-value-callback]: [ElementInfoManager no longer overwrites a form element's own #value_callback](https://www.drupal.org/node/3619397). _Change record for #3616663_. Дата обращения: 2026-09-04.
[^htmx-v4]: [htmx now uses version 4](https://www.drupal.org/node/3583674). _Change record for #3555916_. Дата обращения: 2026-09-04.
[^pgsql-native-merge]: [PostgreSQL merge query executes as a single native merge query](https://www.drupal.org/node/3615213). _Change record for #3315265_. Дата обращения: 2026-09-04.

[^csslint-eslint-scaffold-removed]: [CSSLint and ESLint configuration files are no longer scaffolded](https://www.drupal.org/node/3621537). _История изменений Drupal Core_. Дата обращения: 2026-09-16.
[^toolbar-module-removed]: [The Toolbar module removed](https://www.drupal.org/node/3623310). _История изменений Drupal Core_. Дата обращения: 2026-09-21.
[^backbone-underscore-removed]: [Remove Backbone.js and Underscore.js, not used in core anymore](https://www.drupal.org/project/drupal/issues/3623843). _Задача на Drupal.org_. Дата обращения: 2026-09-21.
[^olivero-theme-removed]: [The Olivero theme is removed](https://www.drupal.org/node/3624702). _История изменений Drupal Core_. Дата обращения: 2026-09-21.
[^search-module-removed]: [The Search module is removed](https://www.drupal.org/node/3624697). _История изменений Drupal Core_. Дата обращения: 2026-09-21.
[^dangerous-filenames-sanitized]: [Dangerous characters in filenames are replaced](https://www.drupal.org/node/3624076). _История изменений Drupal Core_. Дата обращения: 2026-09-21.
[^claro-theme-removed]: [The Claro theme is removed](https://www.drupal.org/node/3624703). _История изменений Drupal Core_. Дата обращения: 2026-09-21.
[^db-integer-connection-keys-deprecated]: [Using integer values for database connections keys and targets is deprecated](https://www.drupal.org/node/3577925). _История изменений Drupal Core_. Дата обращения: 2026-09-24.
[^core-releases-no-tests]: [Drupal core releases will no longer include tests](https://www.drupal.org/node/3618953). _История изменений Drupal Core_. Дата обращения: 2026-09-24.

[hooks]: ../../../2018/06/28/drupal-8-hooks/article.ru.md
[configuration-schema]: ../../../2018/05/04/drupal-8-configuration-schema/article.ru.md
[drupal-11-4-overview]: ../../06/drupal-11-4-overview/article.ru.md
[drupal-11-3-overview]: ../../../2025/12/08/drupal-11-3/article.ru.md
[drupal-lock]: ../../../2020/04/30/drupal-8-9-lock-and-lock-persistent/article.ru.md
[queue-api]: ../../../2015/11/12/drupal-8-queue-api/article.ru.md
[queue-worker]: ../../../2019/04/21/drupal-8-queue-worker-plugin/article.ru.md

[^transliteration-global-renamed]: [transliteration library global renamed from transliterate to transliteration.transliterate](https://www.drupal.org/node/3625169). _История изменений Drupal Core_. Дата обращения: 2026-10-02.
[^sdc-prop-slot-names-restricted]: [Twig disallows dashes in variable names, so SDC should disallow it in prop names and slots](https://www.drupal.org/project/drupal/issues/3465228). _Задача на Drupal.org_. Дата обращения: 2026-10-02.
[^syndicate-block-config-removed]: [Block configuration for the syndicate block plugin has been removed](https://www.drupal.org/node/3625691). _История изменений Drupal Core_. Дата обращения: 2026-10-06.
[^navigation-top-bar-module-removed]: [Navigation top bar feature flag removed from core](https://www.drupal.org/node/3627750). _История изменений Drupal Core_. Дата обращения: 2026-10-06.
[^trusted-callback-silenced-deprecation]: [TrustedCallbackInterface::TRIGGER_SILENCED_DEPRECATION is deprecated and no longer triggers a deprecation](https://www.drupal.org/node/3627046). _История изменений Drupal Core_. Дата обращения: 2026-10-06.
[^share-environment-kernel-tests]: [Kernel tests can share the test environment](https://www.drupal.org/node/3623403). _История изменений Drupal Core_. Дата обращения: 2026-10-07.
[^query-sleep-wakeup-deprecated]: [Database queries can no longer be serialized](https://www.drupal.org/node/3625908). _История изменений Drupal Core_. Дата обращения: 2026-10-13.
[^container-rebuild-memory-free]: [Always free up old container on rebuild, not only in the installer](https://www.drupal.org/project/drupal/issues/3575642). _Задача на Drupal.org_. Дата обращения: 2026-10-13.
[^profile-extension-deprecated]: [The .profile file extension has been deprecated](https://www.drupal.org/node/3624829). _История изменений Drupal Core_. Дата обращения: 2026-10-13.
[^robots-search-removed]: [robots.txt does not block search pages with query parameters anymore](https://www.drupal.org/node/3627873). _История изменений Drupal Core_. Дата обращения: 2026-10-18.
[^inline-form-errors-template]: [New template added for Inline Form Errors summary](https://www.drupal.org/node/3616489). _История изменений Drupal Core_. Дата обращения: 2026-10-29.
[^sdc-module-removed]: [Remove the sdc module from core](https://www.drupal.org/project/drupal/issues/3410389). _Задача на Drupal.org_. Дата обращения: 2026-11-02.
[^phpstan-level-3]: [PHPStan is bumped to level 3](https://www.drupal.org/node/3441298). _История изменений Drupal Core_. Дата обращения: 2026-11-09.
[^phpstan-prophecy]: [jangregor/phpstan-prophecy was added as a dev-dependency](https://www.drupal.org/node/3441290). _История изменений Drupal Core_. Дата обращения: 2026-11-09.
[^system-base-library-weight]: [System library definitions have been changed for custom weight removal](https://www.drupal.org/node/3635023). _История изменений Drupal Core_. Дата обращения: 2026-11-09.
[^constructor-property-promotion]: [Constructor property promotion across Drupal core](https://www.drupal.org/node/3635267). _История изменений Drupal Core_. Дата обращения: 2026-11-09.
[^module-extension-deprecated]: [The .module file extension has been deprecated](https://www.drupal.org/node/3619765). _История изменений Drupal Core_. Дата обращения: 2026-11-09.
[^tasks-interface-profile]: [There is a new TasksInterface for profiles and hook_install_tasks and hook_install_tasks_alter are deprecated](https://www.drupal.org/node/3623397). _История изменений Drupal Core_. Дата обращения: 2026-10-13.
[^datetimeplus-prepare-format-deprecated]: [DateTimePlus::prepareFormat() is deprecated](https://www.drupal.org/node/3619997). _История изменений Drupal Core_. Дата обращения: 2026-11-13.
[^cache-tags-invalidator-tagged-iterators]: [CacheTagsInvalidator now receives invalidators and cache bins as tagged iterators](https://www.drupal.org/node/3636941). _История изменений Drupal Core_. Дата обращения: 2026-11-13.
[^native-void-return-types]: [Native void return types added to methods previously documented with @return void](https://www.drupal.org/node/3636331). _История изменений Drupal Core_. Дата обращения: 2026-11-23.
[^recommended-php-8-5-13]: [Recommend PHP 8.5.13 on D12](https://www.drupal.org/project/drupal/issues/3639808). _Задача на Drupal.org_. Дата обращения: 2026-11-23.
[^param-conversion-enhancer-priority]: [ParamConversionEnhancer exception subscriber priority changed from 75 to 250](https://www.drupal.org/node/3638840). _История изменений Drupal Core_. Дата обращения: 2026-11-27.
[^ckeditor5-49]: [CKEditor 5 version 49: styling changes and known regressions](https://www.drupal.org/node/3641349). _История изменений Drupal Core_. Дата обращения: 2026-11-27.
[^upgrade-status]: [Upgrade Status](https://www.drupal.org/project/upgrade_status). _Модуль для проверки готовности проекта к мажорному обновлению_. Дата обращения: 2026-11-28.
[^deprecated-extensions-doc]: [Deprecated and obsolete extensions](https://www.drupal.org/node/3223395). _Документация Drupal.org_. Дата обращения: 2026-11-28.
[^replace-deprecated-core-module]: [How to replace a deprecated core module with its contrib version](https://www.drupal.org/node/3223395#s-how-to-replace-a-deprecated-core-module-with-its-contrib-version). _Документация Drupal.org_. Дата обращения: 2026-11-28.
[^upgrade-process-overview]: [Upgrade process overview](https://www.drupal.org/docs/upgrading-drupal/upgrading-drupal/upgrade-process-overview). _Документация Drupal.org_. Дата обращения: 2026-11-28.
[^core-font-inter-library]: [Drupal core provides a shared Inter variable font library](https://www.drupal.org/node/3642246). _История изменений Drupal Core_. Дата обращения: 2026-11-28.
[^psa-2026-11-02]: [Security support for Drupal core minor versions reduced to 8 months - PSA-2026-11-02](https://www.drupal.org/psa-2026-11-02). _Security Advisories_. Дата обращения: 2026-11-29
[^route-cache-query-strings]: [Route lookups with query strings and no results are no longer cached](https://www.drupal.org/node/3619781). _История изменений Drupal Core_. Дата обращения: 2026-11-30.
[^workspace-alias-lookup-performance]: [Alias lookups in a workspace scan the whole path_alias table](https://www.drupal.org/project/drupal/issues/3641665). _Задача на Drupal.org_. Дата обращения: 2026-12-02.
[^workspace-publish-merge-access]: [Add workspace "merge content" & "publish" link access check](https://www.drupal.org/project/drupal/issues/3624074). _Задача на Drupal.org_. Дата обращения: 2026-12-02.
[^symfony-8-2-update]: [Update to Symfony 8.2.0 and remove unhelpful minimum stability test coverage](https://www.drupal.org/project/drupal/issues/3642228). _Задача на Drupal.org_. Дата обращения: 2026-12-02.
[^package-manager-guardrails-removed]: [Remove parts of Package Manager which tend to thwart site owners](https://www.drupal.org/project/drupal/issues/3635625). _Задача на Drupal.org_. Дата обращения: 2026-12-02.
[^eslint-10]: [Drupal core uses ESLint 10 and eslint-plugin-import-x](https://www.drupal.org/node/3643168). _История изменений Drupal Core_. Дата обращения: 2026-12-03.
[^field-config-interface-extends]: [Field's FieldConfigInterface extends Core's FieldConfigInterface](https://www.drupal.org/node/2830227). _История изменений Drupal Core_. Дата обращения: 2026-12-07.
[^deprecated-service-property-trait-versions]: [DeprecatedServicePropertyTrait now supports deprecating service properties in contributed modules](https://www.drupal.org/node/3642994). _История изменений Drupal Core_. Дата обращения: 2026-12-09.
[^drush-15]: [Drush 15: The Doctor will see you now](https://weitzman.github.io/blog/drush-15). _Блог Moshe Weitzman._ Таблица совместимости версий — [на drush.org](https://www.drush.org/15.x/install/#drupal-compatibility). Дата обращения: 2026-12-11.
[^dr-cli]: [dr - Drupal CLI capable of running commands from modules](https://www.drupal.org/node/3584928). _История изменений Drupal Core_. Дата обращения: 2026-12-11.
