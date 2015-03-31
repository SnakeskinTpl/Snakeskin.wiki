Шаблоны в Snakeskin — это функции в JavaScript.

```
{template helloWorld(name = 'world')}
	Hello {name}!
{end}
```

Эквивалентно

```js
var helloWorld = this.helloWorld = function helloWorld(name) {
	var __THIS__ = this,
		__CALLEE__ = __ROOT__.helloWorld,
		callee = __CALLEE__;

	if (!callee.Blocks) {
		var __BLOCKS__ = __CALLEE__.Blocks = {},
			blocks = __BLOCKS__;
	}

	var __RESULT__ = '',
		__COMMENT_RESULT__, 
		__NODE__, 
		$0;

	function getTplResult(opt_clear) {
		var res = __RESULT__;

		if (opt_clear) {
			__RESULT__ = '';
		}

		return res;
	}

	function clearTplResult() {
		__RESULT__ = '';
	}

	var __RETURN__ = false,
		__RETURN_VAL__;

	var TPL_NAME = "helloWorld",
		PARENT_TPL_NAME;

	name = arguments[0] = name != null ? name : 'world';

	__RESULT__ += '<h1>Hello ';
	__RESULT__ += __FILTERS__.html(__FILTERS__.undef(name), false, false);
	__RESULT__ += '!</h1> ';

	return __RESULT__;
};
```

После компиляции вызов шаблона соответствует простому вызову функции.
Такой же подход используется в [Google Closure Templates](https://developers.google.com/closure/templates/).