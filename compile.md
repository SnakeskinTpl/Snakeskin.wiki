Метод компилирует заданный текст шаблона или содержимое DOM узла.

## Интерфейс

```js
Snakeskin.compile(src, opt_params, opt_info) {
	return string || false || null;
}
```

### Аргументы

1. `(!Element|string)` `src` — ссылка на DOM узел, где декларированы шаблоны или исходный текст шаблонов;
2. `Object=` `opt_params` — дополнительные параметры запуска;
3. `Object=` `opt_info` — дополнительная информация для отладчика.

#### Доступные параметры

##### opt_params

* [cache](https://github.com/kobezzza/Snakeskin/wiki/compile#cache)
* [debug](https://github.com/kobezzza/Snakeskin/wiki/compile#debug)
* [throws](https://github.com/kobezzza/Snakeskin/wiki/compile#throws)
* [i18nFn](https://github.com/kobezzza/Snakeskin/wiki/compile#i18nfn)
* [localization](https://github.com/kobezzza/Snakeskin/wiki/compile#localization)
* [language](https://github.com/kobezzza/Snakeskin/wiki/compile#language)
* [words](https://github.com/kobezzza/Snakeskin/wiki/compile#words)
* [exports](https://github.com/kobezzza/Snakeskin/wiki/compile#exports)
* [autoReplace](https://github.com/kobezzza/Snakeskin/wiki/compile#autoreplace)
* [macros](https://github.com/kobezzza/Snakeskin/wiki/compile#macros)
* [renderAs](https://github.com/kobezzza/Snakeskin/wiki/compile#renderas)
* [renderMode](https://github.com/kobezzza/Snakeskin/wiki/compile#rendermode)
* [lineSeparator](https://github.com/kobezzza/Snakeskin/wiki/compile#lineseparator)
* [tolerateWhitespace](https://github.com/kobezzza/Snakeskin/wiki/compile#toleratewhitespace)
* [ignore](https://github.com/kobezzza/Snakeskin/wiki/compile#ignore)
* [inlineIterators](https://github.com/kobezzza/Snakeskin/wiki/compile#inlineiterators)
* [doctype](https://github.com/kobezzza/Snakeskin/wiki/compile#doctype)
* [replaceUndef](https://github.com/kobezzza/Snakeskin/wiki/compile#replaceundef)
* [escapeOutput](https://github.com/kobezzza/Snakeskin/wiki/compile#escapeoutput)
* [context](https://github.com/kobezzza/Snakeskin/wiki/compile#context)
* [vars](https://github.com/kobezzza/Snakeskin/wiki/compile#vars)
* [onError](https://github.com/kobezzza/Snakeskin/wiki/compile#onerror)
* [useStrict](https://github.com/kobezzza/Snakeskin/wiki/compile#usestrict)
* [bemFilter](https://github.com/kobezzza/Snakeskin/wiki/compile#bemfilter)
* [prettyPrint](https://github.com/kobezzza/Snakeskin/wiki/compile#prettyprint)

##### opt_info

* [file](https://github.com/kobezzza/Snakeskin/wiki/compile#file)

###### cache

```js
/**
 * @type {?boolean=}
 * @default true
 */
```

Если параметр равен `false`, то наличие шаблона в кеше не будет проверятся, а сам шаблон не будет кешироваться.

###### debug

```js
/**
 * @type {Object=}
 */
```

Объект, который будет содержать в себе некоторую отладочную информацию.

```js
var info = {};
Snakeskin.compile(<шаблон>, {debug: info});
info.code // Исходный текст полученного JS файла
```

###### throws

```js
/**
 * @type {?boolean=}
 * @default false
 */
```

Если параметр равен `true`, то в случае ошибки и отсутствия обработчика ошибок — будет возбуждено исключение.

По умолчанию просто выводится сообщение в `stderr` и прерывается операция.

###### i18nFn

```js
/**
 * @type {?string=}
 * @default 'i18n'
 */
```

Название используемой функции локализации: данная функция будет оборачивать строки локализации.

###### localization

```js
/**
 * @type {?boolean=}
 * @default true
 */
```

Если параметр равен `false`, то строки вида `` ` ... ` `` не будут дополнительно обрабатываться.

###### language

```js
/**
 * @type {Object=}
 */
```

Если задан данный параметр, то строки локализации будут заменятся на этапе трансляции.

```
{template foo()}
	`Hello world`
{/template}
```

```js
Snakeskin.compile(<шаблон>, {
	'Hello world': 'Привет мир'
});
```

###### words

```js
/**
 * @type {Object=}
 */
```

Если задан данный параметр, то найденные в шаблонах строки локализации будут добавляться в него в виде свойств.

```
{template foo()}
	`Hello world`
{/template}
```

```js
var words = {};

Snakeskin.compile(<шаблон>, {
	words: words
});

words // {'Hello word': 'Hello word'}
```

###### exports

```js
/**
 * @type {?string=}
 * @default 'default'
 */
```

Параметр задаёт тип экспорта шаблонов.

###### autoReplace

```js
/**
 * @type {?boolean=}
 * @default false
 */
```

Если параметр равен `true`, то Snakeskin будет преобразовывать специальные конструкции-макросы.

###### macros

```js
/**
 * @type {Object=}
 */
```

Таблица используемых макросов в шаблоне, по умолчанию используется:

```js
{
	'@quotes': {
		'"': [['«', '»'], ['‘', '’']],
		'\'': [['“', '”'], ['„', '“']]
	},

	'@shorts': {
		'(c)': '©',
		'(tm)': '™',

		'+-': '±',

		'[v]': '☑',
		'[x]': '☒',
		'[_]': '☐',

		'...': {
			inline: true,
			value: '…'
		},

		'-': {
			inline: true,
			value: '−'
		},

		'--': {
			inline: true,
			value: '—'
		}
	},

	'@adv': {
		'%lorem%': 'Lorem ipsum dolor sit amet, consectetur adipisicing elit. Dolor dolores error facilis iusto magnam nisi praesentium voluptas. Delectus laudantium minus quia sapiente sunt temporibus voluptates! Explicabo iusto molestias quis voluptatibus.'
	},

	'@symbols': {
		'\\n': '\\n',
		'\\r': '\\r',
		'\\t': '\\t',
		'\\s': '&nbsp;'
	}
}
```

Если ключ в таблице на корневом уровне начинается с символа `@`, то он считается названием группы. Чтобы отключить группу или макрос, то нужно установить его значение в `null`. Если задать группу, которая уже существует, то она будет расширена.

В качестве значений замены можно задать строку или функцию.

###### renderAs

```js
/**
 * @type {?string=}
 */
```

Параметр задаёт тип шаблонов для рендеринга, доступны варианты:

* `interface` — все директивы [template](https://github.com/kobezzza/Snakeskin/wiki/%D0%94%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0,-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end,-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9#%D0%94%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-template) рендерятся как [interface](https://github.com/kobezzza/Snakeskin/wiki/interface);
* `placeholder` — все директивы *template* и *interface* рендерятся [placeholder](https://github.com/kobezzza/Snakeskin/wiki/placeholder).

###### renderMode

```js
/**
 * @type {?string=}
 * @default 'stringConcat'
 */
```

Параметр задаёт режим рендеринга шаблонов, доступны варианты:

* `stringConcat` — шаблон генерируется в виде строки, для конкатенаций используется оператор `+`;
* `stringBuffer` — шаблон генерируется в виде строки, для конкатенаций используется оператор [StringBuffer](https://github.com/kobezzza/Snakeskin/blob/master/lib/live.es6#L12);
* `dom` — шаблон генерируется в виде [DocumentFragment](https://developer.mozilla.org/en-US/docs/Web/API/DocumentFragment) с помощью DOM API.

###### lineSeparator

```js
/**
 * @type {?string=}
 * @default '\n'
 */
```

Параметр задаёт символ перевода строки, который будет использоваться в сгенерированном файле, можно использовать `\n`, `\r` или `\r\n`.

###### tolerateWhitespace

```js
/**
 * @type {?boolean=}
 * @default false
 */
```

Если параметр равен `true`, то пробельные символы в шаблоне обрабатываются «как есть».

###### ignore

```js
/**
 * @type {RegExp=}
 */
```

Параметр задаёт пробельные символы, которые будут игнорироваться в шаблонах.

###### inlineIterators

```js
/**
 * @type {?boolean=}
 * @default false
 */
```

Если параметр равен `true`, то итераторы [forEach](https://github.com/kobezzza/Snakeskin/wiki/forEach) и [forIn](https://github.com/kobezzza/Snakeskin/wiki/forIn) будут представлены в виде циклов для увеличения производительности.

###### doctype

```js
/**
 * @type {(string|boolean|null)=}
 * @default 'xml'
 */
```

Параметр задаёт тип XML документа: это влияет на код, который генерируют некоторые директивы, например, [tag](https://github.com/kobezzza/Snakeskin/wiki/tag), а также может включать различные дополнительные проверки на уровне исходного кода.

Доступны варианты:

1. `xml` — дополнительные проверки шаблона, разметка в стиле xml;
2. `html` — дополнительные проверки шаблона, разметка в стиле html;
3. `false` — нет дополнительных проверок, разметка в стиле html.

###### replaceUndef

```js
/**
 * @type {?boolean=}
 * @default true
 */
```

Если параметр равен `false`, то Snakeskin не будет использовать по умолчанию фильтр `undef` для вывода значений.

###### escapeOutput

```js
/**
 * @type {?boolean=}
 * @default true
 */
```

Если параметр равен `false`, то Snakeskin не будет использовать по умолчанию фильтр `html` для вывода значений.

###### context

```js
/**
 * @type {Object=}
 */
```

Параметр задаёт объект для экспорта свойств при компиляции в стиле commonJS.

```
{template foo()}
	Hello world
{/template}
```

```js
var tpls = {};

Snakeskin.compile(<шаблон>, {
	context: tpls
});

tpls.foo() // Hello world
```

###### vars

```js
/**
 * @type {Object=}
 */
```

Параметр задаёт [суперглобальные переменные](https://github.com/kobezzza/Snakeskin/wiki/global) Snakeskin.

```
{template foo()}
	{@foo}
{/template}
```

```js
Snakeskin.compile(<шаблон>, {
	vars: {
		foo: 1
	}
});
```

###### onError

```js
/**
 * @type {?function(!Error)=}
 */
```

Параметр задаёт функцию обратного вызова для обработки ошибок.


###### useStrict

```js
/**
 * @type {?boolean=}
 * @default true
 */
```

Если параметр равен `false`, то шаблоны компилируются без `'use strict';`.

###### bemFilter

```js
/**
 * @type {?string=}
 * @default 'bem'
 */
```

Параметр задаёт название фильтра для БЭМ.

###### prettyPrint

```js
/**
 * @type {?boolean=}
 * @default false
 */
```

Если параметр равен `true`, то полученный JS после трансляции будет отформатирован.

###### file

```js
/**
 * @type {?string=}
 */
```

Параметр задаёт адрес компилируемого файла.