Директива создаёт конструкцию [async.waterfall](https://github.com/caolan/async#waterfall).

## Декларация

Везде, необходим закрывающий [end](https://github.com/kobezzza/Snakeskin/wiki/%D0%94%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0,-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end,-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9#%D0%94%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end).

**Дополнительные директивы:** [callback](https://github.com/kobezzza/Snakeskin/wiki/callback), [final](https://github.com/kobezzza/Snakeskin/wiki/callback#final).

**Короткая форма callback:** `()`

```
{callback => err, res} ... {/callback}
{() => err, res} ... {/}
```

## Примеры
### Использование без финального callback

```
{waterfall}
	{() => cb}
		...
		{void cb(1)}
	{/}

	{() => num, cb}
		...
		{void cb()}
	{/}
{/waterfall}
```

### Использование с финальным callback

```
{waterfall}
	{() => cb}
		...
		{void cb(1)}
	{/}

	{() => num, cb}
		...
		{void cb(num)}
	{/}

{final => err, res}
	...
{/final}
```

### Сброс выполнения

Для сброса выполнения используются директивы `break` (генерирует ошибку и управление переходит в final) и `continue` (переход на следующую итерацию).

```
{waterfall}
	{()}
		...
		{continue} /* можно передать параметры, 
			например, {continue a, b} */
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