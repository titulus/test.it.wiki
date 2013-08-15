### Install
You just need to add 
```html
<script src='path/to/testit.js'></script>
```
to the end of  `<body>` tag. That's it!

btw you can use this construction:
```html
<!-- framework -->
<script src='../testit.js'></script>
<!-- your script -->
<script src='./script.js'></script>
<!-- your tests -->
<script src='./tests.js'></script>
<!-- a trick to not worry about the call of test.done() -->
<script>test.done();</script>
```

### Async
To test the async functional use the following structures
```javascript
asyncFunction(); // that function will fill asyncVariable and asyncResult

// testing group of tests
setTimeout(function () {
    test.group('async tests',function(){
        test.it(asyncResult);
        test.it(asyncVariable);
    }).done(); // .done() is required to output result
}, 2000); // test group will be launched in 2 seconds

// testing single tests
setTimeout(function () {
     test.it(asyncVariable).done(); // .done() is required to output result
}, 2000); // test will be launched in 2 seconds
```
Tests and groups in setTimeout function will be run in `root` scope. For running in some group scope use group [nesting](API#nesting).
```javascript
setTimeout(function () {
    test.group('group name')
        .group('async tests',function(){
            test.it(asyncResult);
            test.it(asyncVariable);
        }).done();
}, 2000);
```
To prevent pushing results in stack of `root` use [`.exclude`](API#wiki-.exclude)
```javascript
// testing group of tests
setTimeout(function () {
    test.exclude.group('async tests',function(){
        test.it(asyncResult);
        test.it(asyncVariable);
    }).done(); // test group will not be pushed into root stack
}, 2000);

// testing single tests
setTimeout(function () {
     test.exclude.it(asyncVariable).done(); // test will not be pushed into root stack
}, 2000);
```