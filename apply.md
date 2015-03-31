Директива осуществляет вызов указанного прототипа.

## Декларация

Только внутри шаблонов или внешних прототипов / блоков.

**Короткая форма:** `+=`

```
{apply ...}
{+= ...}
```

## Примеры и описание

```
{template foo()}
	{proto hello(name = 'World')}
		Hello {name}!
	{end}

	{apply hello} /// Hello World!
	{apply hello()} /// Hello World!
	{apply hello('Bob')} /// Hello Bob!
{/template}
```

Вызывать прототип можно до того, как он будет декларирован.

```
{template foo()}
	{apply hello}

	{proto hello(name = 'World')}
		Hello {name}!
	{end}
{/template}
```

Внутри прототипов допускается вызов других прототипов.

```
{proto foo->begin}
	{apply f1(1)}
{/proto}

{proto foo->f1(i)}
	{apply f2(i)}
	{apply f2(i + 1)}

	{proto f3(i)}
		{i * 2}
	{/proto}
{/proto}

{template foo()}
	{apply begin} /// 1 2
	{apply f3(2)} /// 4

	{proto f2(i)}
		{i}
	{/proto}
{/template}
```

### Рекурсивный apply

Прототипы поддерживают возможность рекурсии, как в явном виде

```
{template foo()}
	{proto begin(i)}
		{i}

		{if i}
			{apply begin(--i)}
		{/if}
	{/proto}

	{apply begin(5)} /// 5 4 3 2 1 0
{/template}
```

Так и в косвенном

```
{template foo()}
	{proto begin(i)}
		{proto foo(i)}
			{apply begin(i)}
		{/proto}

		{i}

		{if i}
			{apply foo(--i)}
		{/if}
	{/proto}

	{apply begin(5)} /// 5 4 3 2 1 0
{/template}
```

Прототип, организующий косвенную рекурсию должен содержаться внутри своей пары.

### Ссылка &

Специальная ссылка `&` позволяет применить прототип внутри его декларации (рекурсия) без указания его имени, обычно применяется в анонимных прототипах.

```
{template foo()}
	{proto (i) => 5}
		{i}

		{if i}
			{apply &(--i)}
		{/if}
	{/proto}
{/template}
```