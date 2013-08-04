All API availible through object `test`.

tests:
+ `test.it( value )`
+ `test.it( value1, value2 )`
+ `test.them( values )`
+ `test.type( value, type )`
+ `test.types( values [, type] )`

groups - `test.group( name [, function(){ ... }] )`

Test and groups are chain-openers.

Chain-links
+ `.comment( text )`
+ `.callback( funcIfpass [, funcIffail [, funcIferror]])`

Chain-closers
+ `.result()`
+ `.arguments()`

Chaining
```javascript
test.it(some)
     .comment('comment to test')
     .callback(function(){alert('test has been passed')})
     .arguments(); // -> [some]
test.group('group', function(){ ... })
     .comment('comment to group')
     .result(); // -> true/false
```

Nesting:
```javascript
test.group('first group',function(){
  ...
  test.group('second group', function(){
    ...
  });
  ...
});
test.group('first group').group('second group',function(){ ... });
```
Test code must be ended by `test.done()`

Some features:
+ `test.typeof( entity )`
+ `test.trace()`