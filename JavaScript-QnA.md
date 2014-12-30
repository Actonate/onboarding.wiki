**1. What will be the output of the following code:**

**var bestAge = null;**  
**var muchTooOld = 3 * bestAge;**  
**console.log(muchTooOld);**

A: 0  
R: The null value behaves like the number 0, while undefined behaves like the special value NaN (Not a Number). If you compare a null value and an undefined value, they are equal. When you want to declare a variable and initialize it, but do not want to give it any particular value, assign it the value null.


***

**2. What will be the output of the following code:**

**var currentCount;**  
**var finalCount = 1 * currentCount;**  
**console.log(finalCount);**

A: NaN  
R: If you declare a variable without assigning a value to it, it has the value undefined. finalCount has the value NaN because currentCount is undefined.

***

**3. What will be the output of the following code:**

**var x = 2000;**  
**var y = "Hello";**  
**x = x + y;**  
**console.log(x);**

A: 2000Hello  
R: In JavaScript, you can perform operations on values of different types without causing an exception. The JavaScript interpreter implicitly converts, or coerces, one of the data types to that of the other, then performs the operation. The rules for coercion are the following:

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

A:  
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

**Sources:**

(MSDN)[http://msdn.microsoft.com/en-us/library/ie/67defydd(v=vs.94).aspx]