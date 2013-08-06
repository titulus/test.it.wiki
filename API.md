##Contents
* [Basic properties](API#basic-properties)
  * [Methods](API#methods)
      + [`test.done()`](API#wiki-test.done)
      * [tests](API#tests):
          + [`test.it( value )`](API#wiki-test.it-nonfalse)
          + [`test.it( value1, value2 )`](API#wiki-test.it-equality)
          + [`test.them( values )`](API#wiki-test.them)
          + [`test.type( value, type )`](API#wiki-test.type)
          + [`test.types( values [, type] )`](API#wiki-test.types)
      * [groups](API#groups):
          + [`test.group( name, function(){ ... } )`](API#wiki-test.group-new)
          + [`test.group( name )`](API#wiki-test.group-link)
          + [Nesting](API#nesting)
  * [Attributes](API#attributes)
      + [`test.root`](API#wiki-test.root)
* [Chaining](API#chaining)
  + [Chain-openers](API#chain-openers)
  * [Chain-links](API#chain-links)
      + [`.comment( text )`](API#wiki-.comment)
      + [`.callback( funcIfpass [, funcIffail [, funcIferror]])`](API#wiki-.callback)
  * [Chain-closers](API#chain-closers)
      + [`.result()`](API#wiki-.result)
      + [`.arguments()`](API#wiki-.arguments)
* [features](API#features):
  + [`test.typeof( value )`](API#wiki-test.typeof)
  + [`test.trace()`](API#wiki-test.trace)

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
+ can be `passed`, `failed` and ended with `error`
+ add their result in the [current level stack](API#nesting).

In output every test looks like:

![tests](http://habrastorage.org/storage2/9d6/261/649/9d6261649b0d302f373a8a172caa91f3.png)

*Every passed test collapsed by default. In screenshot it uncollapsed to be more representable*

First line consist 
+ `status` - display result of test (`passed`, `failed` or `error`);
+ `comment` - user-defined text

Second line may to consist:
+ `description` - text which describe test type and result
+ `error` - some type of error, signifying that arguments in test is incorrect
    
    Error displays:
    + `type` - type of error:
        + `RangeError` - there are more or less arguments than expected
        + `TypeError` - type of one ore more arguments is incorrect
    + `message` - describe error more understandable
    + `trace` - result of [`test.trace()`](API#wiki-test.trace)
    + `error object` - real error if you need mode details

Last line consist:
+ `arguments` - array of recieved arguments.

#####There are list of all availible tests (v.1.0.0):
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
    
    Is similar to [`test.it( value )`](API#wiki-test.it-nonfalse) but check for non-false more then 1 values, but they must be contained in `values` array.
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
    
    Uses [`test.typeof()`](API#wiki-test.typeof) function - more powerful then common `typeof()`. It recognizes `Array`, `Boolean`, `Date`, `Error` (`EvalError`, `RangeError`, `ReferenceError`, `SyntaxError`, `TypeError`, `UriError`), `Function`, `NaN` & `Number`, `Object`, `RegExp`, `String`, `Window`, `HTML`, `NodeList`.

    There no matter case of type name. Feel free to use 'String' or 'string' or 'StRiNg' etc.
    ```javascript
// Next tests will pass
test.type( 1, 'number' )
test.type( 'text', 'String' )
test.type( alert, 'function' )

// Next tests will pass
test.type( 'text', 'number' )
test.type( alert, 'String' )
test.type( 1, 'function' )

// Next line will return error
test.type( )
test.type( 1 )
test.type( 1, 2 )
test.type( 1, 'myType' )
test.type( 1, 'number', 3 )
    ```
+ <a name="test.types"></a> `test.types( values [, type] )` - checks the equality between types of all values in `values`. If `type` defined - types of values will be compared with it.

    Is similar to [`test.type( value, type )`](API#wiki-test.type) but check types more then 1 values, but they must be contained in `values` array.
    ```javascript
// Next tests will pass
test.types( [1,2,3,new Number()] )
test.types( [1,2], 'number' )
test.types( ['asd','dsa'], 'string' )

// Next tests will fail
test.types( [1,2,'text'] )
test.types( ['asd','dsa'], 'number' )

// Next line will return error
test.types( )
test.types( 1 )
test.types( 1, 2 )
test.types( 1, 'number' )
test.types( [1,2], 'myType' )
test.types( [1,2], 'number', 3 )
    ```

###groups
Groups are extrimly useful tool, which allows multi-level combining tests.

Like tests, they are:
+ can be `passed`, `failed` and ended with `error` - it depeds on worth result in their stack
+ add their result in the [current level stack](API#nesting).

In output groups looks like:

![groups](http://habrastorage.org/storage2/7f5/cc8/cc8/7f5cc8cc8a0e7d8a204baa421c34221e.png)

*Every passed group collapsed by default. In screenshot it uncollapsed to be more representable*

First line:
+ `name` - user defined name of the group.
+ `status` - can be `passed`, `failed` or `error`.
+ `counters` - numbers separated by `/` signifiers number of passed, failed and error tests/groups.
+ `time` - time in miliseconds spended on code in this group.
+ `comment` - user defined text.

Second and other lines - represent stack of this group, it ma consist another groups and tests.

####There are two ways to use `test.group`
+ <a name="test.group-new"></a> `test.group( name, function(){ ... } )` - made new group.
    
    If group already exist, extend it.
    ```javascript
// will make group 'first group'
test.group('first group',function(){
    // ... here goes first tests
});

// add tests to group 'first group'
test.group('first group',function(){
    // ... here goes second tests
});
    ```
    Code above is similar to:
    ```javascript
// will make group 'first group'
test.group('first group',function(){
    // ... here goes first tests
    // ... here goes second tests
});
    ```
+ <a name="test.group-link"></a> `test.group( name )` - return `test` object - to provide [nesting](API#nesting) and [chaining](API#chaining)
    
    Provide transit to next-level group
    ```javascript
// will make group
test.group('first group',function(){
    // ... here goes first tests
});

// return link to group 'group in first group'
test.group('first group')
    ```
    ####Nesting
    `test.group` provide multi-level nesting. `test.group( name, function(){ ... } )` can be nested in another `test.group( name, function(){ ... } )` like this:
    ```javascript
// will make group with group in it
test.group('first group',function(){
    // ... here goes first tests
    test.group('group in first group',function(){
        // ... here goes second tests
    });
    // ... here goes third tests
});
    ```
    With `test.group( name )` you can use nesting this way
    ```javascript
// will make group with group in it
test.group('first group',function(){
    // ... here goes first tests
    test.group('group in first group',function(){
        // ... here goes second tests
    });
    // ... here goes third tests
});

// add tests to group 'group in first group'
test.group('first group').group('group in first group',function(){
    // ... here goes fourth tests
});
    ```
    Code above is similar to: 
    ```javascript
// will make group with group in it
test.group('first group',function(){
    // ... here goes first tests
    test.group('group in first group',function(){
        // ... here goes second tests
        // ... here goes fourth tests
    });
    // ... here goes third tests
});
    ```

    Groups throw error if recieved 0 or more then 2 arguments, or if there are 1 arguments, with non existing name:
    ```javascript
    test.group( );
    test.group('wrong group',function(){
        test.it(true); 
    },3);
    test.group('non existing group')
    ```

###Attributes:
+ <a name="test.root"></a> `test.root` - return zero-level group.
  
    All result will get in it. Any type of output bases on it.

    Empty root has structure:
    ```javascript
{
    type: "group",
    name: "root",
    status: undefined,
    time: 0,
    result: {
        pass: 0,
        fail: 0,
        error: 0,
        total: 0
    },
    stack: []
}
    ```
    Every test located outside groups and first-level groups will get into `root.stack`.

    When any test/group get into any stack, `result` counters and `status` of current and all previous levels (till `root`) are updates. But counters of `result` mean number of test/groups in current level only.


##Chaining
Chain - set of functions, starts from Chain-opener, continue by Chain-links *(there is no limit on the number)* and ended with Chain-closer.
```javascript
chainOpener().chainLink().chainLink().chainCloser();
// or
chainOpener()
  .chainLink()
  .chainLink()
  .chainCloser();
```

###Chain-openers
+ [test](API#test)
+ [groups](API#groups)

###Chain-links
+ <a name=".comment"></a> `.comment( text )` - add comment to test/group
    
    If there are more then one `.comment( text )` in chain - only last will be used.
    ```javascript
test.group('first group',function(){
    test.it(true).comment('test with true argument');
}).comment('group with only one test');
    ```
+ <a name=".callback"></a> `.callback( function(){ /* funcIfpass */}[, function(){ /* funcIffail */}[, function(){ /* funcIferror */}]])` - will execute `funcIfpass` if test/group pass, `funcIffail` if it failed, `funcIferror` if it cause error.
    
    `funcIffail` and `funcIferror` are not required.
    ```javascript
// will cause two alerts: 'test pass' - first, and 'group pass' - after
test.group('first group',function(){
    test.it(true).callback(function(){alert('test pass')}
                          ,function(){alert('test fail')}
                          ,function(){alert('test error')});
}).callback(function(){alert('group pass')}
           ,function(){alert('group fail')}
           ,function(){alert('group error')});
    ```

###Chain-closers
They all return something. So it makes sense to assign chain with closer to some variable, or use it like argument in some function.
+ <a name=".result"></a> `.result()` - return result of test/group
    
    Returned value has `boolean` type.
    + `true` - if test had pass
    + `false` - otherwise
    ```javascript
// will cause two alerts: 'test true' - first, and 'group true' - after
alert('group '+test.group('first group',function(){
    alert('test '+test.it(true).result());
}).result());
    ```
+ <a name=".arguments"></a> `.arguments()` - return single argument or array of arguments from test **(not from group!)**
    
    This is only Chain-closer that can't be used in chains started from `test.group`, because groups are not saves their arguments in arguments array.
    ```javascript
// will cause alert: 'test true'
alert('test '+test.it(true).arguments());

// even if test cause error, there will be allert: 'test 1,2,3'
alert('test '+test.it(1,2,3).arguments());
    ```

So you can use chains like this:
```javascript
test.group('first group',function(){test.it('single')})
    .comment('group with simple test')
    .callback(function(){alert('test has been passed')})
    .result() // -> true
test.group('second group',function(){test.it('first','second')})
    .comment('group with test equalence')
    .result() // -> false

test.it('single')
    .comment('test a simple string')
    .arguments() // -> 'single'
test.it('first','second')
    .comment('test two string')
    .callback(null, function(){alert('test has been failed')})
    .arguments() // -> ['first','second']
```

##features
They are not produce any tests or tests manipulations. There are some usefull fuctions, which are used in core of `test.it` framework.
+ <a name="test.typeof"></a> `test.typeof( value )` - determines and return the type of `value`.
    
    It recognizes `Array`, `Boolean`, `Date`, `Error` (`EvalError`, `RangeError`, `ReferenceError`, `SyntaxError`, `TypeError`, `UriError`), `Function`, `NaN` & `Number`, `Object`, `RegExp`, `String`, `Window`, `HTML`, `NodeList`.
    ```javascript
test.typeof(1); // -> Number
test.typeof(NaN); // -> NaN
test.typeof(Infinity); // -> Number
test.typeof('text'); // -> String
test.typeof(window); // -> Window
test.typeof(null); // -> null
test.typeof(document); // -> HTML
    ```
+ <a name="test.trace"></a> `test.trace()` - return list *(joined by "\n")* of lines in your code that have been performed to call the current line.
    
    It is not true `trace()` because result are filtered from any lines in core of `test.it` framework
    ```javascript
(function firstFunction(){
    (function secondFunction(){
        console.log(test.trace());
    })()
})()
    ```
    Code above will put in console *Chrome*:
    ```
secondFunction (http://path/to/script.js:3:26)
firstFunction (http://path/to/script.js:4:7)
http://path/to/script.js:5:3
    ```