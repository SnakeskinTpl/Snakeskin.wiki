Директива вставляет код декларации link с заданными параметрами.

## Декларация

Только внутри шаблонов или внешних прототипов / блоков, необходим закрывающий [end](https://github.com/kobezzza/Snakeskin/wiki/%D0%94%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0,-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end,-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9#%D0%94%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end).

## Таблица обозначений

**css**

```
type="text/css" rel="stylesheet"
```

**acss**

```
type="text/css" rel="alternate stylesheet"
```

## Примеры
### Использование значения по умолчанию (css)

Шаблон

```
{link}http://bar.com/foo.css{/link}
```

Результат

```html
<link type="text/css" rel="stylesheet" href="http://bar.com/foo.css"/>
```

### Явное указание типа

Шаблон

```
{link acss}http://bar.com/foo.css{/link}
```

Результат

```html
<link type="text/css" rel="alternate stylesheet" href="http://bar.com/foo.css"/>
```

### Задание произвольных атрибутов

*(используется синтаксис [attr](https://github.com/kobezzza/Snakeskin/wiki/attr))*

Шаблон

```
{link css class = foo}http://bar.com/foo.css{/link}
```

Результат

```html
<link type="text/css" rel="stylesheet" href="http://bar.com/foo.css" class="foo"/>
```

Шаблон

```
{link (class = foo)}http://bar.com/foo.css{/link}
```

Результат

```html
<link type="text/css" rel="stylesheet" href="http://bar.com/foo.css" class="foo"/>
```