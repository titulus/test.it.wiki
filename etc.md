### Install
You just need to add 
```html
<script src='path/to/testit.js'></script>
```
to the end of  `<body>` tag. That's it!

### Example
Here are 100 lines of code
```javascript
console.log( // look how the test.typeof() works
    test.typeof(1)
   ,test.typeof("text")
   ,test.typeof([1,2,3])
   ,test.typeof({a:1,b:2})
   ,test.typeof()
   ,test.typeof(document)
   ,test.typeof(document.getElementsByTagName("body"))
   ,test.typeof(window)
   ,test.typeof(/yes it is RegExp/));

(function firstFunction() { // look how the test.trace() works
    (function secondFunction() {
        (function lastFunction() {
            console.log(test.trace());
        })();
    })();
})();

var Family = { // Here is some complex object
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
var myIQ = 100; // and value
var Nothing; // and empty value

test.it("hello world"); // Let"s add some simple tests
test.it(2+2==5).comment("i didn't learn algebra at school"); // with comment
test.it(Infinity>Infinity-1).comment("philosophically is not it?"); // with expression
// check equalence
test.it(myIQ,"genious").comment("Am I genious?");
test.it(myIQ,(1+10)*12 - 34 + 5*5*5 - 123).comment("check my IQ to be a normal");
// try some chain stuff
if (test.it(Family).comment("Does Family exist? Is it not empty?").result()) {
    console.info("by if: ","Yep! Here it is!");
} else {
    console.warn("by if: ","ALARM! there is no Family");
}
// do it again in a better way
test.it(Nothing).comment("Does Nothing exist? Is it not empty?").callback(
    function(){console.info("by callback: ","Yep! Here it is!");}
   ,function(){console.warn("by callback: ","ALARM! there is no Nothing");});

test.group("Empty group",function(){}); // try to make a group
test.group('Family tests',function(){ // let's unite it!
    test.it(Family.name,"Zukerberg").comment("Are we testing Zukerberg's family?");
    test.it(Family.name,"Desiderio").comment("Or Desiderio's?");
}).comment("unite!");
test.group("Family tests",function(){ // and add some test after
    test.it(Family.pet).comment("Do we have a pet?")
        .callback(function(){
            // I added a test in your test, so you can test while you're testing
            test.it(Family.pet,{type:"dog", name:"google"}).comment("Is it a right pet?");
        });
    test.it(Family.house).comment("Do we have a House?")
        .callback(function(){
            // the next test will not be executed
            test.it(Family.pet,{type:"Huge", color:"green"}).comment("Is it a right House?"); 
        });
});
test.group("here comes strange tests",function(){
    // test the existence of the most important Family properties
    test.them([Family.pet, Family.members])
        .comment("There must be members with a pet to call it a 'Family'");
    // test types of names
    test.types([Family.pet.name, Family.name],"string")
        .comment("Are names of the string type?");
    // here is some magic
    var numberOfMembers = test.type(Family.members,"Array")
        .comment("Are there several members, not just a member?")
        .arguments()[0].length;
    test.it(numberOfMembers>5).comment("Is it a big family?");
    // So if we know how many members there are, let;s check their age
    test.group("Members age",function(){
        for (i=0;i<numberOfMembers;i++) {
            test.it(Family.members[i].age>25)
                .comment("Is "+Family.members[i].name+" older then 25?");
        }
        test.it().comment("yep, here is error"); // add some error to see the trace
    });
});
// add a final test deep in a group
test.group("here come strange tests").group("Members age",function(){
    test.it("bye").comment("good");
});

test.done();
```
In Chrome Dev console it looks like:

![chorme result](http://habrastorage.org/storage2/862/867/ea4/862867ea409e7ff3bb8a808c46a34b08.png)