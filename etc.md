### Installation
You just need to add 
```html
<script src='path/to/testit.js'></script>
```
to the end of  `<body>` tag. That's it!

### Example
Here are 100 lines of code
```javascript
// Here is some complex object
var Family = {
    name: "Desiderio",
    pet: {
        type: "dog",
        name: "google"
    },
    members: [
        {
            name: "Titulus",
            age: 23
        },
        {
            name: "Dude",
            age: Infinity
        }
    ]
}
var Community;

// adds the type of Family to the log
console.log(test.typeof(Family));

// Lets add some tests
test.it("hello world")

// with comments
test.it("hello habr")
    .comment("hello to community");

// checks some stuff
if (test.it(Family)
        .comment("Does Family exist? Is it not empty?")
        .result()) {
    console.info("by if: ","Yep! Here it is!");
} else {
    console.warn("by if: ","ALARM! there is no Family");
}
// does it again in a better way
test.it(Community)
    .comment("Does Community exist? Is it not empty?")
    .callback(
        function(){console.info("by callback: ","Yep! Here it is!");}
       ,function(){console.warn("by callback: ","ALARM! there is no Community");});

test.group("Family tests",function(){
    test.it(Family.name,"Zukerberg")
        .comment("Are we testing Zukerberg's family?");
    test.it(Family.name,"Desiderio")
        .comment("Or Desiderio's?");
    
    test.it(Family.pet)
        .comment("Do we have a pet?")
        .callback(function(){
            test.it(Family.pet,{type:"dog", name:"google"})
                .comment("Is it a right pet?");
        });

    test.it(Family.house)
        .comment("Do we have a House?")
        .callback(function(){
            // next test will not be executed
            test.it(Family.pet,{type:"Huge", color:"green"})
                .comment("Is it a right House?"); 
        });

    // tests the existence of the most important Family properties
    test.them([Family.pet, Family.members])
        .comment("There must be memebers with a pet to call it a 'Family'");

    // test types of names
    test.types([Family.pet.name, Family.name],"string")
        .comment("The names are of the string type");

    // here some magic
    var numberOfMembers = test.type(Family.members,"Array")
        .comment("Are there several members, not just one?")
        .arguments()[0].length;
    test.it(numberOfMembers===2)
        .comment("Are there only two members?");

    // So if we know how many members there are, let's check their age
    test.group("Members age",function(){
        for (i=0;i<numberOfMembers;i++) {
            // console.log(1,i)
            test.it(Family.members[i].age>25)
                .comment("Is "+Family.members[i].name+" older then 25?");
            // console.log(2,i)
        }

        // adds some error to see the trace
        test.it()
            .comment("yep, here is an error");

        // adds the similar trace to the log before the results
        console.log(test.trace());
    });
});

test.done();
```
In Chrome Dev console it looks like:

![chorme result](http://habrastorage.org/storage2/e24/ae4/47d/e24ae447d481a661c611bb6db1a2b418.png)

After expand all the passed tests:

![chrome result expanded](http://habrastorage.org/storage2/ac8/0c7/c70/ac80c7c70ad93fe3509320e729db909a.png)