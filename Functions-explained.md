## Function expression 
`const getRectArea = function(width, height) {`
  `return width * height;`
`};}`
<br/>
 * function name, which can be omitted in function expressions to create anonymous functions
* Function expressions in JavaScript are not hoisted, 
* If you want to refer to the current function inside the function body, you need to create a named function expression. This name is then local only to the function body (scope)
* The variable the function expression is assigned to will have a name property. The name doesn't change if it's assigned to a different variable. If function name is omitted, it will be the variable name (implicit name). If function name is present, it will be the function name (explicit name)

##  arrow function expression 
* Does not have its own bindings to this or super, and should not be used as methods.
* Does not have arguments, or new.target keywords.
* Not suitable for call, apply and bind methods, which generally rely on establishing a scope.
*Can not be used as constructors.
* Can not use yield, within its body.

## function declaration
`function calcRectArea(width, height) {`
  `return width * height;`
`}`

# Convert regular to arrow:
Traditional Function
`function (a){`
  `return a + 100;`
`}`

 Arrow Function Break Down
 1. Remove the word "function" and place arrow between the argument and opening body bracket
`(a) => {`
  `return a + 100;`
`}`

 2. Remove the body brackets and word "return" -- the return is implied.
`(a) => a + 100;`

 3. Remove the argument parentheses
`a => a + 100;`


## Questions
1. dfference between function expression and decalrartion
2. what is anonymuous function.