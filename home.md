##[Properties](//github.com/titulus/testit/wiki/API)
+ [tests](//github.com/titulus/testit/wiki/API#tests) - `test.it( value )`, `test.it( value1, value2 )`, `test.them( values )`, `test.type( value, type )`, `test.types( values [, type] )`.
+ [groups](//github.com/titulus/testit/wiki/API#groups)- `test.group( name [, function(){ ... }] )`.
+ [done](//github.com/titulus/testit/wiki/API#wiki-test.done) - `test.done()`.
+ [root](//github.com/titulus/testit/wiki/API#wiki-test.root) - `test.root`.
+ [features](//github.com/titulus/testit/wiki/API#features) - `test.typeof( entity )`, `test.trace()`.



##[Chaining](//github.com/titulus/testit/wiki/API#chaining)
+ [Chain-preparatory](//github.com/titulus/testit/wiki/API#chain-preparatory) - `.time`, `.exclude`
+ [Chain-openers](//github.com/titulus/testit/wiki/API#chain-openers) - `test.it( value )`, `test.it( value1, value2 )`, `test.them( values )`, `test.type( value, type )`, `test.types( values [, type] )`, `test.group( name [, function(){ ... }] )`
+ [Chain-links](//github.com/titulus/testit/wiki/API#chain-links) -  `.comment( text )` , `.callback( funcIfpass [, funcIffail [, funcIferror]])`
+ [Chain-closers](//github.com/titulus/testit/wiki/API#chain-closers) -  `.result()` , `.arguments()`

example
```javascript
test.time.it(some)
     .comment('comment to test')
     .callback(function(){alert('test has been passed')})
     .arguments(); // -> [some]
test.exclude.group('group', function(){ ... })
     .comment('comment to group')
     .result(); // -> true/false
```

##[Nesting](//github.com/titulus/testit/wiki/API#nesting)
example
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

##[etc](//github.com/titulus/testit/wiki/etc)
+ [Install](//github.com/titulus/testit/wiki/etc#install)
+ [Async](//github.com/titulus/testit/wiki/etc#async)
+ [Example](//titulus.github.io/testit/)