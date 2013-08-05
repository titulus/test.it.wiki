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
Tests is basic functional of *test.it* framework.

They all:
+ check some received value or values;
+ can receive exact number of arguments *(return an error instead of the value if not)*;
+ add their result in the [current level stack](//github.com/titulus/testit/wiki/API#groups).

There are list of all availible tests (v.1.0.0):
+ <a name="test.it-nonfalse"></a> `test.it( value )` - checks `value` for non-false value.
    
    Simplify it looks like:
        ```javascript
        if ( value ) {return 'pass'} else {return 'fail'}
        ```
    So every `value` which will pass `if` test - will pass `test.it( value )`.
        ```javascript
// Next tests will pass
test.it( 1 );
test.it( 'text' );
test.it( true );
test.it( window );
test.it( alert );
test.it( 2+2 === 4 );
var a = 10;
test.it( a > 5 );

// Next tests will fail
test.it( 0 );
test.it( '' );
test.it( false );
test.it( 2+2 === 5 );
var a = 3;
test.it( a > 5 );
test.it( null );
test.it( NaN );

// Next line will return error
test.it( );
test.it( 1, 2, 3 );

// Next line will throw the ReferenceError and will not be executed
test.it( myNotDefinedVariable );
test.it( myNotDefinedFunction() );
        ```
+ <a name="test.it-equality"></a> `test.it( value1, value2 )` - checks the equality between `value1` & `value2`.
    
    There are not simply `value1 == value2`. But used `deepCompare()` function from [here](http://stackoverflow.com/a/1144249/1771942). It can compare any type of values, but obviously they must be of the same type.
    ```javascript
// Next tests will pass
test.it( 5, 5 )
test.it( 'text', 'text' )
test.it( [1,2,3], [1,2,3] )
test.it( {a:1,b:2}, {a:1,b:2} )

// Next tests will fail
test.it( 5, 1 )
test.it( 'text', 'line' )
test.it( '10', 10 )
test.it( [1,2,3], [3,2,1] )
test.it( {a:1,b:2}, {a:1,b:2,c:3} )
    ```
+ <a name="test.them"></a> `test.them( values )` - checks for non-false all values in an `values`.
    
    Is similar to `test.it( value )` but check for non-false more then 1 values, but they must be contained in `values` array.
    ```javascript
// Next tests will pass
test.them( [1,'text',true,window,alert] )

// Next tests will fail
test.them( [1,'text',true,window,alert,false] )

// Next line will return error
test.them( )
test.them( 1 )
test.them( 1, 2 )
test.them( [1,2], 2 )
    ```
+ <a name="test.type"></a> `test.type( value, type )` - checks the type (`function`, `object`, ...) of an `value`.
    
    Uses `test.typeof()` function - more powerfull then common `typeof()`. It recognizes `array`, `boolean`, `date`, `error` (`evalerror`, `rangeerror`, `referenceerror`, `syntaxerror`, `typeerror`, `urierror`), `function`, `nan` & `number`, `object`, `regexp`, `string`, `window`, `dom`, `nodelist`.

    There no matter Case of type name. Feel free to use 'String' or 'string' or 'StRiNg' etc.
    ```javascript

    ```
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