Директива прерывает выполнение шаблона или подшаблона ([вызываемого блока](https://github.com/kobezzza/Snakeskin/wiki/block)) и возвращает результат его работы или заданное значение.

## Декларация

Только внутри шаблонов или внешних прототипов / блоков.

## Примеры
### Простой вызов

Шаблон

```
{template foo()}
	foo
	{return}
{/template}
```

Результат

```html
foo
```

### Явное задание возвращаемого значения

Шаблон

```
{template foo()}
	foo
	{return 1}
{/template}
```

Результат

```html
1
```

### Вызов внутри блочной директивы

Шаблон

```
{template foo()}
	{forEach [1, 2, 3, 4] => el}
		{el}
		{return} /// forEach прервёт своё выполнение
	{/forEach}
{/template}
```

Результат

```html
1
```

### Вызов внутри [прототипа](https://github.com/kobezzza/Snakeskin/wiki/proto)

Шаблон

```
{template foo()}
	{proto hello() =>}
		foo
		{return}
	{/proto}

	bar
{/template}
```

Результат

```html
foo
```

### Вызов внутри [вызываемого блока](https://github.com/kobezzza/Snakeskin/wiki/block)

Шаблон

```
{template foo()}
	{block hello() =>}
		foo
		{return} /* В случае вызова внутри вызываемого блока,
			то return вернёт значение локальной функции */
	{/block}

	bar
{/template}
```

Результат

```html
foo bar
```