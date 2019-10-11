## [Properties](//github.com/titulus/testit/wiki/API)
+ [tests](//github.com/titulus/testit/wiki/API#tests) - `test.it()`, `test.them()`, `test.is()`, `test.are()`.
+ [groups](//github.com/titulus/testit/wiki/API#groups) - `test.group()`.
+ [modifiers](//github.com/titulus/testit/wiki/API#modifiers) - `.comment()`, `.addTime()`, `addTrace()`, `.callback()`, `.result()`, `.arguments()`, `.print()`, `.exclude`(`.x`).
+ [root](//github.com/titulus/testit/wiki/API#wiki-test.getroot) - `test.getRoot()`, `test.r()`.
+ [features](//github.com/titulus/testit/wiki/API#features) - `test.typeof()`, `test.trace()`.

## [Combination](//github.com/titulus/testit/wiki/API#combination)
example
```javascript
test.addTime().it(some)
     .comment('comment to test')
     .callback(function(){alert('test has been passed')})
     .arguments(); // -> [some]
test.x.group('excluded group', function(){ ... })
     .comment('comment to group')
     .result(); // -> true/false
```

## [Nesting](//github.com/titulus/testit/wiki/API#nesting)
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

## [etc](//github.com/titulus/testit/wiki/etc)
+ [Install](//github.com/titulus/testit/wiki/etc#install)
+ [Async](//github.com/titulus/testit/wiki/etc#async)
+ [Example](//titulus.github.io/testit/)