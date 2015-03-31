Директива позволяет изменять параметры трансляции шаблонов, доступны следующие параметры:

* `renderMode`;
* `inlineIterators`;
* `doctype`;
* `replaceUndef`;
* `escapeOutput`;
* `renderAs`;
* `autoReplace`;
* `macros`;
* `localization`;
* `i18nFn`;
* `language`;
* `ignore`;
* `tolerateWhitespace`;
* `bemFilter`.

## Декларация

Только в глобальной области или как часть декларации шаблона.

**Короткая форма:** `@=`

```
{setSSFlag ...}
{@= ...}
```

## Примеры
### Задание некоторых параметров

```
{@= inlineIterators true}
{@= renderMode 'dom'}

{template foo(data)}
	{forEach data => el}
		...
	{/forEach}
{/template}
```

### Задание параметров `macros` и `language`

Для этих двух параметров значение можно указывать как в виде объектов, так и ссылкой на файл `js` или `json`. При использовании этих директив несколько раз подряд происходит расширение имеющих свойств, а не замена.

**lang.json**

```
{
	"Hello world": "Привет мир"
}
```

**macros.js**

```
module.exports = {
	':)': '<img src="smile.png"/>'
};
```

```
{@= language 'lang.json'}
{@= macros 'lang.json'}
{@= macros {':(': '<img src="sadness.png"/>'}}
```

### Задание параметров для отдельного шаблона

Параметры трансляции можно ассоциировать с отдельно взятым шаблоном (допускается только синтаксис через `@=`).

```
{template foo(data) @= inlineIterators true @= renderMode 'dom'}
	{forEach data => el}
		...
	{/forEach}
{/template}

/// Такая запись приведёт к ошибке, т.к.
/// параметр renderAs можно использовать только глобально
{template bar(data) @= renderAs 'interface'}
{/template}
```