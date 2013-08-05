##Contents
* [Basic properties](//github.com/titulus/testit/wiki/API#basic-properties)
  * [Methods](//github.com/titulus/testit/wiki/API#methods)
      + [`test.done()`](//github.com/titulus/testit/wiki/API#wiki-test.done)
      * [tests](//github.com/titulus/testit/wiki/API#tests):
          + [`test.it( value )`](//github.com/titulus/testit/wiki/API#wiki-test.it-nonfalse)
          + [`test.it( value1, value2 )`](//github.com/titulus/testit/wiki/API#wiki-test.it-equality)
          + [`test.them( values )`](//github.com/titulus/testit/wiki/API#wiki-test.them)
          + [`test.type( value, type )`](//github.com/titulus/testit/wiki/API#wiki-test.type)
          + [`test.types( values [, type] )`](//github.com/titulus/testit/wiki/API#wiki-test.types)
      * [groups](//github.com/titulus/testit/wiki/API#groups):
          + [`test.group( name, function(){ ... } )`](//github.com/titulus/testit/wiki/API#wiki-test.group-new)
          + [`test.group( name )`](//github.com/titulus/testit/wiki/API#wiki-test.group-link)
  * [Attributes](//github.com/titulus/testit/wiki/API#attributes)
      + [`test.root`](//github.com/titulus/testit/wiki/API#wiki-test.root)
* [Chaining](//github.com/titulus/testit/wiki/API#chaining)
  + [Chain-openers](//github.com/titulus/testit/wiki/API#chain-openers)
  * [Chain-links](//github.com/titulus/testit/wiki/API#chain-links)
      + [`.comment( text )`](//github.com/titulus/testit/wiki/API#wiki-.comment)
      + [`.callback( funcIfpass [, funcIffail [, funcIferror]])`](//github.com/titulus/testit/wiki/API#wiki-.callback)
  * [Chain-closers](//github.com/titulus/testit/wiki/API#chain-closers)
      + [`.result()`](//github.com/titulus/testit/wiki/API#wiki-.result)
      + [`.arguments()`](//github.com/titulus/testit/wiki/API#wiki-.arguments)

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


####tests
+ <a name="test.it-nonfalse"></a> `test.it( value )` - checks `value` for non-false value.
+ <a name="test.it-equality"></a> `test.it( value1, value2 )` - checks the equality between `value1` & `value2`.
+ <a name="test.them"></a> `test.them( values )` - checks the equality among all values in an `values`.
+ <a name="test.type"></a> `test.type( value, type )` - checks the type (`function`, `object`, ...) of an `value`.
+ <a name="test.types"></a> `test.types( values [, type] )` - checks the equality among the types of all values in `values`.

###groups
+ <a name="test.group-new"></a> `test.group( name, function(){ ... } )` - make new group
+ <a name="test.group-link"></a> `test.group( name )` - return link to group

###Attributes:
+ <a name="test.root"></a> `test.root` - return zero-level group.

##Chaining
###Chain-openers - test and groups.

###Chain-links
+ <a name=".comment"></a> `.comment( text )` - add comment to test/group
+ <a name=".callback"></a> `.callback( funcIfpass [, funcIffail [, funcIferror]])` - will execute funcIfpass() if test/group pass, funcIffail() if it failed, funcIferror() if it cause error.

###Chain-closers
+ <a name=".result"></a> `.result()` - return result of test/group
+ <a name=".arguments"></a> `.arguments()` - return single argument or array of arguments from test **(not from group!)**