Выделенная последовательность вырезается при обработке парсером, а затем вставляется без изменений в результирующую функцию (пробельные символы также остаются неизменны). 

Декларация директивы возможно только с помощью [расширенного синтаксиса](https://github.com/kobezzza/Snakeskin/wiki/%D0%9E%D1%81%D0%BD%D0%BE%D0%B2%D1%8B#%D0%A0%D0%B0%D1%81%D1%88%D0%B8%D1%80%D0%B5%D0%BD%D0%BD%D1%8B%D0%B9-%D1%81%D0%B8%D0%BD%D1%82%D0%B0%D0%BA%D1%81%D0%B8%D1%81). Закрывающий `end` может быть либо `#{end cdata}`, либо `#{/cdata}`.

## Декларация

Только внутри шаблонов или внешних прототипов / блоков, необходим закрывающий [end](https://github.com/kobezzza/Snakeskin/wiki/%D0%94%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0,-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end,-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9#%D0%94%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end).

## Примеры
### Простое использование cdata

Шаблон

```
{template foo()}
	/// Блоки внутри cdata не будут обработаны парсером
	#{cdata}
		{if a = 1}
		{/if}
	#{end cdata}

	#{cdata}
		{if a = 1}
		{/if}
	#{/cdata}
{/template}
```

Результат

```html
{if a = 1}
{/if}
{if a = 1}
{/if}
```

### Использование cdata в [Jade-Like синтаксисе](https://github.com/kobezzza/Snakeskin/wiki/Jade-Like-%D1%81%D0%B8%D0%BD%D1%82%D0%B0%D0%BA%D1%81%D0%B8%D1%81)

Шаблон

```
- template foo()
	#{cdata}
		{if a = 1}
		{end}
	#{end cdata}

	#{cdata}
		{if a = 1}
		{end}
	#{/cdata}
```

Результат

```html
{if a = 1}
{end}
{if a = 1}
{end}
```