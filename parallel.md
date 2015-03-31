Директива создаёт конструкцию [async.parallel](https://github.com/caolan/async#parallel).

## Декларация

Везде, необходим закрывающий [end](https://github.com/kobezzza/Snakeskin/wiki/%D0%94%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0,-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end,-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9#%D0%94%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end).

**Дополнительные директивы:** [callback](https://github.com/kobezzza/Snakeskin/wiki/callback), [final](https://github.com/kobezzza/Snakeskin/wiki/callback#final).

## Примеры
### Использование без финального callback

```
{parallel}
	{() => cb}
		...
		{void cb()}
	{/}

	{() => cb}
		...
		{void cb()}
	{/}
{/parallel}
```

### Использование с финальным callback

```
{parallel}
	{() => cb}
		...
		{void cb()}
	{/}

	{() => cb}
		...
		{void cb()}
	{/}

{final => err, res}
	...
{/final}
```

### Сброс выполнения

Для сброса выполнения используются директивы `break` (генерирует ошибку и управление переходит в final) и `continue` (сброс текущего callback).

```
{parallel}
	{()}
		...
		{continue}
	{/}

	{()}
		...
		{break} /* можно передать ошибку (по умолчанию false), 
			например, {break new Error(...)} */
	{/}

	{() => cb}
		...
	{/}

{final => err, res}
	...
{/final}
```