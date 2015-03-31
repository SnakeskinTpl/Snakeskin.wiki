Директива декларирует подшаблон (вызываемый блок), который может неоднократно применяться в рамках своего родительского шаблона.

Имя блока может состоять из символов латинского алфавита, цифр, знака подчёркивания (`_`) и знака доллара (`$`) и не может начинаться с цифры.

Названия блоков лежат в отдельном пространстве имён, поэтому они могут совпадать с названиями существующих шаблонов, прототипов, констант и т.д.. В пределах одного шаблона не может быть 2-х блоков с одинаковым именем, т.к. все блоки хранятся в единой глобальной области своего шаблона вне зависимости от места своей декларации.

Вызываемые блоки являются функциями, которые добавляются в пространство имён `шаблон.Blocks`, для вызова созданного блока необходимо использовать [callBlock](https://github.com/kobezzza/Snakeskin/wiki/callBlock), например, `{callBlock названиеБлока()}`.

`this` внутри блока ссылается на `this` шаблона.

## Декларация

Внутри шаблонов или внешних прототипов / блоков, или в глобальной области, необходим закрывающий [end](https://github.com/kobezzza/Snakeskin/wiki/%D0%94%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0,-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end,-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9#%D0%94%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end).

## Примеры
### Простой блок

Шаблон

```
{template foo()}
	{block hello()}
		Hello world!
	{/block}

	{call blocks.hello()}
	{call blocks.hello()}
{/template}
```

Результат

```html
Hello world! Hello world!
```

### Блок с входными параметрами

Шаблон

```
{template foo()}
	{block hello(name = 'world')}
		Hello {name}!
	{/block}

	{call blocks.hello()}
	{call blocks.hello('friend')}
{/template}
```

Результат

```html
Hello world! Hello friend!
```

### Блок с заданием [with](https://github.com/kobezzza/Snakeskin/wiki/with) в списке входных параметров

Шаблон

```
{template foo()}
	{blocks hello(@params)}
		Hello {@name}!
	{/blocks}

	{call blocks.hello({name: 'friend'})}
{/template}
```

Результат

```html
Hello friend!
```

### Вызов блока в месте декларации

Шаблон

```
{template foo()}
	{block hello(name) => 'friend'}
		Hello {name}!
	{/block}
{/template}
```

Результат

```html
Hello friend!
```

### Рекурсивный вызов блока

Шаблон

```
{template foo()}
	{block begin(i)}
		{i}

		{if i}
			{call blocks.begin(--i)}
		{/if}
	{/block}

	{call blocks.begin(5)}
{/template}
```

Результат

```html
5 4 3 2 1 0
```

В отличии от [прототипов](https://github.com/kobezzza/Snakeskin/wiki/proto) рекурсия в блоках не оптимизируется транслятором.

### Использование ссылки &

Шаблон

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

Результат

```html
5 4 3 2 1 0
```

### Декларация в глобальной области

Шаблон

```
/* Блок, размещённый в глобальной области,
 обязательно должен идти перед декларацией шаблона,
 к которому он относится */
{block foo->hello(name)}
	Hello {name}!
{/block}


{template foo()}
	{call blocks.hello('friend')}
{/template}
```

Результат

```html
Hello friend!
```

В случае декларации блока в глобальной области необходимо указывать название шаблона, которому принадлежит блок, общая формула такая: 

```
{block названиеШаблона->названиеБлока}
```