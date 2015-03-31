Небольшой [видео-мануал](http://www.youtube.com/watch?v=wVt_LCeJU60&feature=youtu.be) по данной главе
(*примечание: начиная с версии 6.2.0 папка build переименована в dist*).

*Содержание:*

* [Декларация шаблона](https://github.com/kobezzza/Snakeskin/wiki/%D0%94%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0,-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end,-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9#%D0%94%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-template)
	* [%fileName%](https://github.com/kobezzza/Snakeskin/wiki/%D0%94%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0,-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end,-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9#filename)
	* [Стандартные переменные шаблона](https://github.com/kobezzza/Snakeskin/wiki/%D0%94%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0,-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end,-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9#%D0%A1%D1%82%D0%B0%D0%BD%D0%B4%D0%B0%D1%80%D1%82%D0%BD%D1%8B%D0%B5-%D0%BF%D0%B5%D1%80%D0%B5%D0%BC%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0)
* [Директива end](https://github.com/kobezzza/Snakeskin/wiki/%D0%94%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0,-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end,-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9#%D0%94%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end)
* [Вывод значений. Директива output](https://github.com/kobezzza/Snakeskin/wiki/%D0%94%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0,-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end,-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9#%D0%92%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9-%D0%94%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-output)

## Декларация шаблона

Шаблон — это главная функциональная ячейка Snakeskin, которая является синонимом функции в JavaScript.

Объявление шаблона возможно с помощью директив [template](https://github.com/kobezzza/Snakeskin/wiki/%D0%94%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0,-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end,-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9#%D0%94%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-template), [interface](https://github.com/kobezzza/Snakeskin/wiki/interface) и [placeholder](https://github.com/kobezzza/Snakeskin/wiki/placeholder).
Шаблон не может включать в себя другой шаблон, для этого есть подшаблоны.

Название шаблона соответствует названию функции в JavaScript, поэтому оно подчиняется тем же правилам.

### %fileName%

Плейсхолдер `%fileName%` позволяет использовать имя файла шаблонов (без расширения) при декларации шаблонов (не доступен при [live-компиляции в браузере](https://github.com/kobezzza/Snakeskin/wiki/%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D0%B8-%D0%B2%D0%B0%D1%80%D0%B8%D0%B0%D0%BD%D1%82%D1%8B-%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D0%BD%D0%B5%D0%BD%D0%B8%D1%8F#%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F-snakeskin-%D1%81-%D0%BA%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%86%D0%B8%D0%B5%D0%B9-%D0%B2-%D0%B1%D1%80%D0%B0%D1%83%D0%B7%D0%B5%D1%80%D0%B5)).

```
{template %fileName%()}
	...
{end}

{template foo.%fileName%.bar()}
	...
{end}

{template tpl[%fileName% + 'Bar']()}
	...
{end}
```

### Стандартные переменные шаблона

Внутри каждого шаблона доступны несколько встроенных переменных:

* **getTplResult** — функция, которая возвращает результат работы шаблона;

```js
function getTplResult(opt_clear) {
	var res = __RESULT__;

	if (opt_clear) {
		__RESULT__ = NULL;
	}

	return res;
}
```

Если указать входной параметр как `true`, то результат работы шаблона обнуляется.

* **clearTplResult** — функция, которая обнуляет результат работы шаблона;

```js
function clearTplResult() {
	__RESULT__ = NULL;
}
```

* **TPL_NAME** — строка, полное название шаблона (с учётом пространства имён);
* **PARENT_TPL_NAME** — строка, полное название родительского шаблона (с учётом пространства имён);
* **callee** — ссылка на исходную функцию-шаблон;
* **blocks** — ссылка на объект `callee.Blocks`, в котором хранятся вызываемые блоки;
* **$0** — ссылка на активный DOM узел (если `renderMode = 'dom'`);
* **self** — ссылка на объект exports или глобальный объект (в браузере).

### Директива template
#### Декларация

Только в глобальной области, необходим закрывающий [end](https://github.com/kobezzza/Snakeskin/wiki/%D0%94%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0,-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end,-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9#%D0%94%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end).

#### Примеры

##### Простой шаблон без входных параметров

```
{template myTemplate()}
	Тело шаблона
{end}
```

##### Простой шаблон без входных параметров объявленный в пространстве имён 

*(безопасность добавления проверяется)*

```
{template myTpl.myTemplate()}
	Тело шаблона
{end}

{template myTpl['myTemplate']()}
	Тело шаблона
{end}
```

Если название шаблона в пространстве имён взято в квадратные скобки,
то оно может содержать любые валидные JavaScript символы, также допускается использовать выражения.

```
{template myTpl[1 + 2]['myTemplate' + 'bar']()}
	...
{end}
```

Дополнительно есть ещё одно небольшое отличие в конечном коде при использовании `myTpl.myTemplate()` и `myTpl['myTemplate']()`: 

* в первом случае будет `myTpl.myTemplate = function myTemplate() {`
* а во втором `myTpl['myTemplate'] = function () {`

т.е. первая скомпилированная функция именованная, а вторая нет.

##### Простой шаблон без входных параметров c составным именем

```
{template ['myTemplate' + 1]()}
	Тело шаблона
{end}
```

##### Шаблон с 2-мя входными параметрами, причём один из них имеет значение по умолчанию

```
{template myTemplate(a = 1, b)}
	Тело шаблона
{end}
```

Значение по умолчанию ставится в случае если параметр равен `null` или `undefined`.

##### Шаблон, который наследует функционал другого шаблона

```
{template nextTemplate(a, b) extends myTemplate}
	Тело шаблона
{end}
```

## Директива end

Директива завершает декларацию другой блочной директивы (например, [template](https://github.com/kobezzza/Snakeskin/wiki/%D0%94%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0,-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end,-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9#%D0%94%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-template)), поддерживается несколько форм записей.

```
{template}
	...
{end} /// Такая форма не доступна для cdata

{template}
	...
{end template}

{template}
	...
{/template}

{template}
	...
{/} /// Такая форма не доступна для cdata
```

При использовании [Jade-Like](https://github.com/kobezzza/Snakeskin/wiki/Jade-Like-%D1%81%D0%B8%D0%BD%D1%82%D0%B0%D0%BA%D1%81%D0%B8%D1%81) синтаксиса, то директива ставится автоматически.

```
- if a == 1
	? alert('ffffffuuuuuuuu!!!')
```

## Вывод значений. Директива output

Для вывода значений используется следующий синтаксис `{выражение}` или `{output выражение}`.

Внутри выводимой конструкции можно использовать любой валидный JavaScript (кроме деклараций функций). На выводимые значения по умолчанию накладываются фильтры `html` и `undef`.

#### Декларация

Только внутри шаблонов или внешних прототипов / блоков.

#### Примеры

```js
{a > 1 ? 'foo' : 'bar'}
{1 + 2}
{Math.round(Math.random())}
{new Date() + 1e3}
{'foo'.length + @a['myValue']}
```