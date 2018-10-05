![SiteEdit](https://www.siteedit.ru/skin/img/logo-min.svg)

# Содержание

- [Архитектура](#Архитектура)
- [Меню Структура](#Меню-Структура)
    - [Подменю Редактор шаблона](#Подменю-Редактор-шаблона)
        - [Переменные страницы](#Переменные-страницы)
            - [Обязательные переменные страницы](#Обязательные-переменные-страницы)
        - [Модули](#Модули)
            - [limit (лимит)](#limit-лимит)
            - [offset (смещение)](#offset-смещение)
            - [sort (сортировка)](#sort-сортировка)
            - [filter (фильтрация)](#filter-фильтрация)
            - [search (поиск)](#search-поиск)
        - [URL](#url)
            - [URL с параметрами](#url-с-параметрами)
        - [Переменные разделов](#Переменные-разделов)
        - [Методы разделов](#Методы-разделов)
            - [collection](#collection)
            - [collectionimages](#collectionimages)
            - [groupimages](#groupimages)
        - [Методы шаблонизатора TWIG](#Методы-шаблонизатора-twig)
    - [Подменю Редактор модуля](#Подменю-Редактор-модуля)
        - [Создание модуля](#Создание-модуля)
        - [part (массив переменных текущего раздела)](#part-массив-переменных-текущего-раздела)
        - [handler (ссылка на слушающий метод контроллера)](#handler-ссылка-на-слушающий-метод-контроллера)
        - [HTML](#html)
        - [Контроллер](#Контроллер)
            - [Свойства контроллера](#Свойства-контроллера)
            - [Методы контроллера](#Методы-контроллера)
        - [CSS](#css)
        - [JavaScript](#javascript)
        - [SQL запросы к DB](#sql-запросы-к-db)
        - [MySQL таблицы](#mysql-таблицы)
    - [Системные модули](#Системные-модули)
        - [section.module.php](#sectionmodulephp)
        - [auth.module.php](#authmodulephp)
        - [trigger.module.php](#triggermodulephp)
        - [translite.module.php](#translitemodulephp)
        - [utf8.module.php](#utf8modulephp)
        - [image.module.php](#imagemodulephp)
        - [language.module.php](#languagemodulephp)
        - [macros.module.php](#macrosmodulephp)
        - [trigger.module.php](#triggermodulephp)
    - [Плагины](#Плагины)
        - [plugin_email.class.php](#plugin_emailclassphp)
        - [plugin_capcha.class.php](#plugin_capchaclassphp)
        - [plugin_imagewatermark.class.php](#plugin_imagewatermarkclassphp)
        - [plugin_requests.class.php](#plugin_requestsclassphp)
        - [plugin_sms.class.php](#plugin_smsclassphp)
    - [Примеры](#Примеры)
- [Меню Ресурсы](#Меню-Ресурсы)
- [Меню Страницы](#Меню-Страницы)
- [Меню Разделы](#Меню-Разделы)
- [Меню Изображения](#Меню-Изображения)
- [Меню Заявки](#Меню-Заявки)
- [Меню Пользователи](#Меню-Пользователи)
- [Меню Редактор](#Меню-Редактор)
- [Меню Настройки](#Меню-Настройки)
- [Мультиязычность](#Мультиязычность)

# Архитектура

[**Содержание**](#Содержание)

![](https://downloader.disk.yandex.ru/preview/ee98232f3e64a59fae2b155bd55227038ba7d2e2c2380807cd947c1b707192de/5bb26d71/xzQpX45O2WF8_Z1k5mvpFaf6LMAEW8Ug8WDWvE7d9Y_m6GB3VohQKtYmgMVuj4WIWI9ue72kfGVtCNFawRnm4A%3D%3D?uid=0&filename=SE6_architecture.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=2048x2048)

# Меню Структура

[**Содержание**](#Содержание)

Меню `Структура` определяет внешний вид и функционал сайта.

Компонентами раздела `Структура` являются шаблоны и модули.

![](https://downloader.disk.yandex.ru/preview/ae8b19795ed569553e5f437536ae3fbb5d4b7a4e519e59eb85c9044c4a623ee3/5b9939a9/xzQpX45O2WF8_Z1k5mvpFUlC6FMnC-Q3VCiYuMrUNEQ5eBnEBYASgc4NSiag6DlUgYHKUWYbSvZTMINboSGEbA%3D%3D?uid=0&filename=SE6_menu_structure.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=2048x2048)

## Подменю Редактор шаблона

[**Содержание**](#Содержание)

- добавить: вводится имя шаблона, так же сразу можно создать страницу с этим шаблоном
- удалить
- сохранить
- вставить ссылку: позволяет вставить в код редактора шаблона динамическую ссылку на страницу (что позволяет избавиться от битых ссылок при изменении URL страниц). Имеет синтаксис `{{ url('aservices') }}` - функция динамической ссылки по псевдониму. Имеет структуру `{{ url('<флаг><псевдоним>') }}`

  - `a` - флаг страницы
  - `g` - флаг группы раздела
  - `s` - флаг записи раздела
  - `l` - флаг ссылки
  - Пример:

    ```
    <a href="{{ url('aspecialists') }}">Ссылка</a>
    ```

- вставить модуль

  - Пример:

    ```
    {{ module('preview_card.item') }}
    ```

- селектор шаблона (из созданных)

- растянуть на весь экран

### Переменные страницы

[**Содержание**](#Содержание)

Вставки переменных в код производятся по средству двойных фигурных скобок `{{<переменная>}}`.

_Пример_:

```
<title>Stephania {{ pageTitle }}</title>
```

Присутствуют переменные следующих _типов_:

- _pageTitle_ Заголовок страницы `Новости`
- _metaTitle_ МЕТА-заголовок `Новости`
- _metaKeywords_ Ключевые слова
- _metaDescription_ META-описание
- _url_ массив адреса:

  - _alias_ <флаг><псевдоним страницы> `snews`
  - _this_ адрес `/news/novost-2`
  - _page_ URL страницы `/news`

- _req_ массив запроса:

  - _uri_ адрес запроса `/news/novost-2`
  - _get_ get параметр
  - _post_ post параметр
  - _code_ переменная используемая в ссылки (связан например с кодом записи раздела) `/news/{id}`, `/news/{code}`
  - _page_ URL страницы `/news`

- _section_ ид раздела `38`

- _user_ массив данных авторизованного пользователя

#### Обязательные переменные страницы

[**Содержание**](#Содержание)

- _base_ имя базовой директории
```html
<base href="{{ base }}">
```
- _pageTitle_ имя страницы
```html
<title>{{ pageTitle }}</title>
```
- _metaTitle_ мета имя
```html
<title>Stephania {{ metaTitle }}</title>
```
- _metaKeywords_ ключевые слова
```htnl
<meta name="keywords" content="{{ metaKeywords }}">
```
- _metaDescription_ мета описание
```html
<meta name="description" content="{{ metaDescription }}">
```


### Модули

[**Содержание**](#Содержание)

Вставки модулей в код производятся по средству двойных фигурных скобок `{{<модуль>}}`.

_Пример_:

```
{{ module('banner_block.main', 'home', {'filter':{'groups':{'code':'cat_banners'}}}) }}
```

_Структура_ имеет следующий вид:

```
{{ module(<псевдоним модуля>, <псевдоним раздела>, <аргументы>) }}
```

Модуль принимает следующие _значения_:

- _псевдоним модуля_ [обязательно] `'<имя модуля>.<метод(main, item, group)>'`
- _псевдоним раздела_ [опционально] `'home'` если нет - берет из псевдонима модуля
- _аргументы_ [опционально] `{'limit':1000}` принимает один из:

  - _limit_ {числовое} лимит
  - _offset_ {числовое} смещение
  - _sort_ {массив} сортировка
  - _filter_ {массив} фильтрация записей
  - _search_ {массив} поиск

#### limit (лимит)

[**Содержание**](#Содержание)

_Пример_:

```
'limit':1000
```

Числовое, указывается максимальное количество выводимых записей.

#### offset (смещение)

[**Содержание**](#Содержание)

_Пример_:

```
'offset':5
```

Числовое, указывает смещение (сдвиг) начала вывода на N записей. Другими словами если offset = 5 идет выдача начиная с пятой записи.

#### sort (сортировка)

[**Содержание**](#Содержание)

Массив, определяет порядок сортировки. Передается _Поле_ и _Направление_ (по возрастанию/по убыванию).

_Пример_:

```
'sort': {'field':'name', 'direction':'asc'}
```

Аргумент принимает следующие _значения_:

- _Поле_ `field` принимает одно из следующих значений:

  - `'id'`
  - `'url'`
  - `'name'`
  - `'note'`
  - `'code'`
  - `'date_public'`
  - `'page_title'`
  - `'meta_title'`
  - `'meta_keywords'`
  - `'meta_description'`
  - если _не задано или задано неправильно_ - сортировка идет согласно порядку заданному в списке записей

- _Направление_ `direction` принимает одно из следующих значений:

  - `'asc'` по возрастанию
  - `'desc'` по убыванию

#### filter (фильтрация)

[**Содержание**](#Содержание)

Массив, определяет порядок фильтрации значений. Передается _тип_.

_Пример_:

```
'filter':{'groups':{'code':'cat_banners'}}
```

_Структура_ имеет следующий вид:

```
'filter':{<тип>:{<поле1>:<значение_поля1>, <поле2>:{<значение_поля2.1>, <значение_поля2.2>}, ...}}
```

Аргумент принимает следующие _значения_:

- _groups_ фильтрация по группам записей

  - `'id'`
  - `'code'`
  - `'name'`
  - `'note'`
  - `'page_title'`
  - `'meta_title'`
  - `'meta_keywords'`
  - `'meta_description'`

- _collections_ фильтрация по записям

  - `'id'`
  - `'code'`
  - `'name'`
  - `'url'`
  - `'note'`
  - `'page_title'`
  - `'meta_title'`
  - `'meta_keywords'`
  - `'meta_description`

- _fields_ фильтрация по дополнительным параметрам

  - задается код, который берется из доп. параметров меню `Разделы`

#### search (поиск)

[**Содержание**](#Содержание)

Массив, определяет порядок поиска значений. Передается _поле_, _значение_, _параметр поиска в БД_.

_Пример_:

```
'search': {'field':'name', 'value':'name_unut1', 'sign':'='}
```

Аргумент принимает следующие _значения_:

- _поле_ `field` задается поле поиска. Передается/ются (при нескольких значениях: в строчку через запятую без пробелов `'name,note'`) следующие значения:

  - `'id'`
  - `'url'`
  - `'name'`
  - `'note'`
  - `'code'`
  - `'date_public'`
  - `'page_title'`
  - `'meta_title'`
  - `'meta_keywords'`
  - `'meta_description'`

- _значение_ `value` задается искомое значение

- _параметр поиска в БД_ `sign` задается параметр _SQL_ запроса. Одно из следующих значений:

  - `'LIKE'` устанавливает соответствие символьной строки с шаблоном
  - `'IN'` устанав. соотв. со значением в списке
  - `'='` устанав. соотв. со значением

### URL

[**Содержание**](#Содержание)

Ссылки на страницы устанавливается динамически (что позволяет избавиться от битых ссылок при изменении URL страниц).

_Пример в контексте_:

```
<a href="{{ url('aspecialists') }}">Ссылка</a>
```

_Пример_:

```
{{ url('aservices') }}
```

_Структура_ имеет следующий вид:

```
{{ url('<флаг><псевдоним>') }}
```

_Флаг_ принимает следующие значения:

- `a` - флаг страницы
- `g` - флаг группы раздела
- `s` - флаг записи раздела
- `l` - флаг ссылки

#### URL с параметрами

[**Содержание**](#Содержание)

При вызове страниц можно задавать параметры.

_Пример_:

```
{{ url('snews', {'code':'novost-1'}) }}
```

_Структура_ имеет следующий вид:

```
{{ url(<флаг><псевдоним>, {<аргумент>:<переменная>}) }}
```

_Аргумент_ принимает значения задаваемые в меню `Разделы > Настройки > Задаем родительскую страницу > Шаблон ссылки на страницы записей`:

```
/departments/{code}
```

В данном примере определяется по параметру `code` (поле в БД). Возможные _значения_:

- `id`
- `code`

## Переменные разделов

Вставки переменных разделов в код производятся следующим образом: `{{ part.<переменная раздела> }}`

_Пример_:

```
{{ part.title }}
```

Присутствуют переменные следующих _типов_:

| Переменная      | Тип    | Описание                  |
| --------------- | ------ | ------------------------- |
| **visible**     | bool   | оторажение                |
| **args**        | array  | агрументы                 |
| **title**       | string | заголовок раздела         |
| **groups**      | array  | группы                    |
| **valuesCount** | int    | количество записей        |
| **values**      | array  | список записей            |
| **gvalues**     | array  | список записей с группами |
| **thisgroups**  | string | текущая группа            |
| **groupId**     | int    | id текущей группы         |

## Методы разделов

[**Содержание**](#Содержание)

### collection

[**Содержание**](#Содержание)

Метод предназначен для получения списка коллекций от переданного массива ID (array(id))? например: список ID похожих товаров.

```
{% set items=collection(record.similars) %}
```


### collectionimages

[**Содержание**](#Содержание)

Метод предназначен для получения списка изображений от определенной коллекции (record.id)

```
{% set imageslist=collectionimages(record.id,{'small-size':'100x100','big-size':'500x500'}) %}
```

### groupimages

[**Содержание**](#Содержание)

Метод предназначен для получения списка изображений от выбранной группы

```
{% set imageslist=groupimages(record.id,{'small-size':'100x100','big-size':'500x500'}) %}
```

**Выходные параметры**:
- _массив изображений_
    - _id_ (int) ид изображения
    - _small_ (string)  маленькое фото
    - _big_  (string) большое фото
    - _title_ (string) заголовок фото
    - _alt_ (string)  альтернативный текст фото

## Методы шаблонизатора TWIG

[**Содержание**](#Содержание)

В SE6 используется **TWIG 1.x** - компилирующий обработчик шаблонов с открытым исходным кодом, написанный на языке программирования PHP, информацию по нему легко можно найти в интернете ([на официальном](https://twig.symfony.com/doc/1.x/) или [русско-язычном](https://x-twig.ru/) сайте).

| Метод                    | Описание                                                                                                        | Примеры                                                                                                         |
| ------------------------ | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **attribute**            | можно использовать для доступа к "динамическим" атрибутам переменной                                            | `{{ attribute(object, method) }}`, `{{ attribute(object, method, arguments) }}`, `{{ attribute(array, item) }}` |
| **block**                | когда шаблон наследуется вы можете вывести блок дважды при помощи функции block                                 | `<h1>{{ block('title') }}</h1>`                                                                                 |
| **constant**             | возвращает постоянное значение для заданной строки                                                              | `{{ constant('RSS', date) }}`                                                                                   |
| **cycle**                | выводит массив значений                                                                                         | `{{ cycle(fruits, i) }}`                                                                                        |
| **date**                 | форматирует дату в заданном формате                                                                             | `{{ date("m/d/Y") }}`                                                                                           |
| **dump**                 | вывод значений массива                                                                                          | `{{ dump(part.args) }}`                                                                                         |
| **include**              | включает в себя шаблон и возвращает отображаемое содержимое этого файла                                         | `{% include 'header.html' %}`                                                                                   |
| **max**                  | возвращает наибольшее значение последовательности или набора значений                                           | `{{ max(1, 3, 2) }}`                                                                                            |
| **min**                  | возвращает наименьшее значение последовательности или набора значений                                           | `{{ min(1, 3, 2) }}`                                                                                            |
| **parent**               | Когда шаблон использует наследование, можно отобразить содержимое родительского блока при переопределении блока | `{{ parent() }}`                                                                                                |
| **random**               | возвращает случайное значениеч от передаваемого параметра                                                       | `{{ random(['apple', 'orange', 'citrus']) }} {# вернет 'orange' #}`                                             |
| **range**                | Возвращает список, содержащий арифметическую прогрессию целых чисел                                             | `{% for i in range(0, 3) %}`                                                                                    |
| **source**               | возвращает содержимое шаблона без его изменений                                                                 | `{{ source('template.html') }}`, `{{ source(some_var) }}`                                                       |
| **template_from_string** | template_from_string загружает шаблон из строки                                                                 | `{{ include(template_from_string("Hello {{ name }}")) }}`, `{{ include(template_from_string(page.template)) }}` |

## Подменю Редактор модуля

[**Содержание**](#Содержание)

Раздел по умолчанию свернут, открывается при нажатии на кнопку `Свернуть` (1) (редактор шаблона):

![](https://downloader.disk.yandex.ru/preview/a8cd868158e9b6cb13f70b7c0cbd1950da6392343d7038b8bca898f9ce3029f5/5b9674d2/xzQpX45O2WF8_Z1k5mvpFZp9Fsf2OG2Xo0mDlJNafCMaXr3djD5f1SLzmZjppcFpl3iQU_Smy_VKIh7j-nxtew%3D%3D?uid=0&filename=SE6_module_editor_open.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=1360x669)

Данный раздел отвечает за создание модулей для сайта.

- _добавить модуль_
- _удалить_
- _сохранить_
- _выбрать_ (HTML/Контроллер/CSS/JavaScript)

  - `HTML` - верстка модуля
  - `Контроллер`

    - _main_ - отвечает за вывод текущей страница
    - _item_ - внутренняя страница с содержанием одной записи
    - _group_ - внутренняя страница с содержанием одно (выбранной) группы

  - `CSS` - настройки css для модулей

  - `JavaScript` - скрипты для отображения и работы с Ajax

- _селектор модуля_ (из созданных)

- _растянуть на весь экран_

### Создание модуля

[**Содержание**](#Содержание)

- _Псевдоним модуля_: системное имя модуля для подключения. Имеет структуру `<имя контроллера>.<тип(main, item, group)>` (латинские символы, без пробелов)
- _Описание модуля_: краткое описание для разработчика
- _Выбрать шаблон модуля_: образец готового модуля. Для ознакомления и использования в качестве основы
- _Связать с разделом_: связка модуля с конкретным разделом (данными из меню `Разделы`)

### part (массив переменных текущего раздела)

[**Содержание**](#Содержание)

Данный массив хранит переменные разделов, групп, записей.

- _part_ {массив}

  - _args_ {массив} содержит список переданных аргументов
  - _groups_ {массив} данные по группам

    - _count_ {числовое} количество групп
    - _items_ {массив} значения групп

      - `[0]` {массив} запись 1

        - _id_ {числовое} индетефикатор группы
        - _idSection_ {числовое} индетефикатор раздела
        - _idParent_ {числовое} индетефикатор родителя
        - _name_ {строка} имя
        - _code_ {строка} код
        - _note_ {строка} текст записи (или описание)
        - _pageTitle_ {строка} заголовок страницы
        - _metaTitle_ {строка} мета заголовок страницы
        - _metaKeywords_ {строка} мета ключевые слова
        - _metaDescription_ {строка} мета описание
        - _sort_ {числовое} позиция в списке
        - _updatedAt_ {строка} дата последнего обновления
        - _createdAt_ {строка} дата создания
        - _url_ {строка} адрес

      - `[1]` {массив} запись 2 ...

  - _valuesCount_ {числовое} количество записе

  - _values_ {массив} значения

    - _count_ {числовое} количество значений
    - _items_ {массив} записи

      - `[0]` {массив} запись 1

        - _id_ {числовое} индетефикатор записи
        - _idParent_ {числовое} индетефикатор родителя
        - _idSection_ {числовое} индетефикатор раздела
        - _name_ {строка} имя
        - _code_ {строка} код
        - _url_ {строка} адрес
        - _note_ {строка} текст записи (или описание)
        - _datePublic_ {строка} дата публикации
        - _pageTitle_ {строка} заголовок страницы
        - _metaTitle_ {строка} мета заголовок страницы
        - _metaKeywords_ {строка} мета ключевые слова
        - _metaDescription_ {строка} мета описание
        - _visible_ {логическая} видимость `true` - отображать
        - _sort_ {числовое} позиция в списке
        - _visits_ {числовое} количество просмотров
        - _updatedAt_ {строка} дата последнего обновления
        - _createdAt_ {строка} дата создания
        - _image_ {строка} главное изображение товара
        - _groups_ {массив} категории записи

          - `[0]` {числовое} индетефикатор группы

        - _rating_ {числовое} рейтинг записи

        - _commentsCount_ {числовое} количество коментариев

        - _imagePrev_ {строка} адрес предпоказ-изображения записи

        - _files_ {массив} файлы записи

          - _count_ {числовое} количество файлов
          - _items_ {массив} данные по файлам

            - `[0]` {массив} запись 1

              - _file_ {строка} файл (с указанием расширения)
              - _title_ {строка} название файла
              - _description_ {строка} описание файла
              - _icon_ {строка} ссылка на изображение иконки
              - _url_ {строка} адрес изображения в URL

        - _fields_ {массив} поля

          - _additionalVariable_ код доп. переменной (задается в настройках раздела)

      - `[1]` {массив} запись 2 ...

- _gvalues_ {массив} записи принадлежащие группам

  - `[3]` {массив} индетефикатор группы

    - _items_ {массив} записи

      - `[0]` {массив} запись

        - _id_ {числовое} индетефикатор записи
        - _idParent_ {числовое} индетефикатор родителя
        - _idSection_ {числовое} индетефикатор раздела
        - ... аналогично _part.values.items_ в данном списке

- _thisgroups_ {массив} список подгрупп выбранной группы

  - _items_ {массив} массив данных групп

    - `[3]` {массив} индетефикатор группы

      - _id_ {числовое} индетефикатор группы
      - _idSection_ {числовое} индетефикатор раздела
      - _idParent_ {числовое} индетефикатор родителя
      - _name_ {строка} имя
      - _code_ {строка} код
      - _note_ {строка} текст записи (или описание)
      - _pageTitle_ {строка} заголовок страницы
      - _metaTitle_ {строка} мета заголовок страницы
      - _metaKeywords_ {строка} мета ключевые слова
      - _metaDescription_ {строка} мета описание
      - _sort_ {числовое} позиция в списке
      - _updatedAt_ {строка} дата последнего обновления
      - _createdAt_ {строка} дата создания
      - _url_ {строка} адрес изображения в URL

- _groupId_ {числовое} индетефикатор группы

_Примеры вывода переменных part_:

```html
{% for group in part.thisgroups.items %} // запрос переменных part
    {% for record in part.gvalues[group.id].items %}
        <div id="id-{{ record.id }}" class="block">
            <div class="photo"><a href="{{ record.url }}"><img src="{{ record.image }}" class="image" alt="{{ record.image_alt }}" /></a></div>
            <h2 class="name"><a href="{{ record.url }}">{{ record.name }}</a></h2>
            {% if record.fields.info %} // произвольная переменная
                <p class="info-block">{{ record.fields.info }}</p>
            {% else %}
                <p class="info-block">No info</p>
            {% endif %}
            <div class="description">{{ record.note }}</div>
            <a href="{{ record.url }}" class="btn" >Read more</a>
        </div>
    {% endfor %}
{% endfor %}
```

### handler (ссылка на слушающий метод контроллера)

[**Содержание**](#Содержание)

Содержит динамические URL к методу `handler` текущего модуля. Используется для ассинхронных запросов из _JavaScript_.

Метод `handler` создается в _Контроллере_ модуля. Данный метод позволяет **в любой момент** обратиться к _Контроллеру_ из _JavaScript_.

_Пример подключения метода_ `handler` [HTML]:

```html
<form id="partner-form" action="{{ handler }}" class="normal partner-form">
```

_Пример вызова метода_ `handler` [JavaScript]:

```javascript
$("#partner-form").on('submit', function(e){
    e.preventDefault();
    var form = $(this);
    form.find('.error-message').remove();
    form.find('.success-message').remove();
    form.removeClass('form-with-message');
    $.ajax({
        url: form[0].action, // данный синтаксис указывает на вызов метода handler
        type:"post",
        dataType: 'json',
        data: form.serialize(),
        success:function(data){
            if(data.error){
                form.before('<div class="error-message">'+data.error+'</div>');
                form.addClass('form-with-message');
            }
            else if(data.success){
               form.before('<div class="success-message">'+data.success+'</div>');
               form.addClass('form-with-message');
               grecaptcha.reset();
            }
        },
        error:function(data){
            form.before('<div class="error-message error-message-form">Во время отправки произошла ошибка! Попробуйте позднее.</div>');
            form.addClass('form-with-message');
        }
    });
});
```

_Пример метода_ `handler` [Контроллер]:

```php
public function Handler()
{
    $response = array();

    $email = trim($_REQUEST['email']);
    $phone = trim($_REQUEST['phone']);
    $name = trim($_REQUEST['name']);

    if (!$this->validateName($name)) {
        $response['error'] = 'Необходимо указать имя!';
    }
    elseif (!$this->validateEmail($email)) {
        $response['error'] = 'Необходимо указать корректный email!';
    }
    elseif (!$this->validatePhone($phone)) {
        $response['error'] = 'Необходимо указать корректный номер телефона!';
    }
    elseif (!$this->validateCapcha()) {
        $response['error'] = 'Укажите, что Вы не робот!';
    }
    else {
        $mail = new plugin_emailtemplates();
        $macros = $this->fetchMacros();
        if (!$result = $mail->sendmail('getplan', $macros)) {
            $response['error'] = 'Во время отправки произошла ошибка! Попробуйте позднее.';
        }
        else {
            $mail2 = new plugin_emailtemplates($email);
            $result = $mail2->sendmail('planclient', $macros, 0, BASE_DIR . '/se/files/file.pdf');
            $response['success'] = 'Ваша заявка успешно отправлена!';
        }
    }

    echo json_encode($response);
}
```

### HTML

[**Содержание**](#Содержание)

В разделе _HTML_, помимо самого html используется **TWIG 1.x** - компилирующий обработчик шаблонов с открытым исходным кодом, написанный на языке программирования PHP, информацию по нему легко можно найти в интернете ([на официальном](https://twig.symfony.com/doc/1.x/) или [русско-язычном](https://x-twig.ru/) сайте).

Все переменные хранятся в массиве _part_, описанном в разделе `part (массив переменных текущего раздела)` этого руководства.

_Примеры_:

```html
{% for group in part.thisgroups.items %} // запрос переменных part
    {% for record in part.gvalues[group.id].items %}
        <div id="id-{{ record.id }}" class="block">
            <div class="photo"><a href="{{ record.url }}"><img src="{{ record.image }}" class="image" alt="{{ record.image_alt }}" /></a></div>
            <h2 class="name"><a href="{{ record.url }}">{{ record.name }}</a></h2>
            {% if record.fields.info %} // произвольная переменная
                <p class="info-block">{{ record.fields.info }}</p>
            {% else %}
                <p class="info-block">No info</p>
            {% endif %}
            <div class="description">{{ record.note }}</div>
            <a href="{{ record.url }}" class="btn" >Read more</a>
        </div>
    {% endfor %}
{% endfor %}
```

```html
<div class="container">
        <div class=" row tm_pb_row tm_pb_row_9">
            {% for group in part.thisgroups.items %}
            {% for record in part.gvalues[group.id].items %}
            <div class="tm_pb_column tm_pb_column_1_2  tm_pb_column_14 col-xs-12 col-sm-6 col-md-6 col-lg-6 col-xl-6">
                <div class="tm_pb_testimonial tm_pb_testimonial_0 tm_pb_bg_layout_light tm_pb_text_align_center tm_pb_testimonial_no_bg  clearfix tm_pb_module" data-icon="">
                    <div class="tm_pb_testimonial_portrait" style="background-image: url({{ record.image }});">
                    </div>
                    <div class="tm_pb_testimonial_description">
                        <div class="tm_pb_testimonial_description_inner">
                            <p>{{ record.note }}</p>
                            <strong class="tm_pb_testimonial_author">
                            {{ record.name }} <em>—</em>         </strong>
                            <span class="tm_pb_testimonial_job_title">
                            client        </span>
                            <p class="tm_pb_testimonial_meta"></p>
                        </div>
                        <!-- .tm_pb_testimonial_description_inner -->
                    </div>
                    <!-- .tm_pb_testimonial_description -->
                </div>
                <!-- .tm_pb_testimonial -->
            </div>
            <!-- .tm_pb_column -->
            {% endfor %}
            {% endfor %}
        </div>
        <!-- .tm_pb_row -->
    </div>
```

```html
{% set record = part.values.item %}
<div class="row invert head_wrap gradient">
    <div class="col-xs-12 col-sm-12 col-lg-12 col-xl-6 bg_image_wrap" style="background-image:url({{ record.image }})"></div>
    <div class="col-xs-12 col-sm-12 col-lg-12 col-xl-6 single_content_wrap">
        <div class="title_wrap">
            <div class="container">
                <h1 class="services-macros">{{ record.name }}</h1>
            </div>
        </div>
        <div class="content_wrap">
            <div class="container">
                <div class="services-macros">
                    <p>{{ record.fields.full_text }}
                    </p>
                </div>
            </div>
        </div>
    </div>
</div>
```

### Контроллер

[**Содержание**](#Содержание)

#### Свойства контроллера

[**Содержание**](#Содержание)

Контрполлер имеет следующие свойства:

- _$app_ {массив} все аргументы приложения. Значения аргументов раскрыты в разделе [Меню Строктура/Подменю Раздел шаблона/Переменные](#Переменные)
- _$Alias_ {строка} псевдоним модуля
- _$sectionAlias_ {строка} псевдоним раздела
- _$vars_ {массив}

  - содержит переменные _$app['vars']_

- _$valuesLimit_ {числовое} лимит

- _$valuesOffset_ {числовое} смещение

- _$sortBy_ {строка} сортировка

#### Методы контроллера

[**Содержание**](#Содержание)

- _setVars_ перезаписывает или дополняет переменную
- _Handler_ происходиит обращение к методу _Handler_, содержимое которого задается произвольно
- _Main_ обрабатывает список записей -> устанавливает _$vars_, _$part_
- _Item_ обрабатывает запись или группу раздела -> возвращает _$vars_, _$part_

Пример _Контроллера_ с обращением к методу _Main_:

```php
class BlogPreviewCard_Controller extends Controller
{
    public function Main($args = false)
    {
        parent::Main($args);
    }
}
```

### CSS

[**Содержание**](#Содержание)

CSS определяет стили, подключение к HTML происходит автоматически, код размещается в теле страницы HTML.

_Пример_:

```css
.cta-848_wrap {background-color:#00a8ac; background-position:center center; background-repeat:repeat; background-size:auto; }
.cta-848_wrap .service-cta_desc {color:#ffffff; }
.cta-848_wrap .service-cta_title {color:#ffffff; }
```

### JavaScript

[**Содержание**](#Содержание)

В JavaScript прописываются скрипты клиентской части.

_Пример_ подключения к HTML элементу по имени класса `block`, подключение к элементу по id происходит так же стандартно.

```javascript
var block = document.getElementsByClassName('block');
alert( block.length );
```

_Пример_ вызова метода в модуле _banner_block_:

Редактор _html_:

```html
<form id="mainform"  method="post" action="{{ handler }}">
    <input type="hidden" name="key" value="custom_value">
</form>
```

_Представление_ на странице. `handler` в `action` заменяется на имя вызываемого модуля `/?ajax=banner_block`:

```html
<form id="mainform" method="post" action="/?ajax=banner_block">
</form>
```

Редактор _JavaScript_:

```javascript
$("#mainform").on('submit', function(e){ // происходит получение данных из HTML-элемента с id = "mainform"
    e.preventDefault();
    var form = $(this);
    $.ajax({
        url: form[0].action, // данный синтаксис указывает на вызов метода handler
        type:"post",
        dataType: 'json',
        data: form.serialize(), // запаковываем в JSON все данные формы
        success:function(data){
            // какой нибудь код
        },
        error:function(data){
            // какой нибудь код
        }
    });
});
```

Редактор _Контроллера_:

```php
class BannerBlock_Controller extends Controller
{

    // происходит обращение к данному методу, с передачей всех аргументов
    // вызов методов внутри контроллера происходит по аргументу name="key" (в данном случае в html-input)
    public function Handler($args = false)
    {
        if ($args['post']['key']=='custom_value'){
            // какой нибудь код
            echo json_encode(array('status'=>'success', 'result'=>'...')); // возвращаемые данные
            exit;
        }
        // какой нибудь код
    }

    public function Main($args = false)
    {
        // какой нибудь код
    }
}
```

### SQL запросы к DB

[**Содержание**](#Содержание)

| Метод БД               <br> Параметры на входе                                       / выходе | Описане                                                                                                                                                                          |
| ----------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **initConnection**     <br> $connection                                              / -        | подключение к DB передается массив: DBSerial, DBPassword, ProjectKey, HostName, DBName, DBUserName, DBPassword. <br> _Пример:_ `DB::initConnection($connection);`                |
| **setErrorMode**       <br> $errorMode                                               / -        | включает вывод ошибок. <br>_Пример:_ `DB::setErrorMode(\PDO::ERRMODE_SILENT);` _или_ `DB::setErrorMode(\PDO::ERRMODE_EXCEPTION);`                                                |
| **getTables**          <br> -                                                        / array    | выводит все таблицы БД. <br>_Пример:_ `DB::getTables();`                                                                                                                         |
| **existTable**         <br> $tableName (имя_таблицы)                                 / bool     | проверка наличия таблицы . <br>_Пример:_ `DB::existTable($tableImages);`                                                                                                         |
| **beginTransaction**   <br> -                                                        / -        | инициализация транзакции. <br>_Пример:_ `DB::beginTransaction();`                                                                                                                |
| **commit**             <br> -                                                        / -        | фиксирует транзакцию. <br>_Пример:_ `DB::commit();`                                                                                                                              |
| **rollBack**           <br> -                                                        / -        | откат транзакции. <br>_Пример:_ `DB::rollBack();`                                                                                                                                |
| **query**              <br> $connection                                              / array    | выполняет SQL-запрос и возвращает результирующий набор в виде объекта PDOStatement.  <br>_Пример:_ `DB::query("SELECT * FROM {$table}");`                                        |
| **exec**               <br> $statement                                               / num      | выполняет SQL-запрос и возвращает количество затронутых строк. <br>_Пример:_ `DB::exec($sql);`                                                                                   |
| **quote**              <br> $string                                                  / str      | заключает строку в кавычки для использования в запросе. <br>_Пример:_ `DB::quote($value);`                                                                                       |
| **prepare**            <br> $statement                                               / obj      | подготавливает запрос к выполнению и возвращает связанный с этим запросом объект. <br>_Пример:_ `DB::prepare($sql);`                                                             |
| **add_index**          <br> $field_name, $index = 1                                  / -        | добавить индекс. <br>_Пример:_ `DB::add_index($field, $index);`                                                                                                                  |
| **is_field**           <br> $field                                                   / bool     | проверить наличие столбца таблицы. <br>_Пример:_ `DB::is_field($field);`                                                                                                         |
| **is_index**           <br> $field_name, $name_index = ''                            / bool     | проверить наличие индекса таблицы. <br>_Пример:_ `DB::is_index($field_name);`                                                                                                    |
| **getField**           <br> $field                                                   / array    | получить поля таблицы. <br>_Пример:_ `$u->getFields();`                                                                                                                          |
| **addField**           <br> $field, $type = 'varchar(20)', $default = null, $index=0 / -        | добавить поле в таблицу. <br>_Пример:_ `$u->addField('def', 'text');`                                                                                                            |
| **strToCamelCase**     <br> $str                                                     / str      | приводит строку к formatString. <br>_Пример:_ `DB::strToCamelCase($match[1]);`                                                                                                   |
| **strToUnderscore**    <br> $str                                                     / str      | приводит строку к format\_string. <br>_Пример:_ `DB::strToUnderscore($name);`                                                                                                    |
| **insertList**         <br> $tableName, $data, $isIgnoreMode = false                 / bool     | добавляет в таблицу несколько записей. <br>_Пример:_ `DB::insertList('app_image', $data);`                                                                                       |
| **saveManyToMany**     <br> $idKey, $links = array(), $setting = array()             / -        | используется для составления cводных таблиц, например в `shop_discount_links` при присваивании скидок группам товаров. <br>_Пример:_ смотреть под таблицей                       |
| **getFields**          <br> -                                                        / array    | получить значения столбцов таблицы. <br>_Пример:_ `DB::getFields();`                                                                                                             |
| **getColumns**         <br> -                                                        / array    | получить имена столбцов таблицы. <br>_Пример:_ `$u->getColumns();`                                                                                                               |
| **select**             <br> $selectExpression                                        / -        | вернеть значения ... <br>_Пример:_ `$u->select('email, phone, person_name, username');`                                                                                          |
| **innerJoin**          <br> $tableName, $condition = null                            / -        | выбрать записи, имеющие соответствующие значения в обеих таблицах. <br>_Пример:_ `$u->innerjoin('se_user_group sug', 'sg.id = sug.id_group');`                                   |
| **leftJoin**           <br> $tableName, $condition = null                            / -        | вернуть все записи из левой таблицы и сопоставленные записи из правой таблицы. <br>_Пример:_ `$u->leftJoin('se_user_group sug', 'p.id = sug.user_id');`                          |
| **rightJoin**          <br> $tableName, $condition = null                            / -        | вернуть все записи из правой таблицы и сопоставленные записи из левой таблицы. <br>_Пример:_ `$u->rightJoin('se_user_group sug', 'p.id = sug.user_id');`                         |
| **groupBy**            <br> $field = null                                            / -        | группировать по ... <br>_Пример:_ `$u->groupBy('po.id');`                                                                                                                        |
| **orderBy**            <br> $field = null, $desc = false                             / -        | сортировать по ... (`$desc = false` от меньшего, `$desc = ture` от большего). <br>_Пример:_ `$u->orderBy('p.id');`                                                               |
| **addOrderBy**         <br> $field, $desc = false                                    / -        | сортировать по нескольким полям ... <br>_Пример:_ `$u->addOrderBy('su.sort'); // пишется после orderBy`                                                                          |
| **getListCount**       <br> -                                                        / num      | получить количество записей. <br>_Пример:_ `$count = $u->getListCount();`                                                                                                        |
| **getListAggregation** <br> $statement                                               / array    | возвращает масивзапрошенных параметров + всего элементов (int/float). <br>_Пример:_ `$aggregations = $u->getListAggregation($query, $settingsFetch, $this->currData, $colCurr);` |
| **getList**            <br> $limit = null, $offset = null                            / array    | получить массив записей. <br>_Пример:_ `$result = $u->getList();`                                                                                                                |
| **getInfo** или find   <br> $id (ид)                                                 / array    | получить информацию записи по id. <br>_Пример:_ `$contact = $u->getInfo($id);`                                                                                                   |
| **setLimit**           <br> $limit (лимит), $offset                                  / -        | устанавливает лимит выдачи. <br>_Пример:_ `DB::setLimit($limit, $offset);`                                                                                                       |
| **where**              <br> $where, $values = null                                   / obj      | условие отбора. <br>_Пример:_ `$u->where('sdl.id_price = ?', $id);` _или_ `$u->where('picture IN (?)', $imagesStr); // для диапазона`                                            |
| **andWhere**           <br> $where, $values = null                                   / obj      | дополнительное условие отбора. <br>_Пример:_ `$u->andWhere("id_folder = ?", $idFolder); // используется после where`                                                             |
| **findList**           <br> $findText                                                / obj      | получить информацию записи по списку id's. <br>_Пример:_ `$u->findList("id_delivery = {$idDelivery}")`                                                                           |
| **fetchOne**           <br> -                                                        / array    | возращает массив полей записи из БД. <br>_Пример:_ `$result = $u->fetchOne();`                                                                                                   |
| **deleteList**         <br> -                                                        / -        | удаляет массив записей в БД. <br>_Пример:_ `$u->deleteList();`                                                                                                                   |
| **getSql**             <br> -                                                        / str      | дебаг (вывод строки SQL-запроса). <br>_Пример:_ `$sql = $u->getSql()`                                                                                                            |
| **setValuesFields**    <br> $values                                                  / -        | добавление или изменение значения полей в существующие записи БД. <br>_Пример:_ `$u->setValuesFields($data);`                                                                    |
| **save**               <br> $isInsertId = false                                      / num      | сохраняет запись в БД, возращает id. <br>_Пример:_ `$idGroup = $u->save();`                                                                                                      |

_Примеры_ вызова методов DB:

```php
/**
 * Пример входящих параметров:
 *   28,
 *   Array([0] =>
 *     Array([id]=>1 [title]=>скидка1 [action]=>single [stepTime]=>0 [stepDiscount]=>0 ...)
 *   ),
 *   Array([table] => shop_discount_links [key] => id_group [link] => discount_id)
 */

DB::saveManyToMany($id, $this->input["discounts"], array("table" => "shop_discount_links", "key" => "id_group", "link" => "discount_id"));
```

```php
$u = new DB('shop_price', 'sp');  // подключаемся к таблице shop_price и присваиваем псевдоним sp
$u->select('COUNT(*) `count`');   // отобрать данные из строкчек
$result = $u->getList();          // получить данные
```

```php
$u = new DB('shop_feature', 'sf');
$u->select('sf.id Id, CONCAT_WS(\'#\', smg.name, sf.name) name');
$u->innerJoin('shop_group_feature sgf', 'sgf.id_feature = sf.id'); // пример синтаксиса INNER JOIN
$u->innerJoin('shop_modifications_group smg', 'smg.id = sgf.id_group');
$u->groupBy('sgf.id');   // пример синтаксиса GROUP BY
$u->orderBy('smg.name'); // ORDER BY
$modsCols = $u->getList();
```

```php
$u = new DB('shop_discounts', 'sd');
$u->select('sd.*');
$u->innerJoin('shop_discount_links sdl', 'sdl.discount_id = sd.id');
$u->where('sdl.id_price = ?', $id); // пример синтаксиса WHERE
$u->orderBy('sd.id');
$u->getList();
```

```php
$u = new DB('shop_img', 'si');
$u->select('id, picture');
$u->where('picture IN (?)', $imagesStr);  // пример синтаксиса WHERE IN
$u->andWhere('id_price IN (?)', $idsStr); // при нескольких WHERE, $idsStr = '43,23,54,12'
$objects = $u->getList();
```

```php
$data = array($entry1 => array('column1' => 'value', 'column2' => 'value', 'column3' => 'value'), $entry2 => array('column1' => 'value', 'column2' => 'value', 'column3' => 'value'));

DB::insertList('shop_comm', $data); // пример синтаксиса отправки в БД группы записей
```

```php
$u = new DB('se_group', 'sg');
$data["title"] = "User";
$data["level"] = 1;
$u->setValuesFields($data);
$idGroup = $u->save();
```

```php
$u = new DB('shop_reviews');
if (!$idsExists)
    $u->where('id_price IN (?)', $idsStr)->deleteList(); // пример синтаксиса удаления группы записей
else $u->where("NOT id IN ({$idsExists}) AND id_price IN (?)", $idsStr)->deleteList(); // пример синтаксиса удаления группы записей
```

Пример классического SQL-запроса:

```php
DB::query("
    DELETE a.* FROM shop_price_group a,
        (SELECT
            b.id_price, b.id_group, b.is_main, MIN(b.id) mid
            FROM shop_price_group b
            GROUP BY b.id_price, b.id_group, b.is_main
        ) c
    WHERE
        a.id_price = c.id_price
        AND a.id_group = c.id_group
        AND a.is_main = c.is_main
        AND a.id > c.mid
");
```

### MySQL таблицы

[**Содержание**](#Содержание)

| Таблица                                  | Описание                                                                                  | Столбцы                                                                                                                                                                                                                                                         |
| ---------------------------------------- | ----------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **app_regions**                          | таблица регионов                                                                          | id, name, id_city, url, updated_at, created_at                                                                                                                                                                                                                  |
| **app_image**                            | изображения                                                                               | id, id_folder, name, title, alt, updated_at, created_at                                                                                                                                                                                                         |
| **app_image_folder**                     | папоки для файлов изображениями                                                           | id, name, updated_at, created_at                                                                                                                                                                                                                                |
| **app_language**                         | язык сайта                                                                                | id, code, title, updated_at, created_at                                                                                                                                                                                                                         |
| **app_nav**                              | навигация по сайту (названия)                                                             | id, id_app, name, code, updated_at, created_at                                                                                                                                                                                                                  |
| **app_nav_url**                          | навигация по сайту                                                                        | id, id_nav, id_url, id_parent, name, sort, is_active, updated_at, created_at                                                                                                                                                                                    |
| **app_page_permission**                  | установка прав доступа к страницам                                                        | id, id_page, id_permission, updated_at, created_at                                                                                                                                                                                                              |
| **app_pages**                            | страницы                                                                                  | id, id_lang, name, title, template, page_title, meta_title, meta_keywords, meta_description, priority, id_permission, created_at, updated_at                                                                                                                    |
| **app_permission**                       | права                                                                                     | id, name, level, description, sort, updated_at, created_at                                                                                                                                                                                                      |
| **app_section**                          | разделы                                                                                   | id, id_app, id_parent, id_page, alias, description, typename, name, text, parametrs, translate, visible, seo_enable, sort, updated_at, created_at                                                                                                               |
| **app_section_collection**               | список записей раздала                                                                    | id, id_parent, id_section, id_lang, name, code, url, note, is_date_public, date_public, page_title, meta_title, meta_keywords, meta_description, visible, sort, visits, updated_at, created_at                                                                  |
| **app_section_collection_comments**      | коментарии записей раздела                                                                | id, id_collection, name, email, commentary, response, date, mark, showing, is_active, updated_at, created_at                                                                                                                                                    |
| **app_section_collection_files**         | ссылки на файлы записей раздела                                                           | id, id_collection, id_owner, file, name, description, icon, sort, updated_at, created_at                                                                                                                                                                        |
| **app_section_collection_gcontacts**     | гео-контакты записей раздела                                                              | id, id_collection, id_gcontact, updated_at, created_at                                                                                                                                                                                                          |
| **app_section_collection_group**         | группы записей раздела                                                                    | id, id_collection, id_group, updated_at, created_at                                                                                                                                                                                                             |
| **app_section_collection_image**         | изображения записей раздела                                                               | id, id_collection, id_image, title, alt, sort, is_main, updated_at, created_at                                                                                                                                                                                  |
| **app_section_collection_permission**    | права записей раздела                                                                     | id, id_collection, id_permission, updated_at, created_at                                                                                                                                                                                                        |
| **app_section_collection_reviews**       | отзывы записей раздела                                                                    | id, id_collection, id_user, mark, merits, demerits, comment, use_time, date, likes, dislikes, active, updated_at, created_at                                                                                                                                    |
| **app_section_collection_reviews_votes** | рейтинги записей                                                                          | id, id_review, id_user, vote, updated_at, created_at                                                                                                                                                                                                            |
| **app_section_collection_values**        | значения записей                                                                          | id, id_collection, id_field, intvalue, value, updated_at, created_at                                                                                                                                                                                            |
| **app_section_fields**                   | дополнительные поля раздела (Дополнительные поля будут доступны у записей для заполнения) | id, id_section, id_group, code, name, type, required, placeholder, mask, description, values, min, max, size, child_level, defvalue, enabled, sort, updated_at, created_at                                                                                      |
| **app_section_fieldsgroup**              | группы дополнительных полей раздела                                                       | id, id_section, name, is_multi, sort, updated_at, created_at                                                                                                                                                                                                    |
| **app_section_groups**                   | категории                                                                                 | id, id_section, id_parent, name, code, note, page_title, meta_title, meta_keywords, meta_description, sort, updated_at, created_at                                                                                                                              |
| **app_section_groups_image**             | изображения категорий                                                                     | id, id_group, id_image, title, alt, sort, is_main, updated_at, created_at                                                                                                                                                                                       |
| **app_section_parametrs**                | параметры раздела                                                                         | id, id_section, field, value, sort, updated_at, created_at                                                                                                                                                                                                      |
| **app_section_permission**               | права раздела                                                                             | id, id_section, id_permission, updated_at, created_at                                                                                                                                                                                                           |
| **app_urls**                             | url адреса                                                                                | id, id_app, id_page, id_section, pattern, type, alias, from_phone, from_email, updated_at, created_at                                                                                                                                                           |
| **apps**                                 | главные настройки сайта                                                                   | id, app_name, caption, lang, domain, domainredirect, alias, multidomain, robots, favicon, from_email, sms_phone, sms_sender, is_main, updated_at, created_at                                                                                                    |
| **se_group**                             | категории                                                                                 | id, level, name, title, id_parent, email_settings, updated_at, created_at                                                                                                                                                                                       |
| **se_notice**                            | уведомления                                                                               | id, sender, recipient, name, subject, content, target, is_active, updated_at, created_at                                                                                                                                                                        |
| **se_notice_log**                        | логи уведомлений                                                                          | id, sender, recipient, target, content, status, service_info, updated_at, created_at                                                                                                                                                                            |
| **se_notice_trigger**                    | связи сообщений и триггеров                                                               | id, id_notice, id_trigger, updated_at, created_at                                                                                                                                                                                                               |
| **se_permission_object**                 | разделы сайта                                                                             | id, code, name, updated_at, created_at                                                                                                                                                                                                                          |
| **se_permission_object_role**            | доступ ролей к разделам сайта                                                             | id, id_object, id_role, mask, updated_at, created_at                                                                                                                                                                                                            |
| **se_permission_role**                   | роли                                                                                      | id, name, description, updated_at, created_at                                                                                                                                                                                                                   |
| **se_permission_role_user**              | роли пользователей                                                                        | id, id_role, id_user, updated_at, created_at                                                                                                                                                                                                                    |
| **se_settings**                          | настройки                                                                                 | version, db_version                                                                                                                                                                                                                                             |
| **se_trigger**                           | список тригеров                                                                           | id, code, name, updated_at, created_at                                                                                                                                                                                                                          |
| **se_user**                              | пользователи                                                                              | id, id_affiliate, username, password, tmppassw, is_active, is_super_admin, is_manager, last_login, person_name, sex, birth_date, email, email_confirm, phone, phone_confirm, country, time_last_send, send_try, ip, dbl_auth, ga_secret, updated_at, created_at |
| **se_user_collection**                   | связи пользователя с записью раздела (например владелец записи)                           | id, id_user, id_collection, updated_at, created_at                                                                                                                                                                                                              |
| **se_user_file**                         | файлы пользователей                                                                       | id, id_user, id_file, updated_at, created_at                                                                                                                                                                                                                    |
| **se_user_permission**                   | права пользователей                                                                       | id, id_user, id_permission, updated_at, created_at                                                                                                                                                                                                              |
| **se_user_values**                       | связи для привязки дополнительных полей к учетной записи пользователя                     | id, id_userfield, id_user, intvalue, value, updated_at, created_at                                                                                                                                                                                              |
| **se_userfields**                        | список дополнительных полей                                                               | id, sect, id_group, code, name, type, required, placeholder, mask, description, values, min, max, size, child_level, defvalue, enabled, sort, updated_at, created_at                                                                                            |
| **se_userfields_group**                  | список категорий для дополнительных полей                                                 | id, sect, name, is_multi, sort, updated_at, created_at                                                                                                                                                                                                          |
| **session**                              | данные по сессиям                                                                         | SID, TIMES, IDUSER, GROUPUSER, ADMINUSER, USER, LOGIN, PASSW, PAGES                                                                                                                                                                                             |

_Триггер_ - служит для связи определенных сообщений (email, sms) с функционалом сайта. Функционал дает команду триггеру отправить сообщение пользователю.

## Системные модули

[**Содержание**](#Содержание)

### section.module.php

[**Содержание**](#Содержание)

Отвечает за работу с записями, группами записей, разделами.

_Имя класса_: `section`

_Пример инициализации класса_: `$section = new section();`

_Методы_:

| Имя метода                 | Описание                                     | Param                                                                  | Return                                                          |
| -------------------------- | -------------------------------------------- | ---------------------------------------------------------------------- | --------------------------------------------------------------- |
| **\__construct**           | _public_                                     | $alias, $params = array()                                              | $this                                                           |
| **isVisible**              | _public_ обработка прав доступа пользователя | -                                                                      | $this->section['visible']                                       |
| **getSection**             | _public_                                     | -                                                                      | this->section                                                   |
| **GetCollection**          | _public_                                     | limit = NULL, $offset = NULL                                           | array('count'=>$count, 'items' => $u->getList($limit, $offset)) |
| **getShortItemCollection** | _public_                                     | arg                                                                    | $u->fetchOne()                                                  |
| **getParametrList**        | _public_                                     | $idSection = false                                                     | $result                                                         |
| **getCollectionList**      | _public_                                     | idSection = false, params = array(), limit = false, offset = false     | array('count'=>$count, 'items' => $items)                       |
| **getCollectionListId**    | _public_                                     | $idSection = false, $params = array(), $limit = false, $offset = false | return array('count'=>$count, 'items' => $items);               |
| **getCollectionItems**     | _public_                                     | idCollections = array(), $isValues = false                             | $items                                                          |
| **getCollectionFiles**     | _public_                                     | $idCollection, $idField = false                                        | array('count'=>count($files), 'items'=>$files)                  |
| **GetCollectionValues**    | _public_                                     | $collection = array(), $field = false                                  | array('count'=>count($items), 'items'=>$items)                  |
| **getIdFromName**          | _public_                                     | $name                                                                  | $result['id'] (перемешанный)                                    |
| **getCollectionItem**      | _public_                                     | idCollection                                                           | $result                                                         |
| **getSectionGroupsId**     | _public_                                     | $uri = array()                                                         | $this->findGroupId($this->groups['items'], $uri)                |
| **getSectionGroupItem**    | _public_                                     | id                                                                     | $this->findGroupItem($this->groups['items'], $id)               |
| **findGroupId**            | _private_                                    | $items, $arr, $childs = false                                          | $find                                                           |
| **findGroupItem**          | _private_                                    | $items, $id                                                            | $res                                                            |
| **getGroups**              | _public_                                     | -                                                                      | $this->groups                                                   |
| **getSectionGroup**        | _private_                                    | -                                                                      | array('count'=>count($items), 'items' => $items)                |
| **setTree**                | _private_                                    | $groups, $idParent = 0                                                 | $items                                                          |
| **GetSectionElementEx**    | *вне_класса*                                 | $alias = '', $params = array()                                         | new section($alias, $params);                                   |

### auth.module.php

[**Содержание**](#Содержание)

Регистрация и авторизация пользователей.

_Имя класса_: `auth`

_Пример инициализации класса_: `$auth = new auth();`

_Методы_:

| Имя метода            | Описание                          | Param                         | Return                                                                                                                                                                                                         |
| --------------------- | --------------------------------- | ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **\__construct**      | _public_                          | -                             | -                                                                                                                                                                                                              |
| **registration**      | _public_                          | $params, $confirm = false     | array('status'=>'success', 'idUser'=>$id)                                                                                                                                                                      |
| **remember**          | _public_                          | $username                     | array('status'=>'success', 'result'=>1)                                                                                                                                                                        |
| **validateSMS**       | _public_                          | $idUser = false               | array('status' => 'success', 'result' => $response['ids'][0])                                                                                                                                                  |
| **confirmSMS**        | _public_                          | $code = '', $idUser = false   | array('status' => 'success', 'result' => $result['id'])                                                                                                                                                        |
| **validateEmail**     | _public_                          | $hash                         | true                                                                                                                                                                                                           |
| **editUser**          | _public_                          | $idUser, $data = array()      | array('status'=>'success', 'result'=>1)                                                                                                                                                                        |
| **getUsersAffiliate** | _public_                          | $idUser                       | $user->getList() (массив данных по пользователям)                                                                                                                                                              |
| **setUserValues**     | _public_                          | $idUser, $values              | true                                                                                                                                                                                                           |
| **getUserValues**     | _public_                          | $idUser                       | $result                                                                                                                                                                                                        |
| **setUserPermission** | _public_                          | $idUser, $groups = array()    | -                                                                                                                                                                                                              |
| **getPermission**     | _public_                          | -                             | $gr->getList() (массив)                                                                                                                                                                                        |
| **setPermission**     | _public_                          | $name, $title                 | -                                                                                                                                                                                                              |
| **checkUserName**     | _public_                          | $username, $password          | $user->fetchOne()                                                                                                                                                                                              |
| **login**             | _public_ авторизация пользователя | $login, $password, $code = '' | array('status' => 'success', 'idUser' => $result['id'], 'double' => $result['dblAuth'], 'ip' => $this->IP) _или_ array('status' => 'success', 'idUser' => $result['id'], 'double' => false, 'ip' => $this->IP) |
| **signIn**            | _private_                         | $id                           | true                                                                                                                                                                                                           |
| **checkSession**      | _public_                          | -                             | true                                                                                                                                                                                                           |
| **getUser**           | _public_                          | -                             | $\_SESSION['AUTH_USER']                                                                                                                                                                                        |
| **checkNameUser**     | _private_                         | $nameuser                     | true ($result['id'] > 0)                                                                                                                                                                                       |
| **logout**            | _public_                          | -                             | -                                                                                                                                                                                                              |
| **checkPermission**   | _public_                          | $idPermission                 | true                                                                                                                                                                                                           |
| **seUserLogin**       | *вне_класса*                      | -                             | $\_SESSION['AUTH_USER']['username']                                                                                                                                                                            |
| **seUserId**          | *вне_класса*                      | -                             | $\_SESSION['AUTH_USER']['id']                                                                                                                                                                                  |
| **seUserName**        | *вне_класса*                      | -                             | $\_SESSION['AUTH_USER']['personName']                                                                                                                                                                          |
| **seUserEmail**       | *вне_класса*                      | -                             | $\_SESSION['AUTH_USER']['email']                                                                                                                                                                               |
| **seUserPhone**       | *вне_класса*                      | -                             | $\_SESSION['AUTH_USER']['phone']                                                                                                                                                                               |

### trigger.module.php

[**Содержание**](#Содержание)

События и уведомления.

_Имя класса_: `Trigger`

_Пример инициализации класса_: `$trigger = new Trigger();`

_Методы_:

| Имя метода      | Описание        | Param                    | Return                               |
| --------------- | --------------- | ------------------------ | ------------------------------------ |
| **__construct** | _public_        | -                        | -                                    |
| **run**         | _public_        | $event, $args = array()  | -                                    |
| **getInstance** | _public static_ | -                        | self::$instance                      |
| **getNotices**  | _public_        | $event                   | $t->getList() (по таблице se_notice) |
| **notify**      | _public_        | $notice, $args = array() | true                                 |

### translite.module.php

[**Содержание**](#Содержание)

Модуль предназначен для транслитерации строк (перевода из кириллицы в латынь и обратно).

_Методы_:

| Имя метода           | Описание                                                           | Param   | Return  |
| -------------------- | ------------------------------------------------------------------ | ------- | ------- |
| **rus2translit**     | *вне_класса* преобразование кириллической строки в транслит        | $string | $string |
| **se_translite_url** | *вне_класса* преобразование кириллической строки адреса в транслит | $string | $string |

### utf8.module.php

[**Содержание**](#Содержание)

Работа с кодировками класса.

_Методы_:

| Имя метода            | Описание                                                        | Param                           | Return                                           |
| --------------------- | --------------------------------------------------------------- | ------------------------------- | ------------------------------------------------ |
| **utf8_strtolower**   | *вне_класса* аналог strtolower для UTF8                         | $string                         | str_replace($convert_from, $convert_to, $string) |
| **utf8_strtoupper**   | *вне_класса* аналог strtoupper для UTF8                         | $string                         | str_replace($convert_from, $convert_to, $string) |
| **utf8_strlen**       | *вне_класса* аналог strlen для UTF8                             | $s                              | strlen(utf8_decode($s))                          |
| **utf8_substr**       | *вне_класса* аналог substr для UTF8                             | $s, $offset, $len = 'all'       | (isset($tmp[1])) ? $tmp[1] : false               |
| **utf8_strpos**       | *вне_класса* аналог strops для UTF8                             | $haystack, $needle, $offset = 0 | $r (количество с поправкой на смещение)          |
| **utf8_substr_count** | *вне_класса* число символов в субстроке                         | $h, $n                          | count($dummy[0])                                 |
| **is_utf8**           | *вне_класса* функция проверяет, является строка кодировкой UTF8 | $string                         | true                                             |
| **autoencode**        | *вне_класса* автоконвертор текста в назаначенную кодировку      | $string, $encoding = 'utf-8'    | $string                                          |

### image.module.php

[**Содержание**](#Содержание)

Работа с изображениями.

_Методы_:

| Имя метода              | Описание                                          | Param                                                                                                                                | Return                                              |
| ----------------------- | ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------- |
| **se_create_fileimage** | создание файла изображения                        | $source, $ext                                                                                                                        | $img                                                |
| **se_set_image**        | задать изображение                                | $$width, $pathimage, $outname, $itemimage = 0                                                                                        | $filename                                           |
| **se_set_image_prev**   | задать изображение для предпросмотра              | $thumbwdth, $width, $pathimage, $outname, $itemimage = 0                                                                             | $filename                                           |
| **ImgCreate**           | создание изображения с пропорциональыми размерами | $thumbdest, $dest, $source, $ext, $wdth, $twdth                                                                                      | -                                                   |
| **setTransparency**     | установить прозрачность                           | $new_image, $destWidth, $destHeight                                                                                                  | -                                                   |
| **ThumbCreate**         | создать миниатюру                                 | $dest, $source, $res = 's', $size = 0, $x1 = 0, $y1 = 0, $w = 0, $h = 0, $quality = 75                                               | -                                                   |
| **SiteScreenshot**      | скриншот с сайта                                  | $url, $resolution = '1024x768', $size = '100', $format = 'png'                                                                       | $ScreenshotDirectory . $Filename                    |
| **drawWatermark**       | создание водяного знака                           | $image, $watermark, $padding = 0, $opacity = 1                                                                                       | true                                                |
| **se_getDImage**        | получить изображение или заглушку                 | $img, $size = 200, $res = 's', $water = '', $color = 0x0000FF, $pos = 'center', $defimage = '', $waterquality = 50, $mode = 'create' | '/apps' . CACHE_FOLDER . $path . $dest or $defimage |

### language.module.php

[**Содержание**](#Содержание)

Перевод текстов.

_Методы_:

| Имя метода | Описание | Param                 | Return       |
| ---------- | -------- | --------------------- | ------------ |
| **ml**     | перевод  | $text, $s = '', $name | $translation |


### macros.module.php

[**Содержание**](#Содержание)

Обработчик макро-команд и макро-переменных.

_Имя класса_: `Macros`

_Пример инициализации класса_: `$macros = new Macros($args);`

_Методы_:

| Имя метода        | Описание  | Param           | Return         |
| ----------------- | --------- | --------------- | -------------- |
| **\__construct**  | _public_  | $vars = array() | -              |
| **exec**          | _public_  | $text           | $text          |
| **getUserById**   | _public_  | $id             | $u->fetchOne() |
| **getMonth**      | _public_  | $m              | $month[$m - 1] |
| **parseSystem**   | _private_ | $text           | $text          |
| **parseSettings** | _private_ | $text           | $text          |
| **parseUser**     | _private_ | $text           | $text          |
| **parseCurrency** | _private_ | $text           | $text          |

### trigger.module.php

[**Содержание**](#Содержание)

События уведомлений.

_Имя класса_: `Trigger`

_Пример инициализации класса_: `$triggers = (new Trigger())->fetch();`

_Методы_:

| Имя метода       | Описание        | Param                    | Return                |
| ---------------- | --------------- | ------------------------ | --------------------- |
| **\__construct** | _public_        | -                        | -                     |
| **run**          | _public_        | $event, $args = array()  | bool                  |
| **getInstance**  | _public static_ | -                        | self::$instance       |
| **getNotices**   | _public_        | $event                   | $t->getList() (array) |
| **notify**       | _public_        | $notice, $args = array() | $result               |

## Плагины

[**Содержание**](#Содержание)

### plugin_email.class.php

[**Содержание**](#Содержание)

Отправка почты с аттачем.

_Имя класса_: `plugin_email`

_Пример инициализации класса_: `$email = new plugin_email();`


_Параметры_:

| Имя               | Тип      | Описание                                                     |
| ----------------- | -------- | ------------------------------------------------------------ |
| **subject**       | _string_ | тема письма                                                  |
| **to_email**      | _string_ | майл@получателя                                              |
| **from_email**    | _string_ | майл@отправителя                                             |
| **msg**           | _string_ | тело письма(если нужно)                                      |
| **contenttype**   | _string_ | тип письма ('text/plain' - текст, 'text/html' - html)        |
| **filename**      | _string_ | имя файла                                                    |
| **filepath**      | _string_ | путь к файлу                                                 |
| **mimetype**      | _string_ | тип аттача(например image/jpeg или application/octet-stream) |
| **mime_filename** | _string_ | определять тип по имени                                      |

_Пример_:

```
$mailfile = new plugin_mail("тема_письма",
			"майл@получателя",
			"майл@отправителя");
$content_id = $mailfile->attach(array(
	array(
		'filename' => "имя_файла"
		'filepath' => "путь_к_файлу",
		'mime'	   => "тип_аттача(например image/jpeg)"
	)
);
$mailfile->addtext(тело_письма, mime-type);
$mailfile->send();
```

_Методы_:

| Имя метода         | Описание                 | Param                                                    | Return                                                            |
| ------------------ | ------------------------ | -------------------------------------------------------- | ----------------------------------------------------------------- |
| **\__construct**   | _public_                 | $subject, $to_email, $from_email                         | -                                                                 |
| **attach**         | _public_                 | $filename = '', $filepath = '', $mime = '', $cid = false | $content_id                                                       |
| **addtext**        | _public_                 | $message, $mime                                          | -                                                                 |
| **encode_file**    | _private_                | $sourcefile                                              | $encoded                                                          |
| **my_chunk_split** | _private_                | $str                                                     | $out                                                              |
| **create**         | _private_                | -                                                        | -                                                                 |
| **show_headers**   | _public_                 | -                                                        | -                                                                 |
| **send**           | _public_ Отправка письма | -                                                        | mail($this->addr_to, $this->subject, $this->body, $this->headers) |


### plugin_capcha.class.php

[**Содержание**](#Содержание)

Обеспечение работы каптчи.

_Имя класса_: `plugin_capcha`

_Пример инициализации класса_: `$capcha = new plugin_capcha();`

_Методы_:

| Имя метода       | Описание  | Param                          | Return                                                                     |
| ---------------- | --------- | ------------------------------ | -------------------------------------------------------------------------- |
| **\__construct** | _public_  | $keySite = false, $key = false | -                                                                          |
| **getCapcha**    | _public_  | $title = '', $error = ''       | '\<div class="g-recaptcha" data-sitekey="' . $this->keySite  . '">\</div>' |
| **detect_ip**    | _private_ | -                              | $ip                                                                        |
| **getError**     | _public_  | -                              | $this->errstpin                                                            |
| **check**        | _public_  | -                              | true                                                                       |

### plugin_imagewatermark.class.php

[**Содержание**](#Содержание)

Генерация водяных знаков.

_Имя класса_: `plugin_imagewatermark`

_Пример инициализации класса_: `$imgobj = new plugin_imagewatermark($path . $dest);`

_Методы_:

| Имя метода           | Описание                                                                      | Param                                                                                                                       | Return                                                                         |
| -------------------- | ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| **create_fileimage** | _private_ функция, которая сливает два исходных изображения в одно            | $source                                                                                                                     | array($img, $ext)                                                              |
| **joinimage**        | _private_ создание нового изображения                                         | $main_img_obj, $ext, $watermark_img_obj, $alpha_level = 100, $pos = 'bottom-right'                                          | $return_img                                                                    |
| **jointext**         | _private_ Слиsяние штампа с фотографией                                       | $main_img_obj, $watermark_text, $color = 0x0000FF, $alpha_level = 100, $pos = 'bottom-right'                                | $main_img_obj                                                                  |
| **_get_ave_color**   | _private_ функция для "усреднения" цветов изображений                         | $color_a, $color_b, $alpha_level                                                                                            | round( ( ( $color_a * ( 1 - $alpha_level ) ) + ( $color_b * $alpha_level ) ) ) |
| **_get_image_color** | _private_ функция, которая находит ближайшие RGB-цвета для нового изображения | $im, $r, $g, $b                                                                                                             | imagecolorclosest($im, $r, $g, $b)                                             |
| **setTransparency**  | _private_ установить прозрачность                                             | $new_image                                                                                                                  | -                                                                              |
| **getRatioImage**    | _private_ получить соотношение изображений                                    | $img, $size, $res= 's'                                                                                                      | соотношение образа (float)                                                     |
| **rasampled**        | _private_                                                                     | $img, $ratio                                                                                                                | $d_im                                                                          |
| **create_watermark** | _-_ создать водяной знак                                                      | $main_img_obj, $text, $font, $r = 128, $g = 128, $b = 128, $alpha_level = 100, $position = 'center'                         | $main_img_obj                                                                  |
| **execute**          | _public_ выполнить                                                            | $source, $watermark, $watermarktype='text', $color = 0x0000FF, $alpha_level = 100, $dest, $size, $res= 's', $pos = 'center' | $dest                                                                          |

### plugin_requests.class.php

[**Содержание**](#Содержание)

Плагин обрабатывающий заявки.

_Имя класса_: `plugin_requests`

_Пример инициализации класса_: `$trigger = new plugin_requests();`

_Методы_:

| Имя метода     | Описание                        | Param                                      | Return                                |
| -------------- | ------------------------------- | ------------------------------------------ | ------------------------------------- |
| **send**       | _public_ отправка               | $theme, $data = array(), $objectId = false | -                                     |
| **filter**     | _private_ фильтрация            | $text                                      | текст очищенный от '<', '>', 'script' |
| **getThemaId** | _private_ ид справочника заявок | $theme                                     | $result['id']                         |

### plugin_sms.class.php

[**Содержание**](#Содержание)

Плагин отправки смс сообщений. Взаимодействует с сервисом [sms.ru](http://sms.ru). Оплата производится по тарифам сервиса.

_Имя класса_: `plugin_sms`

_Пример инициализации класса_: `$sms = new plugin_sms($settings["api_id"]["value"]);`

_Параметры_:

| Имя               | Тип       | Описание     |
| ----------------- | --------- | ------------ |
| **api_id**        | _integer_ | ид апи       |
| **login**         | _string_  | логин        |
| **pwd**           | _string_  | пароль       |
| **token**         | _string_  | токен        |
| **sha512**        | _string_  | хеш          |
| **response_code** | _array_   | коды ответов |

*response_code*:

```
public $response_code = array(

	'send' => array(
		'100' => 'Сообщение принято к отправке. На следующих строчках вы найдете идентификаторы отправленных сообщений в том же порядке, в котором вы указали номера, на которых совершалась отправка.',
		'200' => 'Неправильный api_id',
		'201' => 'Не хватает средств на лицевом счету',
		'202' => 'Неправильно указан получатель',
		'203' => 'Нет текста сообщения',
		'204' => 'Имя отправителя не согласовано с администрацией',
		'205' => 'Сообщение слишком длинное (превышает 8 СМС)',
		'206' => 'Будет превышен или уже превышен дневной лимит на отправку сообщений',
		'207' => 'На этот номер (или один из номеров) нельзя отправлять сообщения, либо указано более 100 номеров в списке получателей',
		'208' => 'Параметр time указан неправильно',
		'209' => 'Вы добавили этот номер (или один из номеров) в стоп-лист',
		'210' => 'Используется GET, где необходимо использовать POST',
		'211' => 'Метод не найден',
		'220' => 'Сервис временно недоступен, попробуйте чуть позже.',
		'300' => 'Неправильный token (возможно истек срок действия, либо ваш IP изменился)',
		'301' => 'Неправильный пароль, либо пользователь не найден',
		'302' => 'Пользователь авторизован, но аккаунт не подтвержден (пользователь не ввел код, присланный в регистрационной смс)'
	),

	'status' => array(
		'-1' => 'Сообщение не найдено.',
		'100' => 'Сообщение находится в нашей очереди',
		'101' => 'Сообщение передается оператору',
		'102' => 'Сообщение отправлено (в пути)',
		'103' => 'Сообщение доставлено',
		'104' => 'Не может быть доставлено: время жизни истекло',
		'105' => 'Не может быть доставлено: удалено оператором',
		'106' => 'Не может быть доставлено: сбой в телефоне',
		'107' => 'Не может быть доставлено: неизвестная причина',
		'108' => 'Не может быть доставлено: отклонено',
		'200' => 'Неправильный api_id',
		'210' => 'Используется GET, где необходимо использовать POST',
		'211' => 'Метод не найден',
		'220' => 'Сервис временно недоступен, попробуйте чуть позже.',
		'300' => 'Неправильный token (возможно истек срок действия, либо ваш IP изменился)',
		'301' => 'Неправильный пароль, либо пользователь не найден',
		'302' => 'Пользователь авторизован, но аккаунт не подтвержден (пользователь не ввел код, присланный в регистрационной смс)'
	),

	'cost' => array(
		'100' => 'Запрос выполнен. На второй строчке будет указана стоимость сообщения. На третьей строчке будет указана его длина.',
		'200' => 'Неправильный api_id',
		'202' => 'Неправильно указан получатель',
		'207' => 'На этот номер нельзя отправлять сообщения',
		'210' => 'Используется GET, где необходимо использовать POST',
		'211' => 'Метод не найден',
		'220' => 'Сервис временно недоступен, попробуйте чуть позже.',
		'300' => 'Неправильный token (возможно истек срок действия, либо ваш IP изменился)',
		'301' => 'Неправильный пароль, либо пользователь не найден',
		'302' => 'Пользователь авторизован, но аккаунт не подтвержден (пользователь не ввел код, присланный в регистрационной смс)'
	),

	'balance' => array(
		'100' => 'Запрос выполнен. На второй строчке вы найдете ваше текущее состояние баланса.',
		'200' => 'Неправильный api_id',
		'210' => 'Используется GET, где необходимо использовать POST',
		'211' => 'Метод не найден',
		'220' => 'Сервис временно недоступен, попробуйте чуть позже.',
		'300' => 'Неправильный token (возможно истек срок действия, либо ваш IP изменился)',
		'301' => 'Неправильный пароль, либо пользователь не найден',
		'302' => 'Пользователь авторизован, но аккаунт не подтвержден (пользователь не ввел код, присланный в регистрационной смс)'
	),

	'limit' => array(
		'100' => 'Запрос выполнен. На второй строчке вы найдете ваше текущее дневное ограничение. На третьей строчке количество сообщений, отправленных вами в текущий день.',
		'200' => 'Неправильный api_id',
		'210' => 'Используется GET, где необходимо использовать POST',
		'211' => 'Метод не найден',
		'220' => 'Сервис временно недоступен, попробуйте чуть позже.',
		'300' => 'Неправильный token (возможно истек срок действия, либо ваш IP изменился)',
		'301' => 'Неправильный пароль, либо пользователь не найден',
		'302' => 'Пользователь авторизован, но аккаунт не подтвержден (пользователь не ввел код, присланный в регистрационной смс)'
	),

	'senders' => array(
		'100' => 'Запрос выполнен. На второй и последующих строчках вы найдете ваших одобренных отправителей, которые можно использовать в параметре &from= метода sms/send.',
		'200' => 'Неправильный api_id',
		'210' => 'Используется GET, где необходимо использовать POST',
		'211' => 'Метод не найден',
		'220' => 'Сервис временно недоступен, попробуйте чуть позже.',
		'300' => 'Неправильный token (возможно истек срок действия, либо ваш IP изменился)',
		'301' => 'Неправильный пароль, либо пользователь не найден',
		'302' => 'Пользователь авторизован, но аккаунт не подтвержден (пользователь не ввел код, присланный в регистрационной смс)'
	),

	'check' => array(
		'100' => 'ОК, номер телефона и пароль совпадают.',
		'300' => 'Неправильный token (возможно истек срок действия, либо ваш IP изменился)',
		'301' => 'Неправильный пароль, либо пользователь не найден',
		'302' => 'Пользователь авторизован, но аккаунт не подтвержден (пользователь не ввел код, присланный в регистрационной смс)'
	),

	'add' => array(
		'100' => 'Номер добавлен в стоплист.',
		'202' => 'Номер телефона в неправильном формате'
	),

	'del' => array(
		'100' => 'Номер удален из стоплиста.',
		'202' => 'Номер телефона в неправильном формате'
	),

	'get' => array(
		'100' => 'Запрос обработан. На последующих строчках будут идти номера телефонов, указанных в стоплисте в формате номер;примечание.'
	)

);
```

_Пример_:

```php
$sms = new plugin_sms($settings["api_id"]["value"]);
$response = $sms->sms_send($phoneTo, $text, $sender);
$log->id_sms = $response["ids"][0];
$log->code = $response["code"];
$log->status = $sms->response_code["status"][$log->code];
$costInfo = $sms->sms_cost($phoneTo, $text);
$log->cost = $costInfo["price"];
$log->count = $costInfo["number"];
$log->save();
```

_Методы_:

| Имя метода          | Описание                                                                    | Param                                                                      | Return                                                                   |
| ------------------- | --------------------------------------------------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| **__construct**     | _public_                                                                    | $api_id = null, $login = null, $pwd = null                                 | -                                                                        |
| **sms_send**        | _public_ отправить смс                                                      | $to, $text, $from = null, $time = null, $test = false, $partner_id = 14964 | array('ids' =>.., 'code' =>..)                                           |
| **sms_status**      | _public_ статус сообщения                                                   | $id                                                                        | $this->curl( $url, $params )                                             |
| **sms_cost**        | _public_ стоимость                                                          | $to, $text                                                                 | array('code' =>.., 'price' =>.., 'number' =>..)                          |
| **my_balance**      | _public_ получить статус                                                    | -                                                                          | array('code' =>.., 'balance' =>..)                                       |
| **my_limit**        | _public_ дневной лимит                                                      | -                                                                          | array('code' =>.., 'total' =>.., 'current' =>..)                         |
| **my_senders**      | _public_ список одобренных отправителей                                     | -                                                                          | array('code' =>.., 'senders' =>..)                                       |
| **auth_get_token**  | _private_ получить токен авторизации                                        | -                                                                          | $this->token                                                             |
| **auth_check**      | _public_ проверка авторизации                                               | -                                                                          | $this->curl( $url, $params )                                             |
| **stoplist_add**    | _public_ исключить номер из рассылки                                        | $stoplist_phone, $stoplist_text                                            | $this->curl( $url, $params )                                             |
| **stoplist_del**    | _public_ вернуть номер в рассылку                                           | $stoplist_phone                                                            | $this->curl( $url, $params )                                             |
| **stoplist_get**    | _public_ получить номера исключенные из рассылки                            | -                                                                          | array('code' =>.., 'stoplist' =>..)                                      |
| **sms_ucs**         | _public_ отправить СМС сообщения, из ПО R-Keeper CRM (RKeeper) компании UCS | -                                                                          | $this->curl( $url, $params )                                             |
| **get_sha512**      | _private_ получить хеш                                                      | -                                                                          | $this->sha512                                                            |
| **curl**            | _private_ передача данных на сервер и получение ответов                     | $url, $params = array()                                                    | $result                                                                  |
| **get_auth_params** | _private_ получить авторизационные параметры                                | -                                                                          | array('login' =>.., 'token' =>.., 'sha512' =>..) or array('api_id' =>..) |
| **translit**        | _public_ транслитерация текста                                              | $text                                                                      | str транслитерированный текст                                            |


## Примеры

[**Содержание**](#Содержание)

Первым шагом создаем шаблон страницы - по сути это структура нашей страницы. Он может быть использован как на одной странице, так и на нескольких.

**Шаблон**

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Document</title>
</head>
<body>
    <section class="container">
        {{ module('module_test.main') }} <!-- вызов модуля, который будем создавать -->
    </section>
    <script type="text/javascript" src="https://code.jquery.com/jquery-3.3.1.min.js"></script>
</body>
</html>
```

Далее в меню `Страницы` нажимаем кнопку `Добавить` заполняем поля `Заголовок` и `Псевдоним` (последний должен состоять из латинских символов и чисел). Далее попадаем в меню редактора страницы, назначение шаблона происходит в поле `Шаблон`.

![](https://downloader.disk.yandex.ru/preview/51e13620022e36b291e9e3a77d624fe67c8a3625616d6c1d03dd1791b1c26b9a/5b993e01/xzQpX45O2WF8_Z1k5mvpFc5Z_qBz-6TIrpOfvYD8Wtn5WA9gmv-h8rWOvOB5sTTNrA1RdhkVgzD03iE7ojanrw%3D%3D?uid=0&filename=SE6_add_page.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=2048x2048)

![](https://downloader.disk.yandex.ru/preview/fb50f410bad2d06b0b454d1f6f9f4495925f4239da04d58fdc1c406d5e865e7b/5b993e5d/xzQpX45O2WF8_Z1k5mvpFbzSqNuWT933ddhHlga8jVYfuYLPL6QDxArEyRMpmqRCPX8DuPQGHayi2DGcbq_pUQ%3D%3D?uid=0&filename=SE6_edit_page.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=2048x2048)

Далее приступаем к созданию модуля. Нажимаем на кнопку добавить модуль (в меню `Структура`), заполняем `Псевдоним модуля` (латинские, более 3 символов). Нажимаем `Добавить`.

![](https://downloader.disk.yandex.ru/preview/5c2e72420148109199be5e8bccd174b39eb11f5bf0a28fb1fe9e4eca925fc1b6/5b993e8f/xzQpX45O2WF8_Z1k5mvpFdbzzTVGuE93ge0veKpBO9sDtOGbwjpuF4BsQjlhhgahDpV6uYY_ZShJtkVHfFf09A%3D%3D?uid=0&filename=SE6_creating_module.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=2048x2048)

После этого создаем верстку модуля:

**HTML**

```html
<div class="module">
    <form class="form" id="form" method="post" action="{{ handler }}">
        <p><input type="text" name="name" value=""></p>
        <p><input type="submit"></p>
    </form>
</div>
```

Прописываем стили:

**CSS**

```css
.module {
    text-align: center;
}

.form {
    width: 300px;
    margin: 0 auto;
    padding: 10px;
}
```

Пишем серверную часть кода:

**Контроллер**

```php
class ModuleTest_Controller extends Controller
{
    public function Main($args = false)
    {
        parent::Main($args);
    }

    public function Handler()
    {
        $this->ReturnInput();
    }

    private function ReturnInput()
    {
        $response = array();

        $name = trim($_REQUEST['name']);

        if($name) {
            $response['name'] = $name;
            echo json_encode($response);
        }
    }

}
```

После переходим к скриптам клиентской части:

**JavaScript**

```javascript
$("#form").on('submit', function(e){
    e.preventDefault();
    var form = $(this);
    $.ajax({
        url: form[0].action,
        type:"post",
        dataType: 'json',
        data: form.serialize(),
        success:function(data){
            if(data.name) {
                alert(data.name);
            }
        }
    });
});
```

# Меню Ресурсы

[**Содержание**](#Содержание)

![](https://downloader.disk.yandex.ru/preview/160efb4f7184276426e88bb1a2c2e835574fd8a133e1d6a215f52f29acdf8ace/5b968bdc/xzQpX45O2WF8_Z1k5mvpFdX512rUslPxBDS9tEgrJEXCjPwYp84eQvCUgUxtfAK0tTxtG5EmMyUy3Ji4wbL4ew%3D%3D?uid=0&filename=SE6_resources.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=2048x2048)

Меню `Ресурсы` является аналгогом проводника по директориям сайта. Во вкладке `Действия` (1) он позволяет (2):

- _загружать файлы_ поддерживается групповая (но не древовидная) загрузка файлов
- _создавать директории_
- _создавать файлы_

![](https://downloader.disk.yandex.ru/preview/c04cb855560158f4d5ed87eaa3180a7b6b2763cc73fac8fd639b92d68cf24d98/5b967b48/xzQpX45O2WF8_Z1k5mvpFZUsY_1xEi_7gjFDGoYX51cyTBZczIdo2qXCI_xyDKqXbN2SjAltCpGbUvYRYZzHFg%3D%3D?uid=0&filename=SE6_resources_actions.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=1360x669)

Все текстовые файлы сайта можно редактировать, при двойном клике по файлу в данном разделе меню.

![](https://downloader.disk.yandex.ru/preview/45c446fb279e85cb99cd122c850dc61385d89c28a6e1150183a97c482dba7017/5b967c68/xzQpX45O2WF8_Z1k5mvpFS4hKuonk19CBebbdHudkaJKFdi4Bq7CAobw85xKMvZyZ3hI1vKGTvym6TdFyHljAw%3D%3D?uid=0&filename=SE6_resources_edit.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=1360x669)

Вставка ссылки на файл в шаблоне страницы осуществляется через следующиий синтаксис `<script type="text/javascript" src="js/jquery.tm-pb-simple-slider.js"></script>`. Или в [следующем порядке](https://docviewer.yandex.ru/view/34149234/htmlimage?id=fefr-72hxtt6rbankr2osdqcq17aocrww3impm84xu6t8iuylrgp2cq1x1nw6zvng4kkqx84dsvyi4pjtt1912myran0nre5wcls2ijp&name=image-Y7dXtPn0eYsj08xp5w.gif&dsid=dfb5ae6514528f1718818abb159268db): `Структура` > `Действия` > `Вставить файл`.

# Меню Страницы

[**Содержание**](#Содержание)

![](https://downloader.disk.yandex.ru/preview/74ec1ac52a12de4e82fa1ae55772fb9970d1aa5388e3601ca6271456f54bd2d1/5b968352/xzQpX45O2WF8_Z1k5mvpFc7Rap8iGMKCBKKBBara5hLFPfQpiae07Ptcfj6-yx8MRSAUseYzJci_x7s_t5BjCw%3D%3D?uid=0&filename=SE6_pages.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=1360x669)

В меню страницы расположена информация по страницам сайта и редактор навигации.

По умолчанию в таблице выводятся следующие поля:
- _Псевдоним_ (присваивается при создании страницы и не меняется в последствии); псевдоним используется для [ссылок](#Подменю-Редактор-шаблона) на эту страницу `<a href="{{ url('aspecialists') }}">Ссылка</a>`
- _Заголовок_
- _Шаблон_
- _URL_
- _Доступ_

В **редакторе страницы** можно указать:

- _Содержание_ (1)
    - _Заголовок_
    - _Шаблон_
    - _URL ссылка_
    - _Язык страницы_
    - _Доступ_
- _SEO_ (2)
    - _Заголовок страницы_
    - _МЕТА-заголовок_
    - _Ключевые слова_
    - _META-описание_

![](https://downloader.disk.yandex.ru/preview/988a3e190d3edb20183fdf2196f7058f2f24afbf824780c3702b51f671173230/5b968588/xzQpX45O2WF8_Z1k5mvpFWT2X59URR95H_HwSq4R-XGGrstM4HeLW7v1eANNyLnQi2OAlh7ummGhm4fjIVIx_A%3D%3D?uid=0&filename=SE6_pages_edit.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=1360x669)

![](https://downloader.disk.yandex.ru/preview/da235f901c6f669f2c0382e67565c41129d449c0025fc3dcee0762a0e58b1d97/5b96897f/xzQpX45O2WF8_Z1k5mvpFbzvoLScXbJlib3Twy8yv2m4WcEqotDsPwO1p4nMjtfkouayN_g8dIUfLSNryB240Q%3D%3D?uid=0&filename=SE6_pages_edit_seo.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=2048x2048)

Так же здесь редактируется **навигация** по сайту во вкладке `Навигация` (1). Поддерживается несколько меню на сайте, добавить дополнительные можно через кнопку `+ Меню` (2).

![](https://downloader.disk.yandex.ru/preview/56e664fee09b7bcbdcf16e850744dec21c92102171e28fe24568c6b560bbbff5/5b968fe4/xzQpX45O2WF8_Z1k5mvpFTIYqh1CtQRxU48Kzs0z53j4jANjdef33xQOvT90UXZfg2SpWHGaAagu_gFcVRp65Q%3D%3D?uid=0&filename=SE6_pages_navigation.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=2048x2048)


# Меню Разделы

[**Содержание**](#Содержание)

![](https://downloader.disk.yandex.ru/preview/5299002dbe768b54cdb0cc0474860dd716bd02ec0717232f9d28f016bd13bf61/5b969738/xzQpX45O2WF8_Z1k5mvpFULC9ID3VDBAyZLwb0a3OaU0WFKzFW8K4aQ3dSKNhV_HuOFCcHVJ0nbKULhR0PeMRw%3D%3D?uid=0&filename=SE6_sections.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=2048x2048)

- **Управление разделами** и их записями на сайте осуществляется в меню `Разделы` (1)
- **Список разделов** расположен в верхней части интерфейса (2). Редактирование раздела производится при нажатии на кнопку `Настройки` (4). ![](https://downloader.disk.yandex.ru/preview/b27a25c4916e0525a71a752ffd1bcf82bed15b9023b323c895cbdfb3a87550ab/5b96b31b/xzQpX45O2WF8_Z1k5mvpFSmBWspcmBZwr2nPGy2wS7VF6olQU3ISZUrVg3slp0jacC9NWfJwJwWzWguRwPhwmQ%3D%3D?uid=0&filename=SE6_sections_editor.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=2048x2048) **Редактор раздела** имеет следующие поля:
    - _Настройки_
        - _Псевдоним_
        - _Наименование_
        - _Родительская страница_
        - _Шаблон ссылки на страницы записей_
        - _Шаблон ссылки категорий_
        - _Шаблон для позиции_
        - _Шаблон для категории_
        - _Доступ_
    - _Значения_ (список)
        - Карточка элемента: _Наименование_
        - Карточка элемента: _Код_
        - Карточка элемента: _Группа_
        - Карточка элемента: _Тип элемента_
        - Карточка элемента: _Подсказка_
        - Карточка элемента: _Значения по умолчанию_
        - Карточка элемента: _Мин.значение_
        - Карточка элемента: _Макс.значение_
        - Карточка элемента: _Описание_
        - Карточка элемента: _Активен_ (bool)
        - Карточка элемента: _Обязательное_ (bool)
    - _Параметры_
        - _Размер картинки_
        - _Размер превью_
- Разделы в свою очередь делятся на **категории**, управление которыми можно открыть нажав кнопку `Категории` (3). Их отображение также расположено слева от списка записей (5). ![](https://downloader.disk.yandex.ru/preview/30e91b09c361e3cdb2d578223c60055e2e570bacb5ec341bad6f50b22743e806/5b96b48e/xzQpX45O2WF8_Z1k5mvpFcnPpakQLh3ocxZp-kNXXVWPYP7B90xoQ457awLyRhVYCKM40NfuWZUQjiofdxbPNg%3D%3D?uid=0&filename=SE6_sections_editor_category.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=2048x2048) **Редактор категории**, в свою очередь, имеет следующие поля:
    - _Основная информация_
        - _Наименование_
        - _Родитель_
        - _Код страницы_
        - _Отображать на сайте_ (bool)
        - _краткое описание_
    - _Изображения_ (список изображений)
    - _SEO_
        - _Заголовок страницы_
        - _META-title_
        - _Ключевые слова_
        - _META-описание_
- В таблице расположенны **записи** раздела с указанием категории (6). ![](https://downloader.disk.yandex.ru/preview/8d9bbe508b7346619a688945e84c617c0cc2d52d72192d08160c31d8730a4818/5b96b5cd/xzQpX45O2WF8_Z1k5mvpFaPN_xVfXczsPfDBJaYlT1N4nkuputQFvv49Bxn5B3ZYJMACb4Nbstfw9_LUZ3gJog%3D%3D?uid=0&filename=SE6_sections_editor_entry.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=2048x2048) **Редактор записи** имеет следующие поля:
    - _Содержание_
        - _Заголовок_
        - _Уникальный код_
        - _Альтернативный URL_
        - _Категория_
        - _Краткое описание_
        - _Доступ_
        - _Похожие_
    - _Дополнительно_ (`Значения` из `Списка разделов`)
    - _Изображения_ (список изображений)
    - _Файлы_ (список файлов)
    - _SEO_
        - _Заголовок страницы_
        - _МЕТА-заголовок_
        - _Ключевые слова_
        - _META-описание_

Вставка ссылки на разделы в контроллере модуля осуществляется через следующиий синтаксис: `this->sectionAlias = 'home';`, где `home` имя раздела. Напомню, что [вставка модуля в шаблон страницы](#Модули) осуществляется через синтаксис `{{ module('banner_block.main')}}`, где `banner_block.main` имя модуля.

```php
class BannerBlock_Controller extends Controller
{

    public function Handler($args = false)
    {

    }

	public function Main($args = false)
	{
	    $this->sectionAlias = 'home';

		parent::Main($args);
	}
}
```

# Меню Изображения

[**Содержание**](#Содержание)

Все изображения сайта сгрупированны в разделе `Изображения`. Здесь можно добавлять, удалять, переименовывать и группировать по дитекториям наши изображения.

![](https://downloader.disk.yandex.ru/preview/3fb4db2c1d02f8a8ab0fa4eb5bbb68d6142ca3bb92cf9d70bf815eacb535a721/5b993f2f/xzQpX45O2WF8_Z1k5mvpFSJ29o8ZpGLI4OE_JbjboQrMB1Qkf9ilI4yglvmHM6K7o8atHPywqx4q55v-Wx92yQ%3D%3D?uid=0&filename=SE6_images.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=2048x2048)

# Меню Заявки

[**Содержание**](#Содержание)

TODO делать раздел Заявки

# Меню Пользователи

[**Содержание**](#Содержание)

В данном разделе хранится информация по пользователям. Существует две вкладки: `Контакты` - где хранится непосредственная инфомрация по пользователям и `Настройки` - где можно определять дополнительные параметры для контактов, эти параметры можно объединять в группы.

![](https://downloader.disk.yandex.ru/preview/78bfb5e283275a4fac771deea35b98f20f4087bea6dcf460ea8fae2ef01b86b5/5b991d39/xzQpX45O2WF8_Z1k5mvpFflWaP07xDmpdogt-Ep92EhswBRiodARcloyV-b96wFoAyYZf5atDQdE1AbygHCrVA%3D%3D?uid=0&filename=SE6_users.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=2048x2048)

Редактор контакта выглядит следующим образом:

![](https://downloader.disk.yandex.ru/preview/f8de84365724463eb4d078de83526a21b3630165659f539c765e3137bd911c63/5b991f9e/xzQpX45O2WF8_Z1k5mvpFW99zZ3PsIBffyULFggq7EDxnmkhmvffEb-VSMNeFUO4kawla8FB5vmbPMuVMyzqzg%3D%3D?uid=0&filename=SE6_users_editor.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=2048x2048)

Существует две основные вкладки (1) `Контакт` - где содержится основная информация по пользователю, `Приглашенные` - где перечисляются пользователи, которых пригласил данный пользователь.

Вкладка `Контакт` имеет поля:

- _Фотография пользователя_
- `ФИО`
- `Дата рождения`
- `Пол`
- `Телефон`
- `Email`
- `Логин`
- `Пароль`
- `Рекомендатель` (пользователь пригласивший рассматриваемого)
- `Дополнительная информация` (2) (содержит дополнительные произвольно задаваемые параметры, которые можно сортировать по категориям)
- `Доступ`
- `Активен` (чекбокс)
- `Зарегестрирован` (отображается дата регистрации пользователя)


# Меню Редактор

[**Содержание**](#Содержание)

TODO делать раздел Редактор

# Меню Настройки

[**Содержание**](#Содержание)

Меню `Настройки` имеет следующую структуру-поля:

- `Настройки сайта`
    - `Настройки сайта`
        - `Наименование проекта`
        - `Название папки`
        - `Доменное имя`
        - [`Язык по умолчанию`](#Мультиязычность)
        - `E-mail администратора`
        - `Телефоны для СМС информирования`
        - `Отправитель СМС по умолчанию`
        - `Файл robots.txt`
- `Уведомления`
    - `Шаблоны` (уведомлений)
        - `Наименование`
        - `Тема`
        - `Значение`
            - `Email`
            - `SMS`
        - `Получатель`
        - `Отправитель`
        - `Триггеры`
        - `Шаблон`
        - `Включено` (чекбокс)
    - `Триггеры` (индетификаторы события для запуска рассылки)
        - `Наименование`
        - `Код`
        - `Уведомления`
    - `Логи`
- `Доступ` (к админке)
    - `Пользователи` (список с добавлением/удалением)
    - `Роли` (список с добавлением/удалением)



# Мультиязычность

[**Содержание**](#Содержание)

Настройка языка сайта осуществляется на вкладке `Настройки` (1) > `Настройки сайта` (2) > `Язык по умолчанию` (3)

![](https://downloader.disk.yandex.ru/preview/36b557478bfec8f51c9dbefa214e00f92d45042518bd3d40db543f2bec271a80/5b97f158/xzQpX45O2WF8_Z1k5mvpFXKHqRnLyMyoEdA-fvbqnZbQAF8uQiQkGAbeb_HJGMswZwArqifQOQRZ3S6hH3zGZg%3D%3D?uid=0&filename=SE6_language.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=1345x669)

Переключение языка происходит в селекторе (1). При необходимости добавить или удалить из списка язык: нажмите на значек шестеренки рядом с пунктом `Язык по умолчанию` (2)

![](https://downloader.disk.yandex.ru/preview/833185b6e343e84367c064b83f02cda33fa6c60cd3a6fd5b4d5c4c22ed976df2/5b97f390/xzQpX45O2WF8_Z1k5mvpFUdakaurLZV8ja8kKgTrebSPQer9JitgFKVIsWAiVq213uiVuP-O1yP70ScHE3vgBA%3D%3D?uid=0&filename=SE6_language2.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=1345x669)

Далее попадаем в _список всех языков_. Для удаления языка выберите язык (3), появится кнопка удалить (2), нажмите на нее. Для добавления языка нажимаем `Добавить` (1)...

![](https://downloader.disk.yandex.ru/preview/c47dc6429e30b15bb3027f6a958b83400881c5624eb5d0f82e897ecbc9368ff0/5b97f570/xzQpX45O2WF8_Z1k5mvpFeGwHzRNXndd4HwKRqsLZVYB1NOuVFShPJrdA0G8kmX-uFDDOZ1hMYnty7GvC_d-Ww%3D%3D?uid=0&filename=SE6_language3.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=1345x669)

... при нажатии кнопки `Добавить` попадаем в меню _создания языка_

![](https://downloader.disk.yandex.ru/preview/af0ed3ddd09a5f7ccd74e9f4c089caffabaf27d9633153ddf15256e8d79f53a6/5b97f75e/xzQpX45O2WF8_Z1k5mvpFUakHX6JASFtOiD9IFc6fNa8SC_73_FTdQiTuGMgC3JOa9hchraFGed9nro12HaRJA%3D%3D?uid=0&filename=SE6_language4.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=1345x669)

Далее в таблице приведены **коды языков**:

| Язык        | Код (ISO 639-1) |
| ----------- | --------------- |
| Английский  | en              |
| Арабский    | ar              |
| Испанский   | es              |
| Китайский   | zh              |
| Немецкий    | de              |
| Русский     | ru              |
| Французский | fr              |

[Полный список кодов языков](https://ru.wikipedia.org/wiki/%D0%9A%D0%BE%D0%B4%D1%8B_%D1%8F%D0%B7%D1%8B%D0%BA%D0%BE%D0%B2)

**Язык страницы** можно указать отдельно. Для этого пройдем в `Страницы` > выбираем страницу и двойным щелчком переходим в _редактор страницы_ > `Содержание` > `Язык страницы`

![](https://downloader.disk.yandex.ru/preview/7dc3ea462de8e550be9d9571e5d68da07696fb1d86f06d7ac8bf0cba79a5d8a5/5b97ff3f/xzQpX45O2WF8_Z1k5mvpFScQ6FLtqbN12JUiHJGirRugO70Bs9eWgY0HPpclAgBUJYIZRgpy-b-TqChvsZl5Zg%3D%3D?uid=0&filename=SE6_language_page.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=1345x669)

Так же есть возможность и **язык интерфейса админки** указать отдельно, для этого достаточно указать язык в верхнем правом углу.

![](https://downloader.disk.yandex.ru/preview/351157a8ea9aa23c2ced15581d488e229f91630e8b919bec7e87af4c9c0c50fd/5b992523/xzQpX45O2WF8_Z1k5mvpFS-pLXHWo6k7tpVoBGPjgJVYrkvyTANu14ShpuUREO6-c2VB497gXpUTE_Ooyizo7w%3D%3D?uid=0&filename=SE6_language5.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=2048x2048)



[**Содержание**](#Содержание)
