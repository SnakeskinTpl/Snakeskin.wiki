Директива создаёт цикл типа `for`, синтаксис идентичен с аналогичным JavaScript.

## Декларация

Везде, необходим закрывающий [end](https://github.com/kobezzza/Snakeskin/wiki/%D0%94%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0,-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end,-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9#%D0%94%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end).

## Примеры
### Простой перебор массива

Шаблон

```
{var arr = [1, 2, 3]}

/// Т.к. переменные Snakeskin имеют блочную область видимости,
/// то i будет доступен только внутри for
{for var i = 0; i < arr.length; i++}
	{arr[i]}
{/for}
```

Результат

```html
1 2 3
```

### Простой перебор объекта

Шаблон

```
{var obj = {a: 1, b: 2}}

/// Т.к. переменные Snakeskin имеют блочную область видимости,
/// то key будет доступен только внутри for
{for var key in obj}
	{key}
{/for}
```

Результат

```html
a b
```

### Сброс итераций

Для сброса итераций используются директивы `break` и `continue`.

Шаблон

```
{var obj = {a: 1, b: 2}}
{for var key in obj}
	{if !obj.hasOwnProperty(key)}
		{continue}
	{/if}

	{key}
	{break}
{/for}
```

Результат

```html
a
```