Директива вставляет код декларации script с заданными параметрами.

## Декларация

Только внутри шаблонов или внешних прототипов / блоков, необходим закрывающий [end](https://github.com/kobezzza/Snakeskin/wiki/%D0%94%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0,-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end,-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9#%D0%94%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end).

## Таблица обозначений

**js**

```
text/javascript
```

**dart**

```
application/dart
```

**coffee**

```
application/coffeescript
```

**ts**

```html
application/typescript
```

**cljs**

```html
application/clojurescript
```

**ls**

```html
application/livescript
```

**json**

```html
application/json
```

**html**

```html
text/html
```

## Примеры
### Использование значения по умолчанию (js)

Шаблон

```
#{script}
	var a = {};
#{/script}
```

Результат

```html
<script type="text/javascript">
	var a = {};
</script>
```

### Явное указание типа

Шаблон

```
#{script ts}
	var a = {};
#{/script}
```

Результат

```html
<script type="application/typescript">
	var a = {};
</script>
```

### Указание собственного типа

Шаблон

```
#{script application/myscript}
	a = 'foo';
#{/script}
```

Результат

```html
<script type="application/myscript">
	a = 'foo';
</script>
```

Допускается использование переменной (`#{ ... }` или `${ ... }`).

```
{var type = 'application/myscript'}
#{script ${type}}
	a = 'foo';
#{/script}
```

Результат

```html
<script type="application/myscript">
	a = 'foo';
</script>
```

### Задание произвольных атрибутов

*(используется синтаксис [attr](https://github.com/kobezzza/Snakeskin/wiki/attr))*

Шаблон

```
#{script js class = foo}
	var a = {};
#{/script}
```

Результат

```html
<script type="text/javascript" class="foo">
	var a = {};
</script>
```

Шаблон

```
#{script (class = foo)}
	var a = {};
#{/script}
```

Результат

```html
<script type="text/javascript" class="foo">
	var a = {};
</script>
```