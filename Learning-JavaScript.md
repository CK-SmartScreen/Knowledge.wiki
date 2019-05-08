# Chapter 2 Javascript in HTML

### JavaScript Element  ```<script>```
- No other content is load or displayed until All the code inside JavaScript element has been evaluated.
- JavaScript code should avoid using ```</script>```
- ```<script xxx />``` only accepted in XHTML

### Tag Placement
- Scripts in the <head> tag will be download, parsed, and interpreted before the page begins rendering(rendering begins when browser receives the opening <body> Tag).
- modern web applications put the script in body element after the page content.



### Deferred Scripts

`<script type=”text/javascript” defer src=”example1.js”></script>`

Scripts are run after all the page has been parsed.

indicate that a script won’t be changing the structure of the page as it executes.
As such, the script can be run safely after the entire page has been parsed.
The HTML5 specﬁcation indicates that scripts will be executed in the order in which they appear, so the ﬁrst deferred script executes before the second deferred script, and both will execute before the DOMContentLoaded event (see Chapter 13 for more information). In reality, though, deferred scripts don’t always execute in order or before the DOMContentLoaded event, so it’s best to include just one when possible.

### Asynchronous Scripts

`<script type=”text/javascript” async src=”example1.js”></script>`

Applies only to external scripts, browser load the page without waiting for downloading the external script files.

1. This indicates that the browser need not wait for the script to be downloaded and executed before continuing to load.
2. If more than one async tags exist, they are not guaranteed to execute in the order in which they are specified.
3. For the above reason, asynchronous scripts should not modify DOM as they are loading.
4. Ansynchronous scripts can not guaranteed the order of the execution.

### Changes in XHTML

- symbol (<) with its HTML entity (&lt;)
- use [CDATA] to indicates free-form text
- for not not XHTML-compliant
```
//<![CDATA[
//]]>
```
is used

### Inline code versus External files
- Easy to maintain
- Share the cached files
- Don't have XHTML problem and no need to use that comment hacks.

### DOCUMENT MODES

### THE <NOSCRIPT> ELEMENT
When the browser doesn't support scripting or its scripting support is turned off.
Content in the `<NOSCRIPT>` element will be rendered.

## Summary
1. All `<script>` elements are interpreted in the order in which they occur on the page.
2. For nondeferred scripts, the browser must complete interpretation of the code inside a `<script>` element before it can continue rendering the rest of the page.
3. You can defer a script’s execution until after the document has rendered by using the defer attribute. Deferred scripts always execute in the order in which they are speciﬁed.
4. You can indicate that a script need not wait for other scripts and also not block the document rendering by using the async attribute. Asynchronous scripts are not guaranteed to execute in the order in which they occur in the page.
5. By using the <noscript> element, you can specify that content is to be shown only if scripting support isn’t available on the browser.


# Chapter 3 Language Basics

### SYNTAX
Identifiers: variable, function, property, or function argument. should use camel case.

#### STATEMENTS
Code block begins with curly brace ({) and ends with (})

### DATA TYPE
lossely typed, meaning that a variable can hold any type of data
var local
no var global (not recommend)
define several variables in a single statement, separate each variable with a comma

- five primitive data type:
Undefined, Null, Boolean, Number, String
- Typeof Operator not a function so () can be ommited
typeof message
typeof(message)
- undefined type only have one value which is undefined.
```
var car;
var car = undefined;  
```
the two statements are the same
- undefined is a derivative of null so
`alert(null == undefined);  //true`
the operator convert its operands for comparison purposes
- Integer
1. octal
var octalNum = 070;
2. hexadecimal
var hexNum = 0x23FB;
- floating-point values
1. e-notation:
number (integer or ﬂoating-point) followed by an uppercase or lowercase letter E, followed by the power of 10 to multiply by.
Floating point values are accurate up to 17 decimal places but far less accurate in arithmetic computations than whole numbers.
- Nan
1. Operation involving NaN returnes NaN,
2. NaN is not equal to any value, including NaN
`isNaN()`
- Number Conversions ( from String to Numbers)  
**Three Method**
1. function: `Number()`
```
var num1 = Number(“Hello world!”);  //NaN
var num2 = Number(“”);              //0
var num3 = Number(“000011”);        //11
var num4 = Number(true);            //1
```
2. function: `parseInt()` (alternative to Number())
```
var num1 = parseInt(“1234blue”);  //1234
var num2 = parseInt(“”);          //NaN
var num3 = parseInt(“0xA”);       //10
var num4 = parseInt(22.5);        //22
var num5 = parseInt(“70”);        //70
var num6 = parseInt(“0xf”);       //15
```

3. function: `parseFloat("22.34.5") //22.34`

- String
1. method: length()
`var age = 11;  var ageLength = age.length()`

2. Convert strings into Numbers
    - `var age = 11;  var ageLength = age.toString()`
3. very useful function
if not sure that a value isn't null or undefined, use String() function

- Object Type
start out as nonspecific group of data and functionality.

- Operators
operators typically call the valueOf() and toString method to retrieve a value the can work with.

- Unary operators


### STATEMENTS
### FUNCTION
