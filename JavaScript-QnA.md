## Javascript Fundamentals

#### Building blocks of JavaScript expressions

>JavaScript recognizes the following five types of primitive values: Numbers, Boolean, String being the most basic and useful types. Other two are null and undefined.  
Objects and functions are the other fundamental elements in the language. You can think of objects as named containers for values, and functions as procedures that your application can perform.

**Quiz:**  

1: What will be the output of the following code:
```
var bestAge = null;  
var muchTooOld = 3 * bestAge;  
console.log(muchTooOld);
```
**Answer:** 0  
**Reason:** The null value behaves like the number 0, while undefined behaves like the special value NaN (Not a Number). If you compare a null value and an undefined value, they are equal. When you want to declare a variable and initialize it, but do not want to give it any particular value, assign it the value null.
  
2: What will be the output of the following code:
```
var currentCount;  
var finalCount = 1 * currentCount;  
console.log(finalCount);
```  
**Answer:** NaN  
**Reason:** If you declare a variable without assigning a value to it, it has the value undefined. finalCount has the value NaN because currentCount is undefined.
  
3: What will be the output of the following code:  
```
var x = 2000;  
var y = "Hello";  
x = x + y;  
console.log(x);
```  
**Answer:** 2000Hello  
**Reason:**  
>In JavaScript, you can perform operations on values of different types without causing an exception. The JavaScript interpreter implicitly converts, or coerces, one of the data types to that of the other, then performs the operation. The rules for coercion are the following:

>If you add a number and a string, the number is coerced to a string.  
If you add a Boolean and a string, the Boolean is coerced to a string.  
If you add a number and a Boolean, the Boolean is coerced to a number.
  
4: What is 2+true?

**Answer:** 3  
**Reason:** The plus operator between a number and a boolean or two boolean will convert boolean to number. Hence, true converts to 1 and you get result of 2+1
  
5: What is '6'+9?

**Answer:** 3  
**Reason:** 69. If one of the operands of the plus (+) operator is string it will convert other number or boolean to string and perform a concatenation. For the same reason, "2"+true will return "2true"
  
6: What is the value of 4+3+2+"1"?

**Answer:** 91  
**Reason:** The addition starts from the left, 4+3 results 7 and 7+2 is 9. So far, the plus operator is performing addition as both the operands are number. After that 9 + "1" where one of the operands is string and plus operator will perform concatenation.

7: What is the value of "1"+2+4?

**Answer:** "124"  
**Reason:** For this one "1" + 2 will produce "12" and "12"+4 will generates "124".

#### Object-Oriented JavaScript

>In JavaScript everything is an object except for the primitive data types (boolean, number and string), and undefined. On the other hand null is actually an object reference even though you may believe at first otherwise. This is the reason typeof null returns "object".

>In Javascript:  
* Booleans can be objects (or primitive data treated as objects)
* Numbers can be objects (or primitive data treated as objects)
* Strings can be objects (or primitive data treated as objects)
* Dates are always objects
* Maths are always objects
* Regular expressions are always objects
* Arrays are always objects
* Functions are always objects
* Objects are objects 

>In javascript, we can create an object using object literal:  
var obj = {};

>We can also create an object using constructor function:  
var obj = new Object();

>We should favor _**literal notation over constructor function**_ because:  
1. literal notation is obviously shorter to type.  
2. It emphasizes that javascript objects are simply mutable hashes and not something that needs to be baked from a “recipe” (from a class).  
3. The Object() constructor accepts a parameter and, depending on the value passed, it may decide to delegate the object creation to another built-in constructor and return a different object than you expect.  

>Let's have a look at Array literal. To declare an array, we can simply do:  
var a = []  
or  
var a = new Array();  

>There is one obvious reason we should definitely avoid using Array constructor. Let's check through it in details. Say we create arrays with elements 1,2,3  
//using literal  
var a = [1,2,3];  
//using constructor  
var b = new Array(1,2,3);  

>//so far so good  
for(var i=0; i<3; i++){  
    console.log(a[i],b[i]);  
}  

>Everything looks fine. Now, we simply want to create an array with element 1;  
//using literal  
var a = [1];  

>//using constructor  
var b = new Array(1);  

>//now see the funny part  
console.log(a[0]) //no problem, we get 1  
console.log(b[0])//big problem! we get 'undefined'!!!  

>How come this happen? It turns out that when we pass a single number to the Array() constructor, it doesn’t become the value of the first array element. It sets the length of the array instead! So, new Array(1) creates an array with length of 1, but no actual elements! How awful it is!

>What if we do var b = new Array(3.14)? Well, you will simply get "RangeError: invalid array length"

>Also note, there are two ways to access an object's property:  
1. Using dot(.) notation. Example: obj.property  
2. Bracket([]) notation. Example: obj[property]  

>Generally speaking, they do the same job.
Nevertheless, the bracket notation has an added advantage.

>Bracket notation can use variables, so it is useful in two instances where dot notation will not work:  
1) When the property names are dynamically determined (when the exact names are not known until runtime).  
2) When using a for..in loop to go through all the properties of an object.

8: What will be the output of the following code snippets:
```
var x = {}; //x is now an object  
console.log(typeof x);  
console.log(x instanceof Object);  
console.log('\n');

var x = []; //x is now an array  
console.log(typeof x);  
console.log(x instanceof Array);  
console.log(x instanceof Object);  
console.log('\n');

var x = "2014-12-30 11:02:35 IST"; //x is now an string  
console.log(typeof x);  
console.log(x instanceof Object);  
console.log(x instanceof String);  
console.log(x instanceof Date);  
console.log('\n');

var x = new String();  
x = "2014-12-30 11:02:35 IST"; //x is now an string  
console.log(typeof x);  
console.log(x instanceof Object);  
console.log(x instanceof String);  
console.log(x instanceof Date);  
console.log('\n');

var x = false;  
console.log(typeof x);  
console.log(x instanceof Object);  
console.log(x instanceof Boolean);  
console.log('\n');

var x = new Boolean();  
x = true; //x is now an string  
console.log(typeof x);  
console.log(x instanceof Object);  
console.log(x instanceof Boolean);  
console.log(x instanceof String);  
console.log('\n');

var x = 10.001;  
console.log(typeof x);  
console.log(x instanceof Object);  
console.log(x instanceof Number);  
console.log('\n');

var x = function(){};  
console.log(typeof x);  
console.log(x instanceof Object);  
console.log(x instanceof Function);  
console.log('\n');
```  
**Answer:**  
object  
true

object  
true  
true

string  
false  
false  
false

string  
false  
false  
false

boolean  
false  
false

boolean  
false  
false  
false

number  
false  
false

function  
true  
true
  
9: What will be the output of the following code snippets:  
```
var f = function g() {  
  return 23;  
};  
console.log(typeof g());  
console.log(typeof g);  
console.log(typeof f);
```  
**Answer:**  
Error  
undefined  
function  
**Reason:**  
>This is a _**named function expression**_. 'g' is the function name. The important part is this name can be used by the code inside the function(g()) to refer to the function itself, but the code outside the function cannot see it at all.

10: What will be the output of the following code snippets:
```
(function f(f) {  
 return typeof f();  
})(function () {  
   return 1;  
  });
```  
A. "number"  
B. "undefined"  
C. "function"  
D. Error

**Answer:** A

11: What will be the output of the following code snippets:
```
var f = (function f() {  
          return "1";  
        }, function g() {  
             return 2;  
            })();  
typeof f;  
```  
A. "string"  
B. "number"  
C. "function"  
D. "undefined"

**Answer:** B  
>**Reason:** _**immediate function**_. f === 2.

12: What will be the output of the following code snippets:
```
var x = 1;  
if (function f() {}) {  
  x += typeof f;  
}  
console.log(x);
```  
A. 1  
B. "1function"  
C. "1undefined"  
D. NaN

**Answer:** C  
**Reason:** This is exactly like:
var x = 1;  
if (g=function f(){}) {  
   x += typeof f;  
}  
console.log(x);

13: What will be the output of the following code snippets:
```
var x = [typeof x, typeof y][1];
typeof typeof x;
```  
A. "number"  
B. "string"  
C. "undefined"  
D. "object"

**Answer:** B  
**Reason:** Actually, you don't really have to figure out what x really is. No matter what it is, typeof x must be a string indicating what x type is. It is either 'undefined' ,'string', 'object' or 'number', typeof typeof x must be string then.

14: What will be the output of the following code snippets:
```
function f() {
  return f;
}
console.log(new f() instanceof f);
```  
A. true  
B. false

**Answer:** B  
>**Reason:** Simply remember in javascript, everything is a _**singleton**_.

15: What will be logged?  
```
for(var i = 0; i < 10; i++) {
 setTimeout(function() {  
    console.log(i);  
   }, 10);  
}
```  

**Answer:** The above will not output the numbers 0 through 9, but will simply print the number 10 ten times.  
**Reason:**  
>The console log is inside the _**anonymous function**_ of setTimeout and setTimeout is executed when current call stack is over. So, the loop finishes and before setTimeout get the chance to execute. However, anonymous functions keep a reference to i by creating a _**closure**_. Since, the loop is already finished, the value i has been set to 10. When setTimeout use the value of i by reference, it gets the value of i as 10. Hence, you see 10 ten times.

16: What will be logged?  
```
var str = "hello hello world";  
console.log(str.replace("hello","hi"));
```
**Answer:** hi hello world  
**Reason:**  
>By default, only the first occurance is replaced by replace(). Solution is console.log(str.replace(/hello/g,"hi")); here 'g' stands for global. Similarly 'i' for ignore case and 'm' for match over multiple lines. Refer [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp) for more info on _**Regular Epressions**_.

17: What will be logged?  
```
var a = {  
 speed: 160,  
 name: "Hyundai",  
 start: function(){  
    return this.speed;
   }  
}  
console.log(JSON.stringify(a));  
console.log(a.start());
```
**Answer:** {"speed":160,"name":"Hyundai"}  
       160

18: What will be logged?
```
var b = function(){  
         var self = this;  
         this.speed = 160;  

         this.start = function(){  
           start2();  
           return this.speed;  
          };

         var start2 = function(){  
          console.log("hello world!");  
          return "test";  
         };

         return this;  
       }();  
console.log(b.start());  
```  

**Answer:** hello world!  
            160  
**NOTE:**  
>This illustrates the use of _**anonymous class definition**_. start2 is a private of this anonymous class and hence cannot be accessed outside the class definition.

>"this" keyword exposes public members of a class. It is context specific, i.e. it cannot be assigned a value and that it changes as per the context. Best practice is to store the main parent context in some variable like 'self'.

>Public functions retains the context, i.e. this.start() will not change the context for this, whereas var start2 = function(){..} will create a new context.

19: What will be logged?
```
var car = {  
  speed: 160,  
  name: "Hyundai",  
  start: function(){  
    return this.speed;
  }  
}

for(var property in car){  
  console.log(property);  
  console.log(car[property]);  
  console.log(car.property);  
  console.log('\n');  
}  
```

**Answer:**  
speed  
160  
undefined

name  
Hyundai  
undefined

start  
[Function]  
undefined

20: What will be logged?
```
var add = function(a, b){  
	if(a !== undefined && b !== undefined){  
		this.sum = a+b;  
	}  

	return this;  
}

var instanceOfAdd = add(10, 15);  
var instanceOfAdd2 = add(15, 20);
```

**Answer:**  
35  
35  
**NOTE:**  
>This is because of the _**anonymous object**_. Every time this anonymous function is invoked, it overwrites the previous instance. Solution to this will be a named functions as follows:

>```
function adder(a, b){  
	if(a !== undefined && b !== undefined){  
		this.sum = a+b;	 
	}  
	return this;  
}
var instanceOfAdd = new adder(10, 15);  
var instanceOfAdd2 = new adder(15, 20);  
//instanceOfAdd.sum = 50;  
console.log(instanceOfAdd.sum);  
console.log(instanceOfAdd2.sum);
```

>Notice the comment, sum being a public variable can be manipulated wrongly. Hence avoid exposing critical variables. Above solution is same as:

>```
var add = function(a, b){  
	if(a !== undefined && b !== undefined){  
		this.sum = a+b;	 
	}  
}
var instanceOfAdd = new add(10, 15);  
var instanceOfAdd2 = new add(15, 20);  
console.log(instanceOfAdd.sum);  
console.log(instanceOfAdd2.sum);  
```

21: How does **classes differ from functions** in JS?  
>**Answer:** It's important to note that there are no classes in JavaScript. Functions can be used to somewhat simulate classes. Only difference from an implementation point of view is, classes do not return anything, unless they are anonymous(which make it an internal member function and not a class).

>Classes are really used for encapsulating logical functions and properties into one type / entity and you can 'new' it up using constructor syntax. So if you define a 'Customer' class, you can instantiate it multiple times and each instance / object can have different values. They can even share the values if you define class level value using prototype.

>Since JS doesn't support class construct at the moment, functions can really act as individual method as well as container for other functions or types.


22: What will be the output of the following program:
```
var add = function(a, b){  
	if(a !== undefined && b !== undefined){  
		this.sum = a+b;	 
	}

	var test = function(){  
		console.log("hello");  
	}

	this.incrementSum2 = function(){  
		console.log(test());  
	}  
}


add.prototype.test2 = function(){  
	return "helloworld!";  
}  
add.prototype.incrementSum = function(){  
	console.log(this.test());  
	console.log(this.test2());  
	console.log(this.sum);  
};  

var adder = new add(10, 15);  

console.log(adder.sum);  

adder.incrementSum();
```

**Answer:**  
>There would be an error with message: Object has no method 'test'  
This is because ___**prototype functions cannot access private members of the class**___. If it was allowed, it would break the original class in any possible ways!

23: Does the below program depict correct scope creation? (True/False)
```
// Scope A: Global scope out here
var myFunction = function () {
  // Scope B: Local scope in here
  var myOtherFunction = function () {
    // Scope C: Local scope in here
  };
};
```

**Answer:**  
>All _**scopes in JavaScript**_ are created with Function Scope only, they aren't created by for or while loops or expression statements like if or switch. New functions = new scope - that's the rule.

24: Differentiate **scope and context** in JS.

**Answer:**  
>Every function invocation has both a scope and a context associated with it. Fundamentally, scope is function-based while context is object-based.

>A **context** of a function is the value of this for that function -- i.e. the object the function is called as a method of.

>**Scope** on the other hand defines the way JavaScript resolves a variable at run time. There is only two scopes in JavaScript -- global and function scope.

**Determine the output of the following programs:**

25: 
```
var test = (function(){
	var test = "hello world!";

	var fragment = "hello";

	var removeFragment = (function(){
		test = test.replace(fragment, "ok");
	}());

	return test;
}());

console.log(test);
```

**Answer:** ok world!

26:
```
a = "actonate";
console.log(a);
console.log(this.a);
console.log(window.a);
```
Note: a = 10 => this.a = 10! This is because for 'object.property', property need not be declared explicitly.

27: 
```
var self = this;
var add = (function(a,b){
    this.a = "A";
    self.a = "B";
    return a+b;
  })(15, 11);

console.log(add);
console.log(this.a);
console.log(self.a);
```

**Answer:**  
26  
B  
B


28:
```
//var self = this;

var adder = function(a, b){
     //self.a = "hello!"; //This works
     this.a = "hello!"; //Limited to only this object
     this.sum = a + b;
}


var adderObj = new adder(10, 1);

console.log(adderObj.sum);
console.log(this.a);
```

**Answer:**  
11   
undefined  
**Note:**  
If the comments are included in the code, the result would be:  
11  
hello  

>**Rule of thumb:** The _**context of 'this' changes**_ if you instantiate a new object or if you call a function owned by another object. But in case of a callback, this is a 'global' context. 

29: What will be the output of the following program:
```
this.name = "Shoaib!";

var Inserter = function(){
	this.test = "hello!";
	this.insertAsync = function(arr, value, callback){
		// arr.push(value);
		// callback(arr);
		setTimeout(function(){
			arr.push(value);
			callback(arr);
		}, 1);
		return true;
	}
	this.insertSync = function(arr, value){
		arr.push(value);
		return arr;
	}
}

var Classroom = function(){
	var students = []; //Private
	this.count = 0; //Public member for student count
	var self = this;
	var inserter = new Inserter();
	this.newStudent = function(cb){
		var student = {name: "ABC"};
		//Adding normally with the sync function, everything works fine!
		//students = inserter.insertSync(students, student);
		//this.count++;
		//console.log(students);
		var status = inserter.insertAsync(students, student, function(result){
			console.log("step 1")			
			students = result;
			// console.log(this.name);
			// console.log(this.test);
			// console.log(this.count);
			console.log(students);
			self.count++;
			cb();
		});
		console.log("step 2")
		//console.log(status);
		var flag = false;
		for(var i=1;i>=0;i++){
			if(i==10) { break; }
			console.log("iterating..." + i);
		}
		return true;
	}
}

//make the calls
var newClass = new Classroom();
newClass.newStudent(function(){
	console.log("The correct count - " + newClass.count);
});
console.log("The count - " + newClass.count);
```

**Answer:**  
step 2  
iterating...1  
iterating...2  
iterating...3  
iterating...4  
iterating...5  
iterating...6  
iterating...7  
iterating...8  
iterating...9  
The count - 0  
step 1  
[ { name: 'ABC' } ]  
The correct count - 1
Doubt: how did we confirm global context??

30: What is a **“closure” in JavaScript**? Provide an example.

**Answer:**  
>A closure is an inner function that has access to the variables in the outer (enclosing) function’s scope chain. The closure has access to variables in three scopes; specifically: (1) variable in its own scope, (2) variables in the enclosing function’s scope, and (3) global variables.

>Here is a simple example:
```
function foo(x) {
  var tmp = 3;
  function bar(y) {
    alert(x + y + (++tmp)); // will alert 16
  }
  bar(10);
}
foo(2);
```
(Doubt)[http://stackoverflow.com/questions/111102/how-do-javascript-closures-work]  

30: (Doubt-JavaScript closures vs. anonymous functions)[http://stackoverflow.com/questions/12930272/javascript-closures-vs-anonymous-functions]

31: var a=b=c=10 results in memory leak.
```
(function test(){
	var a=b=c=10;
	var z=20;
	console.log(a);
	console.log(b);
	console.log(c);
 }
)();
console.log(z);
console.log(a);
console.log(b);
console.log(c);
```
**Answer:** The statement var a=b=c=10 is treated as var this.a = this.b = this.c = 10. a, b and c now become global variables and they result in memory leak.  

32: Determine the output of the following two programs:  
PART A  
```
var a= 10;
function test(){
	console.log(a);
	var a = 20;
}
test();
```

PART B:  
```
var a= 10;
function test(){
	console.log(a);
}
test();
```

**Answer:**  
Part A: undefined  
Part B: 10  
**Reason:**  
>There's **read-time and run-time** in JS.

>Read-time is when the engine reads all of the code and evaluates everything at the global scope. >Usually this sets up hooks on events that will trigger code execution.

>Run-time is everything else.

>In the above example, part A, var a is declared in test() scope at read time, but is not assigned any value until it is logged. Hence the output is undefined. Remember that the closest(or latest immediate) scope is always used in case of a name conflict. Part B is pretty straightforward, var a is in global scope and has value 10.

33: Check if the statement results in true or false:  
a. "abc" == new String("abc")
b. "abc" === new String("abc")

**Answer:**  
a. true  
b. false  
**Reason:**  
>The identity (===) operator behaves identically to the equality (==) operator except no type conversion is done, and the types must be the same to be considered equal.

>The == operator will compare for equality after doing any necessary type conversions. The === operator will not do the conversion, so if two values are not the same type === will simply return false. It's this case where === will be faster, and may return a different result than ==. In all other cases performance will be the same.

>Here the == operator is checking the values of the two objects and returning true, but the === is seeing that they're not the same type and returning false. Which one is correct? That really depends on what you're trying to compare. It is better to bypass the question entirely and just don't use the String constructor to create string objects.   
Reference:[Stackoverflow](http://stackoverflow.com/questions/359494/does-it-matter-which-equals-operator-vs-i-use-in-javascript-comparisons)

#### Sources:  
[MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)  
[MSDN](http://msdn.microsoft.com/en-us/library/ie/67defydd(v=vs.94).aspx)  
[Blog](http://hengrui-li.blogspot.in/search/label/javascript)  
[JS](http://www.thatjsdude.com/interview/js2.html#this)  
[MDN objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_Objects)  
[Stack Overflow](http://stackoverflow.com/questions/17525450/object-vs-class-vs-function)  
[All about JS Scope](http://toddmotto.com/everything-you-wanted-to-know-about-javascript-scope/)  
[Closure I](http://javascriptissexy.com/understand-javascript-closures-with-ease/)
[Closure II](http://james.padolsey.com/javascript/closures-in-javascript/)
[Closure III](http://www.javascriptkata.com/2007/04/11/a-common-problem-with-the-powerful-javascript-closures/)

Additional good reads:
[JS common mistakes](http://corporate.tuenti.com/en/dev/blog/top-13-javascript-mistakes)
[JS Equality & Identity](http://rayfd.me/2007/03/18/really-understanding-javascripts-equality-and-identity/)