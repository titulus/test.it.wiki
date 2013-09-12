## Contents
+ [For the developers](output-API#for-the-developers)

+ [List](output-API#list)

## For the developers
`test.it` framework use strategy pattern for separating output modules from core. They are called **printers**. You need to know it's simple API to write your own printer (e.g. into the page DOM).

To tell the truth, for that moment (v1.2.1), there is only one public method [`.print()`](output-API#wiki-printer.print) used by core. But you must implement all of them, for reason of providing future releases.



## List
