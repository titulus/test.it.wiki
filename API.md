##Contents
+ [First of all](API#first-of-all)
* [Basic functionality](API#basic-functionality)
  * [Tests](API#tests):
      * [`test.it( value )`](API#wiki-test.it-validity)
          + [`test.them( values )`](API#wiki-test.them)
      + [`test.it( value1, value2 )`](API#wiki-test.it-equality)
      * [`test.is( value, type )`](API#wiki-test.type)
          + [`test.are( values [, type] )`](API#wiki-test.types)
  * [Groups](API#groups):
      + [`test.group( name, function(){ ... } )`](API#wiki-test.group-new)
      + [`test.group( name )`](API#wiki-test.group-link)
      + [Nesting](API#nesting)
* [Modifiers](API#modifiers)
  * [Common modifiers](API#common-modifiers)
      + [`.comment( text )`](API#wiki-.comment)
      + [`.addTrace( [level] )`](API#wiki-.addTrace)
      + [`.callback( funcIfpass [, funcIffail [, funcIferror]])`](API#wiki-.callback)
  * [Prior modifiers](API#prior-modifiers)
      + [`.addTime()`](API#wiki-.addtime)
      + [`.exclude`](API#wiki-.exclude) or [`.x`](API#wiki-.exclude)
  * [Final modifiers](API#final-modifiers)
      + [`.arguments()`](API#wiki-.arguments)
      + [`.result()`](API#wiki-.result)
      + [`.print( [otherPrinter] )`](API#wiki-.print)
* [Core](API#core)
  + [`test.getRoot()`](API#wiki-test.getroot)
  + [`test.printer()`](API#wiki-test.printer)  
* [Features](API#features):
  + [`test.typeof( value )`](API#wiki-test.typeof)
  + [`test.trace()`](API#wiki-test.trace)

## First of all
All API is available only through the `test` object. It can be called directly, or after the other functions.

I advise you to read [named parameter idiom (method chaining)](http://en.wikipedia.org/wiki/Method_chaining)

## Basic functionality
Since **testit** - testing framework, everything is based on tests and their grouping.
### Tests
Tests are a fundamental functional of the **testit** framework.

They all:
+ check some received value or values;
+ can receive the exact number of arguments *(return an error instead, if there was more or less arguments than expected)*;
+ can be `passed`, `failed` and ended with `error`
+ add their results to the [current level stack](API#nesting).

The output of each test looks like:

![tests](http://habrastorage.org/storage2/9d6/261/649/9d6261649b0d302f373a8a172caa91f3.png)

*Each passed test is collapsed by default. In the screenshot it's showed as uncollapsed to look more representative*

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

#####There is a list of all available tests (v.1.2.0):
+ <a name="test.it-validity"></a> `test.it( value )` - checks validity of `value`.
    
    Simplified, it looks like:
        ```javascript
        if ( value ) {return 'pass'} else {return 'fail'}
        ```
    So each `value` which will passes `if` - will pass `test.it( value )`.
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
test.it( null );
test.it( NaN );
test.it( 2+2 === 5 );
var a = 3;
test.it( a > 5 );

// The next lines will return an error
test.it( );
test.it( 1, 2, 3 );

// The next line will throw the ReferenceError and will not be executed
test.it( myNotDefinedVariable );
test.it( myNotDefinedFunction() );
        ```
    + <a name="test.them"></a> `test.them( values )` - checks for non-false value all elements in the `values` array.

        It is the plural form of [`test.it( value )`](API#wiki-test.it-validity)
            ```javascript
// The next tests will pass
test.them( [1,'text', true, window,alert] )

// The next tests will fail
test.them( [1,'text', false, window,alert,] )

// The next lines will return an error
test.them( )
test.them( 1 )
test.them( 1, 2 )
test.them( [1,2], 2 )
            ```
+ <a name="test.it-equality"></a> `test.it( value1, value2 )` - checks the equality between `value1` & `value2`.
    
    This is not just `value1 == value2`. The `deepCompare()` function is used here. Look at it on [stackoverflow](http://stackoverflow.com/a/1144249/1771942). It can compare any types of values. Obviously they must be of the same type.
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
+ <a name="test.is"></a> `test.is( value, constructor )` - checks constructor of `value` to be equal to the `constructor`.
    
    The simplest example of this test usage - verify type of `value`.
    ```javascript
// The next tests will pass
test.is( 1, Number );
test.is( 'text', String );
test.is( alert, Function );
function constr(){};
var instance = new constr;
test.is( instance, constr );

// The next tests will fail
test.is( 1, String );
test.is( instance, Object );

// The next lines will return an error
test.is( );
test.is( 1 );
test.is( 1, 2 );
test.is( 1, notDefinedConstructor );
test.is( 1, Number, 3 );
    ```
    + <a name="test.are"></a> `test.are( values [, constructor] )` - checks the equality between the constructors of all elements in the `values` array. If the `constructor` is defined - the constructors of elements will be compared with it.

        It is the plural form of [test.is()](API#wiki-test.is)
        ```javascript
    // The next tests will pass
    test.are( [1,2,3,new Number()] );
    test.are( [1,2], Number );
    test.are( ['asd','dsa'], String );

    // The next tests will fail
    test.are( [1,2,'text'] );
    test.are( ['asd','dsa'], Number );

    // The next lines will return an error
    test.are( );
    test.are( 1 );
    test.are( 1, 2 );
    test.are( 1, Number );
    test.are( [1,2], notDefinedType );
    test.are( [1,2], Number, 3 );
        ```
### Groups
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

#### There are two ways to use `test.group`
+ <a name="test.group-new"></a> `test.group( name, function(){ ... } )` - makes a new group, or add new code to exist group whith that `name`.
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
+ <a name="test.group-link"></a> `test.group( name )` - returns link to the `group` object by it's `name`.
    
    Provides a transit to the next-level group
    ```javascript
// will make the group
test.group('first group',function(){
    // ... here go the first tests
});

// returns the link to the group 'group in first group'
test.group('first group')
    ```
    ##### Nesting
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
test.group('first group')
    .group('group in first group',function(){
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
    test.group('non existing group');
    ```




### Modifiers:
Modifiers can intensify tests and groups. And endows it with additional functions. All of them calls in chain with selected test or group. Some ([prior](API#prior-modifiers)) must be called before. Other ([common](API#common-modifiers)) - after. And few of them ([final](API#final-modifiers)) - must be the last call in chain.

#### Common modifiers
+ <a name=".comment"></a> `.comment( text )` - adds a comment to a test or group.
    ```javascript
test.group('first group',function(){
    test.it(true).comment('test with true argument');
}).comment('group with only one test');
    ```
+ <a name=".addTrace"></a> `.addTrace( [level] )` - adds trace to a test/group.
    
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

+ <a name=".callback"></a> `.callback( funcIfpass[, funcIffail[, funcIferror]])` - will execute `funcIfpass` if a test or group passes, `funcIffail` if it fails, `funcIferror` if it causes an error.
    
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
#### Prior modifiers
+ <a name=".addtime"></a> `.addTime` - adds spended time to the test

    **Notice:** *group show spended time by default. This modifier works only with tests*
    example
    ```javascript
test.addTime().it(someThing());
    ```
    ![time](http://habrastorage.org/storage2/453/593/9f7/4535939f7e0a1fdef45769a59d863e67.png)

+ <a name=".exclude"></a> `.exclude` or `.x` - makes test or group unpushable into stack of current level group. `.x` is alias to `.exclude`.
    
    This modifier should be the first call in chain, right after `test` object. Is reasonable to use it with [final modifiers](API#final-modifiers).

    example
    ```javascript
alert(test.exclude.it(someThing).result()); // will alert true/false
test.x.group('some group',function(){ ... }).print(); // will output group into console
    ```

#### Final modifiers
That class of modifiers should be the last call in chain. They do not provide chaining.
+ <a name=".arguments"></a> `.arguments()` - returns a single argument or an array of arguments from the test **(not from a group!)**
    
    This is the only Chain-closer that can't be used in chains that start with `test.group`, because groups don't save their arguments in an arguments array.
    ```javascript
// will cause the alert: 'test true'
alert('test '+test.it(true).arguments());

// even if a test causes an error, there will be an alert: 'test 1,2,3'
alert('test '+test.it(1,2,3).arguments());
    ```
+ <a name=".result"></a> `.result()` - returns the result of a test/group
    
    The returned value has `boolean` type.
    + `true` - if test/group is passed
    + `false` - otherwise
    ```javascript
// will cause two alerts: 'test true' - the first one, and 'group true' - the following one
alert('group '+test.group('first group',function(){
    alert('test '+test.it(true).result());
}).result());
    ```
    Calling `.result()` only with `test` object can be used in [CI](http://en.wikipedia.org/wiki/Continuous_integration) *(Continuous integration)*. Obviously it's return `true` if all tests and groups pass.
    ```javascript
return test.result();
    ```
+ <a name=".print"></a> `.print( [otherPrinter] )` - outputs test or group results via default [`printer`](API#wiki-test.printer). If `otherPrinter` defined - outputs via him.
    ```javascript
test.group('first group',function(){
    test.it(someThing).print(); // outputs the test
}).print(); // outputs the first group

// there are another way to output groups
test.group('first group').print(); // outputs the first group
    ```

    if it's was called directly from `test` object - outputs group of curent scope.
    ```javascript
test.group('first group',function(){
    // ... here goes the tests

    test.print(); // outputs the first group
});
    ```

    The common way - to call this method after all tests and groups.
    example:
    ```javascript
var a = 1;
var b = 2;
test.it(a+b === 3);

test.print(); // outputs all result via default printer
    ```
    ![test.print()](http://habrastorage.org/storage2/65b/b36/154/65bb3615435d5fcb260d3cffb7af70cc.png)

    Output via other printer
    ```javascript
test.print(otherPrinter); // outputs all result via otherPrinter
    ```

#### Combination
There are modifiers-chaining availible. So you can use chains like this.
```javascript
test.addTime().it(some)
     .comment('comment to test')
     .callback(function(){alert('test has been passed')})
     .arguments(); // -> [some]
test.x.group('excluded group', function(){ ... })
     .comment('comment to group')
     .result(); // -> true/false
```

## Core
+ <a name="test.getroot"></a> `test.getRoot()` - returns a zero-level group.
    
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
+ <a name="test.printer"></a> `test.printer( new printer )` - change default output to specified in `printer` strategy.
    
    It used in initial part of tests. See examples on [etc page](https://github.com/titulus/testit/wiki/etc#install).

    This method provide changing strategy of output. Read more about [Strategy Pattern](http://en.wikipedia.org/wiki/Strategy_pattern) *[wiki]*

## Features
They do not produce any tests or tests manipulations. There are some useful functions, which are used in the core of **testit** framework.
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