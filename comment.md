Директива вставляет код декларации XML комментария с заданными параметрами.

## Декларация

Только внутри шаблонов или внешних прототипов / блоков, необходим закрывающий [end](https://github.com/kobezzza/Snakeskin/wiki/%D0%94%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0,-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end,-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9#%D0%94%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end).

**Короткая форма:** `#!`

```
{comment} ... {/comment}
{@!} ... {/@}
```

## Примеры
### Простое использование

Шаблон

```
{comment}Hello World!{/comment}
```

Результат

```html
<!--Hello World!-->
```

### Задание условного комментария

Шаблон

```
{comment IE 7}Hello World!{/comment}
```

Результат

```html
<!--[if IE 7]>Hello World!<![endif]-->
```

### Использование значения переменной

*(допускается вместо `#{ ... }` использовать `${ ... }`)*

Шаблон

```
{var val = 'IE 7'}
{comment #{val}}Hello World!{/comment}
```

Результат

```html
<!--[if IE 7]>Hello World!<![endif]-->
```