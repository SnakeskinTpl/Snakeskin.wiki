Директива задаёт значения для различных служебных параметров Snakeskin.

## Декларация

Только внутри верхнего уровня шаблонов.

## Таблица обозначений

**&**

[Ссылка на родительский класс](https://github.com/kobezzza/Snakeskin/wiki/tag#%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D1%81%D1%81%D1%8B%D0%BB%D0%BA%D0%B8-%D0%BD%D0%B0-%D1%80%D0%BE%D0%B4%D0%B8%D1%82%D0%B5%D0%BB%D1%8C%D1%81%D0%BA%D0%B8%D0%B9-%D0%BA%D0%BB%D0%B0%D1%81%D1%81).

## Примеры
### Простая ссылка

Шаблон

```
{template foo()}
	{set & b-master}
	{tag input.&__input}{/tag}
{/template}
```

Результат

```html
<input class="b-master__input"/>
```

### Использование значения переменной

*(допускается вместо `#{ ... }` использовать `${ ... }`)*

Шаблон

```
{template foo()}
	{set & #{'b-master'}}
	{tag input.&__input}{/tag}
{/template}
```

Результат

```html
<input class="b-master__input"/>
```