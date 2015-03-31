Метод скомпилирует заданный файл и вернёт ссылку на объект полученных шаблонов.

## Интерфейс

```js
Snakeskin.compileFile(src, opt_params) { return !Object || false; }
```

### Аргументы

1. `string` `src` — путь к файлу шаблонов;
2. `Object=` `opt_params` — [дополнительные параметры запуска](https://github.com/kobezzza/Snakeskin/wiki/compile#opt_params).