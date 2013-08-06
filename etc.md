### Install
You just need to add 
```html
<script src='path/to/testit.js'></script>
```
to the end of  `<body>` tag. That's it!

### Example
Here is 100 lines of code
```javascript
// Here some complex object
var Family = {
    name: 'Desiderio',
    pet: {
        type: 'dog',
        name: 'google'
    },
    members: [
        {
            name: 'Titulus',
            age: 23
        },
        {
            name: 'Dude',
            age: Infinity
        }
    ]
}
var Community;

// add type of Family to log
console.log(test.typeof(Family));

// Let's add some tests
test.it('hello world')

// with comments
test.it('hello habr')
    .comment('hello to community');

// check some staff
if (test.it(Family)
        .comment('Is Family exist? Is it not empty?')
        .result()) {
    console.info('by if: ','Yep! Here it is!');
} else {
    console.warn('by if: ','ALARM! there are no Family');
}
// do it again in better way
test.it(Community)
    .comment('Is Community exist? Is it not empty?')
    .callback(
        function(){console.info('by callback: ','Yep! Here it is!');}
       ,function(){console.warn('by callback: ','ALARM! there are no Community');});

test.group('Family tests',function(){
    test.it(Family.name,'Zukerberg')
        .comment('Are we test Zukerberg\'s family?');
    test.it(Family.name,'Desiderio')
        .comment('Or Desiderio\'s?');
    
    test.it(Family.pet)
        .comment('Do we have a pet?')
        .callback(function(){
            test.it(Family.pet,{type:'dog', name:'google'})
                .comment('Is it right pet?');
        });

    test.it(Family.house)
        .comment('Do we have a House?')
        .callback(function(){
            // next test will not be executed
            test.it(Family.pet,{type:'Huge', color:'green'})
                .comment('Is it right House?'); 
        });

    // test existance of most important Family properties
    test.them([Family.pet, Family.members])
        .comment('There must be memebers with pet, to call it a \'Family\'');

    // test types of names
    test.types([Family.pet.name, Family.name],'string')
        .comment('Is names are string type');

    // here some magic
    var numberOfMembers = test.type(Family.members,'Array')
        .comment('Is it a several members, nor a single member?')
        .arguments()[0].length;
    test.it(numberOfMembers===2)
        .comment('Is it only two members?');

    // So if we know how many members there, lets check their age
    test.group('Members age',function(){
        for (i=0;i<numberOfMembers;i++) {
            // console.log(1,i)
            test.it(Family.members[i].age>25)
                .comment('Is '+Family.members[i].name+' older then 25?');
            // console.log(2,i)
        }

        // add some error to see the trace
        test.it()
            .comment('yep, here is error');

        // add the similar trace to log before results
        console.log(test.trace());
    });
});

test.done()
```
In Chrome Dev console it looks like:

![chorme result](http://habrastorage.org/storage2/e24/ae4/47d/e24ae447d481a661c611bb6db1a2b418.png)

After expand all pass tests:

![chrome result expanded](http://habrastorage.org/storage2/ac8/0c7/c70/ac80c7c70ad93fe3509320e729db909a.png)