Полная документация по работе с шаблонным движком Snakeskin 6.

## Содержание
1. Вместо вступления 
	* [Что такое Snakeskin?](https://github.com/SnakeskinTpl/Snakeskin/wiki/%D0%A7%D1%82%D0%BE-%D1%82%D0%B0%D0%BA%D0%BE%D0%B5-Snakeskin%3F)
	* [Общая концепция шаблонов Snakeskin](https://github.com/SnakeskinTpl/Snakeskin/wiki/%D0%9E%D0%B1%D1%89%D0%B0%D1%8F-%D0%BA%D0%BE%D0%BD%D1%86%D0%B5%D0%BF%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%BE%D0%B2-Snakeskin)
	* [Установка и варианты применения](https://github.com/SnakeskinTpl/Snakeskin/wiki/%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D0%B8-%D0%B2%D0%B0%D1%80%D0%B8%D0%B0%D0%BD%D1%82%D1%8B-%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D0%BD%D0%B5%D0%BD%D0%B8%D1%8F)
	* [Соглашения о коде](https://github.com/SnakeskinTpl/Snakeskin/wiki/%D0%A1%D0%BE%D0%B3%D0%BB%D0%B0%D1%88%D0%B5%D0%BD%D0%B8%D1%8F-%D0%BE-%D0%BA%D0%BE%D0%B4%D0%B5)
2. [Основы](https://github.com/SnakeskinTpl/Snakeskin/wiki/%D0%9E%D1%81%D0%BD%D0%BE%D0%B2%D1%8B)
	* [Jade-Like синтаксис](https://github.com/SnakeskinTpl/Snakeskin/wiki/Jade-Like-%D1%81%D0%B8%D0%BD%D1%82%D0%B0%D0%BA%D1%81%D0%B8%D1%81)
	* [Декларация шаблона, директива end, вывод значений](https://github.com/SnakeskinTpl/Snakeskin/wiki/%D0%94%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0,-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end,-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9)
	* [Механизм фильтров](https://github.com/SnakeskinTpl/Snakeskin/wiki/%D0%9C%D0%B5%D1%85%D0%B0%D0%BD%D0%B8%D0%B7%D0%BC-%D1%84%D0%B8%D0%BB%D1%8C%D1%82%D1%80%D0%BE%D0%B2)
3. Шаблоны
	* [template](https://github.com/SnakeskinTpl/Snakeskin/wiki/%D0%94%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0,-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end,-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9#%D0%94%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-template)
	* [interface](https://github.com/SnakeskinTpl/Snakeskin/wiki/interface)
	* [placeholder](https://github.com/SnakeskinTpl/Snakeskin/wiki/placeholder)
	* [Шаблон-генератор](https://github.com/SnakeskinTpl/Snakeskin/wiki/%D0%A8%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD-%D0%B3%D0%B5%D0%BD%D0%B5%D1%80%D0%B0%D1%82%D0%BE%D1%80)
4. Выполнение / вывод
	* [output](https://github.com/SnakeskinTpl/Snakeskin/wiki/%D0%94%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0,-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-end,-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9#%D0%92%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9-%D0%94%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0-output)
	* [call](https://github.com/SnakeskinTpl/Snakeskin/wiki/call)
	* [void](https://github.com/SnakeskinTpl/Snakeskin/wiki/void)
	* [return](https://github.com/SnakeskinTpl/Snakeskin/wiki/return)
	* [Глобальный контекст](https://github.com/SnakeskinTpl/Snakeskin/wiki/%D0%93%D0%BB%D0%BE%D0%B1%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9-%D0%BA%D0%BE%D0%BD%D1%82%D0%B5%D0%BA%D1%81%D1%82)
		* [eval](https://github.com/SnakeskinTpl/Snakeskin/wiki/eval)
		* [head](https://github.com/SnakeskinTpl/Snakeskin/wiki/head)
5. Переменные
	* [var](https://github.com/SnakeskinTpl/Snakeskin/wiki/var)
	* [global](https://github.com/SnakeskinTpl/Snakeskin/wiki/global)
6. [with](https://github.com/SnakeskinTpl/Snakeskin/wiki/with)
7. [Константы](https://github.com/SnakeskinTpl/Snakeskin/wiki/const)
8. Логические директивы
	* [if](https://github.com/SnakeskinTpl/Snakeskin/wiki/if)
	* [unless](https://github.com/SnakeskinTpl/Snakeskin/wiki/unless)
	* [switch](https://github.com/SnakeskinTpl/Snakeskin/wiki/switch)
9. Циклы
	* [for](https://github.com/SnakeskinTpl/Snakeskin/wiki/for)
	* [while](https://github.com/SnakeskinTpl/Snakeskin/wiki/while)
	* [do-while](https://github.com/SnakeskinTpl/Snakeskin/wiki/do)
10. Итераторы
	* [forEach](https://github.com/SnakeskinTpl/Snakeskin/wiki/forEach)
	* [forIn](https://github.com/SnakeskinTpl/Snakeskin/wiki/forIn)
	* [$forEach](https://github.com/SnakeskinTpl/Snakeskin/wiki/$forEach)
11. Обработка исключений
	* [try](https://github.com/SnakeskinTpl/Snakeskin/wiki/try)
	* [throw](https://github.com/SnakeskinTpl/Snakeskin/wiki/throw)
12. [Работа с пробельными символами](https://github.com/SnakeskinTpl/Snakeskin/wiki/%D0%A0%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81-%D0%BF%D1%80%D0%BE%D0%B1%D0%B5%D0%BB%D1%8C%D0%BD%D1%8B%D0%BC%D0%B8-%D1%81%D0%B8%D0%BC%D0%B2%D0%BE%D0%BB%D0%B0%D0%BC%D0%B8)
	* [ignoreWhitespaces](https://github.com/SnakeskinTpl/Snakeskin/wiki/ignoreWhitespaces)
	* [ignoreAllWhitespaces](https://github.com/SnakeskinTpl/Snakeskin/wiki/ignoreAllWhitespaces)
	* [unIgnoreAllWhitespaces](https://github.com/SnakeskinTpl/Snakeskin/wiki/unIgnoreAllWhitespaces)
13. Директивы для генерации HTML
	* [doctype](https://github.com/SnakeskinTpl/Snakeskin/wiki/doctype)
	* [attr](https://github.com/SnakeskinTpl/Snakeskin/wiki/attr)
	* [tag](https://github.com/SnakeskinTpl/Snakeskin/wiki/tag)
	* [script](https://github.com/SnakeskinTpl/Snakeskin/wiki/script)
	* [style](https://github.com/SnakeskinTpl/Snakeskin/wiki/style)
	* [link](https://github.com/SnakeskinTpl/Snakeskin/wiki/link)
	* [cdn](https://github.com/SnakeskinTpl/Snakeskin/wiki/cdn)
	* [comment](https://github.com/SnakeskinTpl/Snakeskin/wiki/comment)
14. Различное экранирование
	* [cdata](https://github.com/SnakeskinTpl/Snakeskin/wiki/cdata)
	* [data](https://github.com/SnakeskinTpl/Snakeskin/wiki/data)
	* [decl](https://github.com/SnakeskinTpl/Snakeskin/wiki/decl)
15. Директивы для асинхронной работы
	* [callback](https://github.com/SnakeskinTpl/Snakeskin/wiki/callback)
	* [series](https://github.com/SnakeskinTpl/Snakeskin/wiki/series)
	* [parallel](https://github.com/SnakeskinTpl/Snakeskin/wiki/parallel)
	* [waterfall](https://github.com/SnakeskinTpl/Snakeskin/wiki/waterfall)
	* [whilst](https://github.com/SnakeskinTpl/Snakeskin/wiki/whilst)
	* [doWhilst](https://github.com/SnakeskinTpl/Snakeskin/wiki/doWhilst)
	* [forever](https://github.com/SnakeskinTpl/Snakeskin/wiki/forever)
	* [when](https://github.com/SnakeskinTpl/Snakeskin/wiki/when)
16. Подшаблоны
	* [proto](https://github.com/SnakeskinTpl/Snakeskin/wiki/proto)
		* [apply](https://github.com/SnakeskinTpl/Snakeskin/wiki/apply)
	* [block()](https://github.com/SnakeskinTpl/Snakeskin/wiki/block)
		* [callBlock](https://github.com/SnakeskinTpl/Snakeskin/wiki/callBlock)
17. [Установка флагов трансляции в шаблоне](https://github.com/SnakeskinTpl/Snakeskin/wiki/setSSFlag)
18. [Концепция наследования. Блоки](https://github.com/SnakeskinTpl/Snakeskin/wiki/%D0%9A%D0%BE%D0%BD%D1%86%D0%B5%D0%BF%D1%86%D0%B8%D1%8F-%D0%BD%D0%B0%D1%81%D0%BB%D0%B5%D0%B4%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F.-%D0%91%D0%BB%D0%BE%D0%BA%D0%B8)
	* [Наследование входных параметров](https://github.com/SnakeskinTpl/Snakeskin/wiki/%D0%9D%D0%B0%D1%81%D0%BB%D0%B5%D0%B4%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B2%D1%85%D0%BE%D0%B4%D0%BD%D1%8B%D1%85-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2)
	* [Наследование параметров трансляции](https://github.com/SnakeskinTpl/Snakeskin/wiki/%D0%9D%D0%B0%D1%81%D0%BB%D0%B5%D0%B4%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2-%D1%82%D1%80%D0%B0%D0%BD%D1%81%D0%BB%D1%8F%D1%86%D0%B8%D0%B8)
	* [super](https://github.com/SnakeskinTpl/Snakeskin/wiki/super)
	* [Наследование прототипов и вызываемых блоков](https://github.com/SnakeskinTpl/Snakeskin/wiki/%D0%9D%D0%B0%D1%81%D0%BB%D0%B5%D0%B4%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BF%D1%80%D0%BE%D1%82%D0%BE%D1%82%D0%B8%D0%BF%D0%BE%D0%B2-%D0%B8-%D0%B2%D1%8B%D0%B7%D1%8B%D0%B2%D0%B0%D0%B5%D0%BC%D1%8B%D1%85-%D0%B1%D0%BB%D0%BE%D0%BA%D0%BE%D0%B2)
	* [Наследование констант](https://github.com/SnakeskinTpl/Snakeskin/wiki/%D0%9D%D0%B0%D1%81%D0%BB%D0%B5%D0%B4%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BA%D0%BE%D0%BD%D1%81%D1%82%D0%B0%D0%BD%D1%82)
19. Сборка файлов
	* [include](https://github.com/SnakeskinTpl/Snakeskin/wiki/include)
	* [import](https://github.com/SnakeskinTpl/Snakeskin/wiki/import)
20. [Локализация](https://github.com/SnakeskinTpl/Snakeskin/wiki/%D0%9B%D0%BE%D0%BA%D0%B0%D0%BB%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F)
21. [Макросы](https://github.com/SnakeskinTpl/Snakeskin/wiki/%D0%9C%D0%B0%D0%BA%D1%80%D0%BE%D1%81%D1%8B)
	* [plain](https://github.com/SnakeskinTpl/Snakeskin/wiki/plain)
22. Разное
	* [set](https://github.com/SnakeskinTpl/Snakeskin/wiki/set)
23. API
	* Программное API
		* [compile](https://github.com/SnakeskinTpl/Snakeskin/wiki/compile)
		* [importFilters](https://github.com/SnakeskinTpl/Snakeskin/wiki/importFilters)
		* node.js API
			* [check](https://github.com/SnakeskinTpl/Snakeskin/wiki/check)
			* [compileFile](https://github.com/SnakeskinTpl/Snakeskin/wiki/compileFile)
			* [execFile](https://github.com/SnakeskinTpl/Snakeskin/wiki/execFile)
			* [exec](https://github.com/SnakeskinTpl/Snakeskin/wiki/exec)
	* [Консольное API](https://github.com/SnakeskinTpl/Snakeskin/wiki/%D0%9A%D0%BE%D0%BD%D1%81%D0%BE%D0%BB%D1%8C%D0%BD%D0%BE%D0%B5-API)
24. [FAQ](https://github.com/SnakeskinTpl/Snakeskin/wiki/faq)