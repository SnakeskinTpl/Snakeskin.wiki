Директива вставляет код подключения заданной библиотеки из указанной CDN. При декларации обязательно нужно указывать версию подключаемой библиотеки.

```
jQuery@2.0
```

Допускается явная и неявная декларация CDN:

```
jQuery@2.0 yandex
jQuery@2.0 /// Будет взят первый возможный источник
```

## Декларация

Только внутри шаблонов или внешних прототипов / блоков.

## Список библиотек

* **angularJS**: google, yandex;
* **dojo**: google, yandex;
* **extCore**: google, yandex;
* **jQuery**: google, yandex;
* **jQueryMobile**: google, yandex;
* **jQueryUI**: google, yandex;
* **mootools**: google, yandex;
* **prototype**: google, yandex;
* **script.aculo.us**: google, yandex;
* **swfObject**: google, yandex;
* **three.js**: google;
* **webFontLoader**: google;
* **bootstrap**: maxcdn, yandex;
* **fontAwesome**: maxcdn;
* **underscore.js**: yandex;
* **lodash**: yandex.

## Примеры
### Простое подключение библиотеки

Шаблон

```
{cdn jQueryUI@1.8.0}
```

Результат

```html
<link type="text/css" rel="stylesheet" href="http://ajax.googleapis.com/ajax/libs/jqueryui/1.8.0/themes/smoothness/jquery-ui.css"/>
<script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/jqueryui/1.8.0/jquery-ui.min.js"></script>
```

### Явное указание CDN

Шаблон

```
{cdn jQueryUI@1.8.0 yandex}
```

Результат

```html
<link type="text/css" rel="stylesheet" href="http://yastatic.net/jquery-ui/1.8.0/themes/smoothness/jquery-ui.min.css"/>
<script type="text/javascript" src="http://yastatic.net/jquery-ui/1.8.0/jquery-ui.min.js"></script>
```