Шаблоны в Snakeskin — это функции в JavaScript.

```js
- namespace demo
- template helloWorld(name = 'world')
  Hello {name}!
```

Эквивалентно

```js
if (typeof demo === 'undefined') {
  var demo = {};
}

var demo.helloWorld = function helloWorld(name) {
  return 'Hello ' + escape(name) + '!';
}
```

После компиляции вызов шаблона соответствует простому вызову функции.
Такой же подход используется в [Google Closure Templates](https://developers.google.com/closure/templates/).