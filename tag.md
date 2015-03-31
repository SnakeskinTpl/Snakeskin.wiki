Директива вставляет код декларации XML-тега с заданными параметрами.

## Декларация

Только внутри шаблонов или внешних прототипов / блоков, необходим закрывающий [end](https://github.com/kobezzza/Snakeskin/wiki/%D0%94%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0,-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end,-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9#%D0%94%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end).

**Короткая форма:** `<`

```
{tag div} ... {/tag}
{< div} ... {/<}
```

## Примеры
### Создание простого элемента

Шаблон

```
{tag div}
	Hello world
{/tag}
```

Результат

```html
<div>Hello world</div>
```

### Создание элемента с заданием классов и ИД

Шаблон

```
{tag span#car.foo.bar}
	Hello world
{/tag}
```

Результат

```html
<span id="car" class="foo bar">Hello world</span>
```

Если имя создаваемого элемента не задано явно, то по умолчанию используется `div`.

Шаблон

```
{tag .foo}
	Hello world
{/tag}
```

Результат

```html
<div class="foo">Hello world</div>
```

### Использование значения переменной

*(допускается вместо `#{ ... }` использовать `${ ... }`)*

Шаблон

```
{tag .${'foo'}}
	Hello world
{/tag}
```

Результат

```html
<div class="foo">Hello world</div>
```

### Задание произвольных атрибутов

*(используется синтаксис [attr](https://github.com/kobezzza/Snakeskin/wiki/attr))*

Шаблон

```
{tag .foo -foo = bar}
	Hello world
{/tag}
```

Результат

```html
<div class="foo" data-foo="bar">Hello world</div>
```

Шаблон

```
{tag (-foo = bar)}
	Hello world
{/tag}
```

Результат

```html
<div data-foo="bar">Hello world</div>
```

### Использование ссылки на родительский класс

Шаблон

```
{tag .b-input}
	{tag input.&__input placeholder = enter}{/tag}
{/tag}
```

Результат

```html
<div class="b-input">
	<input class="b-input__input" placeholder="enter"/>
</div>
```

Плейсхолдер `&` всегда равен последнему родительскому классу (кроме [липких ссылок](https://github.com/kobezzza/Snakeskin/wiki/tag#%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BB%D0%B8%D0%BF%D0%BA%D0%BE%D0%B9-%D1%81%D1%81%D1%8B%D0%BB%D0%BA%D0%B8)), который задан через точечную нотацию без использования `&`, допускается явное задание значения.

```
{set & b-master}
{tag input.&__input placeholder = enter}{/tag}
```

Для операции подстановки используется фильтр [bem](https://github.com/kobezzza/Snakeskin/blob/master/lib/filters.js#L344).

### Использование ссылки на родительский класс в атрибутах

Шаблон

```
{tag .b-master class = &_active_true}{/tag}
```

Результат

```html
<div class="b-master_active_true b-master"></div>
```

### Использование липкой ссылки

Шаблон

```
{tag .b-input}
	{tag input.&__input[.&_focus_true.&_active_true]}{/tag}
{/tag}
```

Результат

```html
<div class="b-input">
	<input class="b-input__input b-input__input_focus_true b-input__input_active_true"/>
</div>
```

Плейсхолдер `&` в квадратных скобках будет ссылаться на ближайший по иерархии вложенности класс слева. При замене плейсхолдера внутри квадратных скобок не используется специальный фильтр.

### Экранирование служебных символов

Шаблон

```
{tag meta http-equiv = Content-Type | content = text/html;charset\=UTF-8}
{/tag}
```

Результат

```html
<meta http-equiv="Content-Type" content="text/html;charset=UTF-8"/>
```