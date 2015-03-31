Директива вставляет код декларации XML атрибута по заданным параметрам.

## Декларация

Только внутри шаблонов или внешних прототипов / блоков.

## Примеры
### Задание простого атрибута

Шаблон

```
<div {attr class = foo}></div>
```

Результат

```html
<div class="foo"></div>
```

### Задание атрибута без значения

Шаблон

```
<input {attr autofocus}/>
```

Результат

```html
<input autofocus="autofocus"/>
```

### Множественное задание атрибута

Шаблон

```
<div {attr class = foo bar}></div>
```

Результат

```html
<div class="foo bar"></div>
```

### Задание data атрибута

Шаблон

```
<div {attr -class = foo}></div>
```

Результат

```html
<div data-class="foo"></div>
```

### Использование значения переменной

*(допускается вместо `#{ ... }` использовать `${ ... }`)*

Шаблон

```
{var value = 'bar', attr = 'class'}
<div {attr #{attr} = foo #{value}}></div>
```

Результат

```html
<div class="foo bar"></div>
```

### Задание нескольких атрибутов

*(для разделение используется символ `|`)*

Шаблон

```
<div {attr class = foo bar | style = color: red}></div>
```

Результат

```html
<div class="foo bar" style="color: red"></div>
```

### Объединения в группы атрибутов

Шаблон

```
<div {attr ng-(repeat = todo in todos | model = todo.done)></div>
```

Результат

```html
<div ng-repeat="todo in todos" ng-model="todo.done"></div>
```

Допускается использовать символы `-`, `:`, `_` в качестве разделителя группы. Если не указать разделитель явно, то используется `-` по умолчанию.

### Использование нескольких групп

Шаблон

```
<div {attr (class = foo) ng-(repeat = todo in todos) ns:(car = var)></div>
```

Результат

```html
<div class="foo" ng-repeat="todo in todos" ns:car="var"></div>
```

### Экранирование служебных символов

Шаблон

```
<meta {attr http-equiv = Content-Type | content = text/html;charset\=UTF-8}/>
```

Результат

```html
<meta http-equiv="Content-Type" content="text/html;charset=UTF-8"/>
```