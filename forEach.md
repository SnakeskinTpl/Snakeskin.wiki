Директива итерирует заданный объект (с учётом `hasOwnProperty`) или массив.

Для массивов список входных параметров следующий:
* значение элемента;
* номер итерации;
* ссылка на итерируемый массив;
* является ли элемент первым;
* является ли элемент последним;
* длина массива.

Для объектов:
* значение элемента;
* ключ;
* ссылка на итерируемый объект;
* номер итерации;
* является ли элемент первым;
* является ли элемент последним;
* длина объекта.

`this` внутри итератора ссылается на `this` шаблона (за исключением [Collection.forEach](https://github.com/kobezzza/Collection/wiki/forEach)).

## Декларация

Везде, необходим закрывающий [end](https://github.com/kobezzza/Snakeskin/wiki/%D0%94%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0,-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end,-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9#%D0%94%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end).

## Примеры

### Перебор массива

Шаблон

```
{forEach [1, 2, 3] => el}
	{el}
{/forEach}
```

Результат

```html
1 2 3
```

### Перебор массива с заданием [with](https://github.com/kobezzza/Snakeskin/wiki/with) в списке входных параметров

Шаблон

```
{forEach [{name: 'Koba'}, {name: 'Over'}] => @el}
	{@name}
{/forEach}
```

Результат

```html
Koba Over
```

### Перебор объекта

Шаблон

```
{forEach {a: 1, b: 2} => el, key}
	{key}
{/forEach}
```

Результат

```html
a b
```

### Перебор массива с помощью [Collection.forEach](https://github.com/kobezzza/Collection/wiki/%D0%95%D0%B4%D0%B8%D0%BD%D1%8B%D0%B9-%D0%B8%D0%BD%D1%82%D0%B5%D1%80%D1%84%D0%B5%D0%B9%D1%81-%D0%B8%D1%82%D0%B5%D1%80%D0%B0%D1%82%D0%BE%D1%80%D0%BE%D0%B2)

*(данный способ работает только при параметре компиляции `inlineIterators = false`)*

Шаблон

```
{forEach [1, 2, 3] =>> el}
	{el}
{/forEach}
```

Результат

```html
1 2 3
```

`this` внутри такой итерации ссылается на объект [Collection](https://github.com/kobezzza/Collection).

### Передача параметров итерации (для [Collection.forEach](https://github.com/kobezzza/Collection/wiki/%D0%95%D0%B4%D0%B8%D0%BD%D1%8B%D0%B9-%D0%B8%D0%BD%D1%82%D0%B5%D1%80%D1%84%D0%B5%D0%B9%D1%81-%D0%B8%D1%82%D0%B5%D1%80%D0%B0%D1%82%D0%BE%D1%80%D0%BE%D0%B2))

Шаблон

```
{forEach [1, 2, 3] => {filter: ':el > 1'} => el}
	{el}
{/forEach}
```

Результат

```html
2 3
```

### Сброс итераций

Для сброса итераций используются директивы `break` и `continue`.

Шаблон

```
{forEach [1, 2, 3] => el}
	{el}
	{break}
{/forEach}
```

Результат

```html
1
```
