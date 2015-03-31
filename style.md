Директива вставляет код декларации style с заданными параметрами.

## Декларация

Только внутри шаблонов или внешних прототипов / блоков, необходим закрывающий [end](https://github.com/kobezzza/Snakeskin/wiki/%D0%94%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0,-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end,-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9#%D0%94%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end).

## Таблица обозначений

**css**

```
text/css
```

## Примеры
### Использование значения по умолчанию (css)

Шаблон

```
#{style}
	.foo {}
#{/style}
```

Результат

```html
<style type="text/css">
	.foo {}
</style>
```

### Явное указание типа

Шаблон

```
#{style css}
	.foo {}
#{/style}
```

Результат

```html
<style type="text/css">
	.foo {}
</style>
```

### Указание собственного типа

Шаблон

```
#{style text/stylus}
	a = 1;
#{/style}
```

Результат

```html
<style type="text/stylus">
	a = 1;
</style>
```

Допускается использование переменной (`#{ ... }` или `${ ... }`).

```
{var type = 'text/stylus'}
#{style ${type}}
	a = 1;
#{/style}
```

Результат

```html
<style type="text/stylus">
	a = 1;
</style>
```

### Задание произвольных атрибутов

*(используется синтаксис [attr](https://github.com/kobezzza/Snakeskin/wiki/attr))*

Шаблон

```
#{style css class = foo}
	.foo {}
#{/style}
```

Результат

```html
<style type="text/css" class="foo">
	.foo {}
</style>
```

Шаблон

```
#{style (class = foo)}
	.foo {}
#{/style}
```

Результат

```html
<style type="text/css" class="foo">
	.foo {}
</style>
```