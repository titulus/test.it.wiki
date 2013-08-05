##Contents
* [Basic properties](//github.com/titulus/testit/wiki/API#basic-properties)
  * [Methods](//github.com/titulus/testit/wiki/API#methods)
    + [`test.done()`](//github.com/titulus/testit/wiki/API#wiki-test.done)

##Basic properties
Basic API availible through `test` object
###Methods:
+ <a name="test.done"></a> `test.done()` - outputs the result to the console.

This method **must be** a last line of code in your tests.

example:
```javascript
var a = 1;
var b = 2;
test.it(a+b === 3);

test.done(); // outputs result
```
![test.done()](http://habrastorage.org/storage2/65b/b36/154/65bb3615435d5fcb260d3cffb7af70cc.png)


[tests](//github.com/titulus/testit/wiki/api#tests):
+ [`test.it( value )`](//github.com/titulus/testit/wiki/api#test.it-nonfalse) - checks `value` for non-false value.
+ [`test.it( value1, value2 )`](//github.com/titulus/testit/wiki/api#test.it-equality) - checks the equality between `value1` & `value2`.
+ [`test.them( values )`](//github.com/titulus/testit/wiki/api#test.them) - checks the equality among all values in an `values`.
+ [`test.type( value, type )`](//github.com/titulus/testit/wiki/api#test.type) - checks the type (`function`, `object`, ...) of an `value`.
+ [`test.types( values [, type] )`](//github.com/titulus/testit/wiki/api#test.types) - checks the equality among the types of all values in `values`.

[groups](//github.com/titulus/testit/wiki/api#groups):
+ [`test.group( name, function(){ ... } )`](//github.com/titulus/testit/wiki/api#test.group-new) - make new group
+ [`test.group( name )`](//github.com/titulus/testit/wiki/api#test.group-link) - return link to group

### <a name="Attributes"></a> Attributes:
+ [`test.root`](//github.com/titulus/testit/wiki/api#test.root) - return zero-level group.

##[Chaining](//github.com/titulus/testit/wiki/api#chaining)
[Chain-openers](//github.com/titulus/testit/wiki/api#chain-openers) - test and groups.

[Chain-links](//github.com/titulus/testit/wiki/api#chain-links)
+ [`.comment( text )`](//github.com/titulus/testit/wiki/api#.comment) - add comment to previous test/group
+ [`.callback( funcIfpass [, funcIffail [, funcIferror]])`](//github.com/titulus/testit/wiki/api#.callback) - 

[Chain-closers](//github.com/titulus/testit/wiki/api#chain-closers)
+ [`.result()`](//github.com/titulus/testit/wiki/api#.result)
+ [`.arguments()`](//github.com/titulus/testit/wiki/api#.arguments)