Директива включает содержимое заданного файла-шаблона в текущей (файл подключается только один раз, т.е. гарантируется отсутствие дубликатов), при этом переменные определённые на глобальном уровне файла будут инкапсулированы в модули, а [флаги трансляции](https://github.com/kobezzza/Snakeskin/wiki/setSSFlag) будут наследоваться от файла родителя (с возможностью доопределения в дочернем файле).

## Декларация

Только вне шаблонов, внешних прототипов / блоков или [head](https://github.com/kobezzza/Snakeskin/wiki/head).

## Примеры
### Простое включение файла

Шаблон

**foo.ss**

```
{template foo(name)}
	Hello {name}!
{/template}
```

**bar.ss**

```
{include 'foo.ss'} /* если задать файл без расширения, например, foo, то
                      .ss подставится автоматически */

{template bar(name = 'world') extends foo}
{/template}
```

Результат

```html
Hello world
```

### Ключевое слово `as`

Шаблон

**foo.ss**

```
{template foo(name)}
	Hello {name}!
{/template}
```

**bar.ss**

```
{include 'foo.ss' as interface} /* все вложенные директивы template 
                                   отрендерятся как interface,
                                   также можно использовать placeholder */

{template bar(name = 'world') extends foo}
{/template}
```

Результат

```html
Hello world
```

### Инкапсуляция переменных

Шаблон

**foo.ss**

```
{var i = 1}

{template foo()}
	{i}
{/template}
```

**bar.ss**

```
{var i = 2}
{include 'foo.ss'}

{template bar() extends foo}
{/template}
```

Результат

```html
1
```

### Обработка флагов трансляции

**foo.ss**

```
{@renderMode 'dom'}
{@language 'lang.json'}

{include 'foo.ss'}

{template foo()}
	{i}
{/template}
```

**bar.ss**

```
// renderMode наследуется

// Добавится к отнаследованному 'lang.json'
{@language 'lang2.json'}

{template bar()}
{/template}
```

### Включение файлов по маске

([Подробнее](https://github.com/isaacs/node-glob))

```
{include './tpls/**/*.ss'}
```

### Включение файла в цикле

```
{eval}
	{var fs = require('fs')}
	{var path = require('path')}
	{var url = path.join(__dirname, 'test')}

	{forEach fs.readdirSync(url) => file}
		{if path.extname(file) === '.ss'}
			{include path.join(url, file)}
		{/if}
	{/forEach}
{/eval}
```

В момент трансляции каждый файл имеет свои переменные `__dirname` и `__filename`, а плейсхолдер [%fileName%](https://github.com/kobezzza/Snakeskin/wiki/%D0%94%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0,-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end,-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9#filename) также учитывает это.