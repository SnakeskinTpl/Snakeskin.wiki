Директива итерирует заданный объект с помощью [Collection.forEach](https://github.com/kobezzza/Collection/wiki/forEach).
`this` внутри такой итерации ссылается на объект [Collection](https://github.com/kobezzza/Collection).

## Декларация

Везде, необходим закрывающий [end](https://github.com/kobezzza/Snakeskin/wiki/%D0%94%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0,-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end,-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9#%D0%94%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end).

## Примеры
### Простой перебор

Шаблон

```
{$forEach {a: 1, b: 2} => el, key}
	{key}
{/$forEach}
```

Результат

```html
a b
```

### Передача [параметров итерации](https://github.com/kobezzza/Collection/wiki/%D0%95%D0%B4%D0%B8%D0%BD%D1%8B%D0%B9-%D0%B8%D0%BD%D1%82%D0%B5%D1%80%D1%84%D0%B5%D0%B9%D1%81-%D0%B8%D1%82%D0%B5%D1%80%D0%B0%D1%82%D0%BE%D1%80%D0%BE%D0%B2)

Шаблон

```
{$forEach [1, 2, 3] => {filter: ':el > 1'} => el}
	{el}
{/$forEach}
```

Результат

```html
2 3
```

### Перебор с заданием [with](https://github.com/kobezzza/Snakeskin/wiki/with) в списке входных параметров

Шаблон

```
{$forEach [{name: 'Koba'}, b: {name: 'Over'}] => @el}
	{@name}
{/$forEach}
```

Результат

```html
Koba Over
```

### Сброс итераций

Для сброса итераций используются директивы `break` и `continue`.

Шаблон

```
{$forEach {a: 1, b: 2} => el, key}
	{key}
	{break}
{/$forEach}
```

Результат

```html
a
```