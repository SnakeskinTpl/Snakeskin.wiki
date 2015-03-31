Метод скомпилирует заданный текст и вернёт ссылку на главный шаблон.

Главный шаблон определяется по правилу: `название файла без расширения` или `main` или `index` или `Object.keys().sort()[0]`.

## Интерфейс

```js
Snakeskin.exec(txt, opt_params, opt_tplName) { return Function; }
```

### Аргументы

1. `string` `txt` — исходный текст;
2. `Object=` `opt_params` — [дополнительные параметры запуска](https://github.com/kobezzza/Snakeskin/wiki/compile#opt_params);
3. `?string=` `opt_tplName` — имя главного шаблона.