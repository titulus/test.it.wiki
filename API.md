##Contents
+ [First of all](API#first-of-all)
* [Basic functionality](API#basic-functionality)
  * [tests](API#tests):
      * [`test.it( value )`](API#wiki-test.it-nonfalse)
          + [`test.them( values )`](API#wiki-test.them)
      + [`test.it( value1, value2 )`](API#wiki-test.it-equality)
      * [`test.is( value, type )`](API#wiki-test.type)
          + [`test.are( values [, type] )`](API#wiki-test.types)
  * [groups](API#groups):
      + [`test.group( name, function(){ ... } )`](API#wiki-test.group-new)
      + [`test.group( name )`](API#wiki-test.group-link)
* [Modifiers](API#modifiers)
  + [`.comment( text )`](API#wiki-.comment)
  + [`.addTrace( [level] )`](API#wiki-.addTrace)
  + [`.callback( funcIfpass [, funcIffail [, funcIferror]])`](API#wiki-.callback)
  * [Prior modifiers](API#prior-modifiers)
      + [`.addTime()`](API#wiki-.addtime)
      + [`.exclude`](API#wiki-.exclude) or [`.x`](API#wiki-.exclude)
  * [Final modifiers](API#final-modifiers)
      + [`.arguments()`](API#wiki-.arguments)
      + [`.result()`](API#wiki-.result)
      + [`.done()`](API#wiki-.done)
* [Core](API#core)
  + [`test.getRoot()`](API#wiki-test.getroot)
  + [`test.printer()`](API#wiki-test.printer)  
* [Features](API#features):
  + [`test.typeof( value )`](API#wiki-test.typeof)
  + [`test.trace()`](API#wiki-test.trace)

## First of all
All API is available only through the `test` object. It can be called directly, or after the other functions.

I advise you to read [named parameter idiom (method chaining)](http://en.wikipedia.org/wiki/Method_chaining)

##Basic properties
Basic API is available through the `test` object
###Methods:
+ <a name=".done"></a> `.done()` - outputs the [`root`](API#wiki-test.root) into the console.
    The usual way - to call this method after all tests and groups.
    example:
    ```javascript
    var a = 1;
    var b = 2;
    test.it(a+b === 3);

    test.done(); // outputs the result
    ```
    ![test.done()](http://habrastorage.org/storage2/65b/b36/154/65bb3615435d5fcb260d3cffb7af70cc.png)

    But it can be called as group/test [chain-closer](API#chain-closers). In this case, it will output group/test in which chain it was called.

    If it called in some group scope, that group will be outputted.

    example:
    ```javascript
    test.group('first group',function(){
        // ... here goes the tests

        test.done(); // outputs the first group
    });
    ```
    ```javascript
    test.group('first group').done(); // outputs the first group
    ```
    ```javascript
    test.it(someThing).done(); // outputs the test
    ```


####tests
Tests are a basic functional of the *test.it* framework.

They all:
+ check some received value or values;
+ can receive the exact number of arguments *(return an error instead of the value if not)*;
+ can be `passed`, `failed` and ended with `error`
+ add their results to the [current level stack](API#nesting).

The output of each test looks like:

![tests](http://habrastorage.org/storage2/9d6/261/649/9d6261649b0d302f373a8a172caa91f3.png)

*Each passed test is collapsed by default. In a screenshot it's showed as uncollapsed to look more representative*

The first line consists of
+ `status` - displays the result of a test (`passed`, `failed` or `error`);
+ `comment` - a user-defined text

The second line may consist of:
+ `description` - a text which describes the test type and the result
+ `error` - some type of error signifying that arguments in a test are incorrect
    
    Error displays:
    + `type` - the type of error:
        + `RangeError` - there are more or fewer arguments than expected
        + `TypeError` - the type of one or more arguments is incorrect
    + `message` - describes an error
    + `trace` - the result of [`test.trace()`](API#wiki-test.trace)
    + `error object` - a real error if you need more details

The last line consists of:
+ `arguments` - the array of the received arguments.

#####There is a list of all available tests (v.1.0.0):
+ <a name="test.it-nonfalse"></a> `test.it( value )` - checks `value` for non-false value.
    
    Simplified, it looks like:
        ```javascript
        if ( value ) {return 'pass'} else {return 'fail'}
        ```
    So each `value` which will passes `if` test will pass `test.it( value )`.
        ```javascript
// The next tests will pass
test.it( 1 );
test.it( 'text' );
test.it( true );
test.it( window );
test.it( alert );
test.it( 2+2 === 4 );
var a = 10;
test.it( a > 5 );

// The next tests will fail
test.it( 0 );
test.it( '' );
test.it( false );
test.it( 2+2 === 5 );
var a = 3;
test.it( a > 5 );
test.it( null );
test.it( NaN );

// The next lines will return an error
test.it( );
test.it( 1, 2, 3 );

// The next line will throw the ReferenceError and will not be executed
test.it( myNotDefinedVariable );
test.it( myNotDefinedFunction() );
        ```
+ <a name="test.it-equality"></a> `test.it( value1, value2 )` - checks the equality between `value1` & `value2`.
    
    This is not just `value1 == value2`. The `deepCompare()` function is used here which is taken from [here](http://stackoverflow.com/a/1144249/1771942). It can compare any types of values, but obviously they must be of the same type.
    ```javascript
// The next tests will pass
test.it( 5, 5 )
test.it( 'text', 'text' )
test.it( [1,2,3], [1,2,3] )
test.it( {a:1,b:2}, {a:1,b:2} )

// The next tests will fail
test.it( 5, 1 )
test.it( 'text', 'line' )
test.it( '10', 10 )
test.it( [1,2,3], [3,2,1] )
test.it( {a:1,b:2}, {a:1,b:2,c:3} )
    ```
+ <a name="test.them"></a> `test.them( values )` - checks for non-false value all elements in the `values` array.
    
    It is similar to [`test.it( value )`](API#wiki-test.it-nonfalse) but checks for non-false more than 1 value, which must be contained in the `values` array.
    ```javascript
// The next tests will pass
test.them( [1,'text',true,window,alert] )

// The next tests will fail
test.them( [1,'text',true,window,alert,false] )

// The next lines will return an error
test.them( )
test.them( 1 )
test.them( 1, 2 )
test.them( [1,2], 2 )
    ```
+ <a name="test.type"></a> `test.type( value, type )` - checks the type (`function`, `object`, ...) of the `value`.
    
    It uses [`test.typeof()`](API#wiki-test.typeof) function which is  more powerful than common `typeof()`. It recognizes `Array`, `Boolean`, `Date`, `Error` (`EvalError`, `RangeError`, `ReferenceError`, `SyntaxError`, `TypeError`, `UriError`), `Function`, `NaN` & `Number`, `Object`, `RegExp`, `String`, `Window`, `HTML`, `NodeList`.

    There is no matter how the name is written. You can type 'String', or 'string', or 'StRiNg' etc.
    ```javascript
// The next tests will pass
test.type( 1, 'number' )
test.type( 'text', 'String' )
test.type( alert, 'function' )

// The next tests will pass
test.type( 'text', 'number' )
test.type( alert, 'String' )
test.type( 1, 'function' )

// The next lines will return an error
test.type( )
test.type( 1 )
test.type( 1, 2 )
test.type( 1, 'myType' )
test.type( 1, 'number', 3 )
    ```
+ <a name="test.types"></a> `test.types( values [, type] )` - checks the equality between the types of all elements in the `values` array. If the `type` is defined - the types of elements will be compared with it.

    It is similar to [`test.type( value, type )`](API#wiki-test.type) but checks the types of more than 1 value, which must be contained in the `values` array.
    ```javascript
// The next tests will pass
test.types( [1,2,3,new Number()] )
test.types( [1,2], 'number' )
test.types( ['asd','dsa'], 'string' )

// The next tests will fail
test.types( [1,2,'text'] )
test.types( ['asd','dsa'], 'number' )

// The next lines will return an error
test.types( )
test.types( 1 )
test.types( 1, 2 )
test.types( 1, 'number' )
test.types( [1,2], 'myType' )
test.types( [1,2], 'number', 3 )
    ```

###groups
Groups are an extremely useful tool, which allows multi-level combining of tests.

Like tests, they:
+ can be `passed`, `failed` and ended with `error` - it depends on the worst result in their stack
+ add their result to the [current level stack](API#nesting).

The output of groups looks like:

![groups](http://habrastorage.org/storage2/7f5/cc8/cc8/7f5cc8cc8a0e7d8a204baa421c34221e.png)

*Each passed group is collapsed by default. In the screenshot they are shown as uncollapsed to look more representative*

The first line:
+ `name` - a user-defined name of the group.
+ `status` - can be `passed`, `failed` or `error`.
+ `counters` - numbers separated by `/` signify the number of passed, failed and error tests/groups.
+ `time` - time in milliseconds spent on executing code in this group.
+ `comment` - a user-defined text.

The second and following lines represent the stack of this group, it may consist of another groups and tests.

####There are two ways to use `test.group`
+ <a name="test.group-new"></a> `test.group( name, function(){ ... } )` - makes a new group.
    
    If the group already exists, it extends it.
    ```javascript
// will make the group 'first group'
test.group('first group',function(){
    // ... here go the first tests
});

// adds tests to the group 'first group'
test.group('first group',function(){
    // ... here go the second tests
});
    ```
    The code above is similar to:
    ```javascript
// will make the group 'first group'
test.group('first group',function(){
    // ... here go the first tests
    // ... here go the second tests
});
    ```
+ <a name="test.group-link"></a> `test.group( name )` - returns the `test` object to provide [nesting](API#nesting) and [chaining](API#chaining)
    
    Provides a transit to the next-level group
    ```javascript
// will make the group
test.group('first group',function(){
    // ... here go the first tests
});

// returns the link to the group 'group in first group'
test.group('first group')
    ```
    ####Nesting
    `test.group` provides multi-level nesting. `test.group( name, function(){ ... } )` can be nested in another `test.group( name, function(){ ... } )` like this:
    ```javascript
// will make the group with a group in it
test.group('first group',function(){
    // ... here go the first tests
    test.group('group in first group',function(){
        // ... here go the second tests
    });
    // ... here go the third tests
});
    ```
    With `test.group( name )` you can use nesting in this way
    ```javascript
// will make the group with a group in it
test.group('first group',function(){
    // ... here go the first tests
    test.group('group in first group',function(){
        // ... here go the second tests
    });
    // ... here go the  third tests
});

// adds tests to the group 'group in first group'
test.group('first group').group('group in first group',function(){
    // ... here go the fourth tests
});
    ```
    The code above is similar to: 
    ```javascript
// will make the group with a group in it
test.group('first group',function(){
    // ... here go the first tests
    test.group('group in first group',function(){
        // ... here go the second tests
        // ... here go the fourth tests
    });
    // ... here go the third tests
});
    ```

    A group throws an error if it receives 0 or more than 2 arguments, or if there is only 1 argument with a non-existing name:
    ```javascript
    test.group( );
    test.group('wrong group',function(){
        test.it(true); 
    },3);
    test.group('non existing group')
    ```

###Attributes:
+ <a name="test.root"></a> `test.root` - returns a zero-level group.
  
    All results will get in it. Any type of output is based on it.

    An empty root has the structure:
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
    Every test located outside the groups and the first-level groups will get into `root.stack`.

    When any test/group gets into any stack, the `result` counters and the `status` of the current and all previous levels (till `root`) are updated. But the counters of the `result` mean the number of test/groups in the current level only.


##Chaining
Chain - is a set of functions, which starts from a Chain-opener *(with Chain-preporatory)*, is followed by Chain-links *(there is no limit on the number)* and ends with a Chain-closer.
```javascript
chainPreporatory.chainOpener().chainLink().chainLink().chainCloser();
// or
chainPreporatory.chainOpener()
  .chainLink()
  .chainLink()
  .chainCloser();
```

###Chain-preparatory
They add something to a test/group. Added staff can be used inside of test/group by core of `testit` framework. They must be called between `test` and `chainOpener`

+ <a name=".time"></a> `.time` - adds spended time to the test
    
    example
    ```javascript
test.time.it(someThing());
    ```
    ![time](http://habrastorage.org/storage2/453/593/9f7/4535939f7e0a1fdef45769a59d863e67.png)

+ <a name=".exclude"></a> `.exclude` - makes test/group unpushable into current level group stack
    
    Is reasonable to use it with [`.done()`](API#wiki-.done) *([async](etc#async) tests eg)*, or [`.callback()`](API#wiki-.callback) etc.

    example
    ```javascript
alert(test.exclude.it(someThing).result()); // will alert true/false
test.exclude.group('some group',function(){ ... }).done(); // will output group into console
    ```

###Chain-openers
+ [test](API#test)
+ [groups](API#groups)

###Chain-links
+ <a name=".comment"></a> `.comment( text )` - adds a comment to a test/group
    
    If there are more than one `.comment( text )` in a chain - only the last will be used.
    ```javascript
test.group('first group',function(){
    test.it(true).comment('test with true argument');
}).comment('group with only one test');
    ```
+ <a name=".callback"></a> `.callback( function(){ /* funcIfpass */}[, function(){ /* funcIffail */}[, function(){ /* funcIferror */}]])` - will execute `funcIfpass` if a test/group passes, `funcIffail` if it fails, `funcIferror` if it causes an error.
    
    `funcIffail` and `funcIferror` are not required.
    ```javascript
// will cause two alerts: 'test pass' - the first one, and 'group pass' - the following one
test.group('first group',function(){
    test.it(true).callback(function(){alert('test pass')}
                          ,function(){alert('test fail')}
                          ,function(){alert('test error')});
}).callback(function(){alert('group pass')}
           ,function(){alert('group fail')}
           ,function(){alert('group error')});
    ```
+ <a name=".addTrace"></a> `.addTrace( level )` - adds trace to a test/group.
    
    `level` - Number of trace lines which will be added

    if `level` undefined - all trace will be added.

    example:
    ```javascript
(function firstFunction() {
    (function secondFunction() {
        (function lastFunction() {
            test.it(1).addTrace(0); // adds only curent line
            test.it(1).addTrace();  // adds every lines of trace
        })();
    })();
})();
    ```
    ![addTrace](http://habrastorage.org/storage2/920/ac3/ee5/920ac3ee58e5074ae87e9a411f8e8e2d.png)

###Chain-closers
They all return something. So it makes sense to assign chain to some variable, or to use it like an argument in some function.
+ <a name=".result"></a> `.result()` - returns the result of a test/group
    
    The returned value has `boolean` type.
    + `true` - if test is passed
    + `false` - otherwise
    ```javascript
// will cause two alerts: 'test true' - the first one, and 'group true' - the following one
alert('group '+test.group('first group',function(){
    alert('test '+test.it(true).result());
}).result());
    ```
+ <a name=".arguments"></a> `.arguments()` - returns a single argument or an array of arguments from the test **(not from a group!)**
    
    This is the only Chain-closer that can't be used in chains that start with `test.group`, because groups don't save their arguments in an arguments array.
    ```javascript
// will cause the alert: 'test true'
alert('test '+test.it(true).arguments());

// even if a test causes an error, there will be an alert: 'test 1,2,3'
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
They do not produce any tests or tests manipulations. There are some useful functions, which are used in the core of `test.it` framework.
+ <a name="test.typeof"></a> `test.typeof( value )` - determines and returns the type of `value`.
    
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
+ <a name="test.trace"></a> `test.trace()` - returns the list *(joined by "\n")* of lines in your code that were performed to call the current line.
    
    It is not a true `trace()` because any links to the code lines of the `test.it` framework were removed from the results
    ```javascript
(function firstFunction(){
    (function secondFunction(){
        console.log(test.trace());
    })()
})()
    ```
    The code above will put into *Chrome* console the next lines:
    ```
secondFunction (http://path/to/script.js:3:26)
firstFunction (http://path/to/script.js:4:7)
http://path/to/script.js:5:3
    ```