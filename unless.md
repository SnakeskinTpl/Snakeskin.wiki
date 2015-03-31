Директива вставляет код `if !( ... )` (отрицательного условия) блока.

## Декларация

Везде, необходим закрывающий [end](https://github.com/kobezzza/Snakeskin/wiki/%D0%94%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0,-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end,-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9#%D0%94%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end).

**Дополнительные директивы:** `elseIf`, `elseUnless`, `else`.

## Примеры

```
{unless a === 1} /// тоже самое, что и {if !(a === 1)}
	...
{elseIf a == 3}
	...
{elseUnless a == 4}
	...
{else}
	...
{/unless}

/// Директива else поддерживает перегрузки,
/// которые позволяют использовать её вместо elseIf и elseUnless
{unless a === 1}
	...
{else if a == 3} /// или просто {else a == 3}
	...
{else unless a == 4}
	...
{else}
	...
{/unless}
```