Директива осуществляет вызов указанного блока.

## Декларация

Только внутри шаблонов или внешних прототипов / блоков.

**Короткая форма:** `~=`

```
{callBlock ...}
{~= ...}
```

## Примеры и описание

```
{template foo()}
	{block hello(name = 'World')}
		Hello {name}!
	{end}

	{callBlock hello} /// Hello World!
	{callBlock hello()} /// Hello World!
	{callBlock hello('Bob')} /// Hello Bob!
{/template}
```

### Ссылка &

Специальная ссылка `&` позволяет вызвать блок внутри его декларации (рекурсия) без указания его имени.

```
{template foo()}
	{block begin(i)}
		{i}

		{if i}
			{callBlock &(--i)}
		{/if}
	{/block}

	{callBlock begin(5)}
{/template}
```