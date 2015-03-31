Директива отменяет выполнение директивы [ignoreAllWhitespaces](https://github.com/kobezzza/Snakeskin/wiki/ignoreAllWhitespaces).

## Декларация

Только внутри шаблонов или внешних прототипов / блоков.

**Короткая форма:** `&-`

```
{unIgnoreAllWhitespaces}
{&-}
```

## Примеры

Шаблон

```
Hello{&+}             World{&-} Bar
```

Результат

```html
HelloWorld Bar
```