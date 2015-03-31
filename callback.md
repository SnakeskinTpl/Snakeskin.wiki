Директива создаёт функцию `callback`, которую можно использовать в асинхронных операциях.

`this` внутри функции ссылается на `this` шаблона.

## Декларация

Везде, необходим закрывающий [end](https://github.com/kobezzza/Snakeskin/wiki/%D0%94%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0,-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end,-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9#%D0%94%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end).

**Короткая форма:** `()`

```
{callback => err, res} ... {/callback}
{() => err, res} ... {/}
```

### final

Директива является частным случаем `callback` и применяется в конце директив типа `series`.

## Примеры
### Функция без параметров

```
{callback}
	...
{/callback}
```

### Функция с параметрами

```
{callback => err, res}
	...
{/callback}
```

### Задание [with](https://github.com/kobezzza/Snakeskin/wiki/with) в списке входных параметров

```
{callback => @data}
	{@value}
{/callback}
```