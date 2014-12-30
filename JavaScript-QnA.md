**1. What will be the output of the following code:**

**var bestAge = null;**  
**var muchTooOld = 3 * bestAge;**  
**console.log(muchTooOld);**

**Answer:** 0  
**Reason:** The null value behaves like the number 0, while undefined behaves like the special value NaN (Not a Number). If you compare a null value and an undefined value, they are equal. When you want to declare a variable and initialize it, but do not want to give it any particular value, assign it the value null.


***

**2. What will be the output of the following code:**

**var currentCount;**  
**var finalCount = 1 * currentCount;**  
**console.log(finalCount);**

**Answer:** NaN  
**Reason:** If you declare a variable without assigning a value to it, it has the value undefined. finalCount has the value NaN because currentCount is undefined.

***

**3. What will be the output of the following code:**

**var x = 2000;**  
**var y = "Hello";**  
**x = x + y;**  
**console.log(x);**

**Answer:** 2000Hello  
**Reason:** In JavaScript, you can perform operations on values of different types without causing an exception. The JavaScript interpreter implicitly converts, or coerces, one of the data types to that of the other, then performs the operation. The rules for coercion are the following:

If you add a number and a string, the number is coerced to a string.  
If you add a Boolean and a string, the Boolean is coerced to a string.  
If you add a number and a Boolean, the Boolean is coerced to a number.

***

**4. What will be the output of the following code snippets:**

**var x = {}; //x is now an object**  
**console.log(typeof x);**  
**console.log(x instanceof Object);**  
**console.log('\n');**

**var x = []; //x is now an array**  
**console.log(typeof x);**  
**console.log(x instanceof Array);**  
**console.log(x instanceof Object);**  
**console.log('\n');**

**var x = "2014-12-30 11:02:35 IST"; //x is now an string**  
**console.log(typeof x);**  
**console.log(x instanceof Object);**  
**console.log(x instanceof String);**  
**console.log(x instanceof Date);**  
**console.log('\n');**

**var x = new String();**  
**x = "2014-12-30 11:02:35 IST"; //x is now an string**  
**console.log(typeof x);**  
**console.log(x instanceof Object);**  
**console.log(x instanceof String);**  
**console.log(x instanceof Date);**  
**console.log('\n');**

**var x = false;**  
**console.log(typeof x);**  
**console.log(x instanceof Object);**  
**console.log(x instanceof Boolean);**  
**console.log('\n');**

**var x = new Boolean();**  
**x = true; //x is now an string**  
**console.log(typeof x);**  
**console.log(x instanceof Object);**  
**console.log(x instanceof Boolean);**  
**console.log(x instanceof String);**  
**console.log('\n');**

**var x = 10.001;**  
**console.log(typeof x);**  
**console.log(x instanceof Object);**  
**console.log(x instanceof Number);**  
**console.log('\n');**

**var x = function(){};**  
**console.log(typeof x);**  
**console.log(x instanceof Object);**  
**console.log(x instanceof Function);**  
**console.log('\n');**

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

***

**5. What will be the output of the following code snippets:**

var f = function g() {  
  return 23;  
};  
console.log(typeof g()+'\n');  
console.log(typeof g+'\n');  
console.log(typeof f+'\n');

**Answer:**  
Error  
undefined  
function  
**Reason:** This is a named function expression. 'g' is the function name. The important part is this name can be used by the code inside the function(g()) to refer to the function itself, but the code outside the function cannot see it at all.

***

**6. What will be the output of the following code snippets:**

(function f(f) {  
&nbsp;&nbsp;return typeof f();  
})(function () {  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return 1;  
&nbsp;&nbsp;&nbsp;});

A. "number"  
B. "undefined"  
C. "function"  
D. Error

**Answer:** A

***

**7. What will be the output of the following code snippets:**

var f = (function f() {  
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return "1";  
  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; }, function g() {  
    &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; return 2;  
    &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; })();  
typeof f;  

A. "string"  
B. "number"  
C. "function"  
D. "undefined"

**Answer:** B  
**Reason:** immediate function. f === 2.

***

**8. What will be the output of the following code snippets:**

var x = 1;  
if (function f() {}) {  
  x += typeof f;  
}  
console.log(x);

A. 1  
B. "1function"  
C. "1undefined"  
D. NaN

**Answer:** C  
**Reason:** This is exactly like:
var x = 1;  
if (g=function f(){}) {  
  &nbsp; x += typeof f;  
}  
console.log(x);

***

**9. What will be the output of the following code snippets:**

var x = [typeof x, typeof y][1];
typeof typeof x;

A. "number"  
B. "string"  
C. "undefined"  
D. "object"

**Answer:** B  
**Reason:** Actually, you don't really have to figure out what x really is. No matter what it is, typeof x must be a string indicating what x type is. It is either 'undefined' ,'string', 'object' or 'number', typeof typeof x must be string then.

***

**10. What will be the output of the following code snippets:**

function f() {
  return f;
}
console.log(new f() instanceof f);

A. true  
B. false

**Answer:** B  
**Reason:** Simply remember in javascript, everything is a singleton.

***

**11. What is 2+true?

**Answer:** 3  
**Reason:** The plus operator between a number and a boolean or two boolean will convert boolean to number. Hence, true converts to 1 and you get result of 2+1

***

**12. What is '6'+9?**

**Answer:** 3  
**Reason:** 69. If one of the operands of the plus (+) operator is string it will convert other number or boolean to string and perform a concatenation. For the same reason, "2"+true will return "2true"

***

**13. What is the value of 4+3+2+"1"?**

**Answer:** 91  
**Reason:** The addition starts from the left, 4+3 results 7 and 7+2 is 9. So far, the plus operator is performing addition as both the operands are number. After that 9 + "1" where one of the operands is string and plus operator will perform concatenation.

***

**14. What is the value of "1"+2+4?**

**Answer:** "124"  
**Reason:** For this one "1" + 2 will produce "12" and "12"+4 will generates "124".

***

**15. What will be logged?**  
for(var i = 0; i < 10; i++) {
&nbsp; setTimeout(function() {  
  &nbsp; &nbsp; console.log(i);  
  &nbsp; }, 10);  
}

**Answer:** The above will not output the numbers 0 through 9, but will simply print the number 10 ten times.  
**Reason:** The console log is inside the anonymous function of setTimeout and setTimeout is executed when current call stack is over. So, the loop finishes and before setTimeout get the chance to execute. However, anonymous functions keep a reference to i by creating a closure. Since, the loop is already finished, the value i has been set to 10. When setTimeout use the value of i by reference, it gets the value of i as 10. Hence, you see 10 ten times.

***

**16. What will be logged?**  
var str = "hello hello world";  
console.log(str.replace("hello","hi"));

**Answer:** hi hello world  
**Reason:** By default, only the first occurance is replaced by replace(). solution is **console.log(str.replace(/hello/g,"hi"));** here 'g' stands for global. Similarly 'i' for ignore case and 'm' for match over multiple lines. Refer [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp) for more info on Regular Epressions.

***

**17. What will be logged?**  
var a = {  
&nbsp; speed: 160,  
&nbsp; name: "Hyundai",  
&nbsp; start: function(){  
  &nbsp; &nbsp; return this.speed;
  &nbsp; }  
}  
console.log(JSON.stringify(a));  
console.log(a.start());

**Answer:** {"speed":160,"name":"Hyundai"}  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp; &nbsp; 160

***

**18. What will be logged?**

var b = function(){  
  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; var self = this;  
  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; this.speed = 160;  

  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; this.start = function(){  
    &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; start2();  
    &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; return this.speed;  
    &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; };

  var start2 = function(){  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; console.log("hello world!");  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; return "test";  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; };

  return this;  
  }();
&nbsp; at is called by
  console.log(b.start());  

  **Answer:** hello world!  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;160  
**Note:** This illustrates the use of anonymous/unnamed class defination. start2 is a private of and hence cannot be accessed outside the class definition.

"this" keyword exposes public members of a class. It is context specific, i.e. it cannot be assigned a value and that it changes as per the context. Best practice is to store the main parent contet in some variable like 'self'.

Public functions retains the context, i.e. this.start() will not change the context for this, whereas var start2 = function(){..} will create a new contet.

***

**19. What will be logged?**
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

***

**Sources:**

(MSDN)[http://msdn.microsoft.com/en-us/library/ie/67defydd(v=vs.94).aspx]  
(Blog)[http://hengrui-li.blogspot.in/search/label/javascript]
(JS)[http://www.thatjsdude.com/interview/js2.html#this]
