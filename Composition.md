fastn components can be composed so that they receive properties and functionality of multiple types.

``` javascript
fastn('ul:list', ...)
```

In this example, `ul` will fall into the _generic handler, assuming it is used, and will create a `<ul>` element, with all properties converted to attributes or properties on the node.

Then, the component will be passed to the `list` handler, which will add `.items` and `.template` properties, and will add children based on the given items/template.

Not all component handlers will place nice together, and some may override properties or functionality added by previous handlers.

Handlers will be called in the order they appear in the string passed to fastn.

To expand on the above example, assuming you have genericComponent and listComponent in your component handlers:

``` javascript
fastn('ul:list', {
	items: ['a','b','c'],
	template: function(){
		return fastn('li',
			fastn.binding('item')
		);
	}
})
```
[^ Try It](http://korynunn.github.io/fastn/try/#InJldHVybiBmYXN0bigndWw6bGlzdCcsIHtcbiAgICBpdGVtczogWydhJywnYicsJ2MnXSxcbiAgICB0ZW1wbGF0ZTogZnVuY3Rpb24oKXtcbiAgICAgICAgcmV0dXJuIGZhc3RuKCdsaScsXG4gICAgICAgICAgICBmYXN0bi5iaW5kaW5nKCdpdGVtJylcbiAgICAgICAgKTtcbiAgICB9XG59KTsi)

Would render as:

``` html
<ul>
	<li>a</li>
	<li>b</li>
	<li>c</li>
</ul>
```