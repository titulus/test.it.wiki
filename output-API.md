## Contents
+ [For the developers](output-API#for-the-developers)
* [API](output-API#api)
  + [`.print()`](output-API#wiki-.print)
  + [`.test()`](output-API#wiki-.test)
  + [`.group()`](output-API#wiki-.group)
  + [`.error()`](output-API#wiki-.error)
+ [List](output-API#list)

## For the developers
`test.it` framework use strategy pattern for separating output modules from core. They are called **printers**. You need to know it's simple API to write your own printer (e.g. into the page DOM).

To tell the truth, for that moment (v1.2.1), there is only one public method [`.print()`](output-API#wiki-.print) used by core. But you must implement all of them, for reason of providing future releases.

## API
  + `.print( value )` - checks `.type` of value, and if it:
    + 'test' - delegate call to the [`.test()`](output-API#wiki-.test)
    + 'group' - delegate call to the [`.group()`](output-API#wiki-.group)
    + 'error' - delegate call to the [`.error()`](output-API#wiki-.error)
    + otherwise - outputs `value` in standart mode *(e.g. `console.log(value)`, `document.write(value)` etc.)*
  + `.test( test )` - outputs `test`
  + `.group( group )` - outputs `group`
  + `.error( error )` - outputs `error`

## List
+ ['test.it-firebug'](https://github.com/titulus/testit/blob/master/test.it-firebug.js) - outputs via Web Console API.
  Example in Google Chrome
  ![chrome](http://makescreen.ru/i/e36c94b13a4d177f9ea00bbcdaa5ef.png)
+ ['test.it-nodej'](https://github.com/titulus/test.it-nodejs) - outputs via console in node.js
  Example in WindowsXP shell
  ![winxp](http://makescreen.ru/i/d049cc46847023ba696bb72d3a1c26.png)