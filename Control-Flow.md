###Making Decisions

In a programming paradigm, we control the flow of an application by asking the runtime to make decisions based on whether a condition is `true` or `false`.  These _switches_ in logic, similar to switches on a train track, are sometimes called _control flow_ or _conditional statements_.

Essentially, we ask the interpreter to evaluate an expression that boils down to a <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean" target="_blank">Boolean value</a>, true or false.  These expressions can be complex, too.  The path of execution, that is, what portion of code is executed, can be decided based on the result of the evaluation.

In JavaScript, we have certain control-flow constructs that help us do just this: control what code is executed and what is code skipped.  They are combinations of `if` and `else` statements, `while` and `do-while` statements, as well as `switch` statements:

**Table of Contents**

- [Code & Quiz](#code-and-quiz)
- [Making Decisions](#making-decisions)
- [Comparison Operators](#comparison-operators)
  - [Comparing Equality](#comparing-equality)
  - [Comparing Relation](#comparing-relation)
  - [Logical Operators](#logical-operators)
- [The if Statement](#the-if-statement)
  - [Syntax](#syntax)
- [The if ...else Statement](#the-if-else-statement)
  - [Syntax](#syntax-1)
- [The if ...else-if Statement](#the-if-else-if-statement)
  - [Syntax](#syntax-2)
- [The if ...else-if ...else Statement](#the-if-else-if-else-statement)
  - [Syntax](#syntax-3)
- [The switch Statement](#the-switch-statement)
  - [Syntax](#syntax-4)
- [The while Statement](#the-while-statement)
  - [Syntax](#syntax-5)
- [The do-while Statement](#the-do-while-statement)
  - [Syntax](#syntax-6)

### Code and Quiz

<a href="https://github.com/OperationSpark/conditional-statements/blob/master/README.md" target="_blank"><img src="https://raw.githubusercontent.com/OperationSpark/javascript-wiki/master/images/btn-code.png" alt="Code a little"></a>

<a href="https://docs.google.com/forms/d/1JUGZEjt5AvTTmNXJcmZoL4kJUPrfy7bnjPRBOz9U_so/viewform" target="_blank"><img src="https://raw.githubusercontent.com/OperationSpark/javascript-wiki/master/images/btn-quiz.png" alt="Take the quiz"></a>

### Comparison Operators

The real magic of conditional statements is possible because of comparison operators.  Comparison operators give us the ability to compare values against each other.  A comparison operation returns one of two values: `true` or `false`, and from this outcome, we can make decisions about what code we want to execute, and what code we want to skip.

#### Comparing Equality

While the single equal character of `=` is an _assignment_ operator, assigning the value on the right to the identifier (variable or constant or let) on the left, the double and triple equal character of `==` or `===` are _comparison_ operators, checking equivalance between to values.

````javascript
console.log(1 === 1); // prints true
````

Here, we're strictly comparing two numbers, `1` and `1`, which are strictly equal, so their comparison returns `true`.

The difference between a double equal comparison and triple equal is that the latter _strictly_ compares two values, including the datatype of the values.  Non-strict comparison of the string `"1"` and the number `1` will return true; strict comparison of these two values will return false:

````javascript
console.log("1" == 1);   // non-strict equality comparison using ==, prints true
console.log("1" === 1);  // strict equality comparison using ===, prints false
````

Because of this, you should probably use strict comparison unless there's good reason not to do so.

To compare inequality, we use `!=` and strictly, `!==`:

````javascript
console.log("1" != 1);   // non-strict inequality comparison using !=, prints false
console.log("1" !== 1);  // strict inequality comparison using !==, prints true
````

Above, the string value of "1" is non-strictly equal to the number 1, so the comparison of `"1" != 1` returns false.  But the strict comparison of `"1" !== 1` returns true, because the type String and Number cannot be equal.

#### Comparing Relation

We can also compare values on the level of relationship, for instance, is one value _greater than_ another, or is a value _greater than or equal to_ another.  Here's some examples:

````javascript
console.log(1 < 2);  // less than, prints true
console.log(1 > 2);  // greater than, prints false
console.log(1 <= 2); // less than or equal to, prints true
console.log(1 >= 2); // greater than or equal to, prints true

console.log(2 >= 2); // greater than or equal to, prints true
````

#### Logical Operators

<a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Logical_Operators" target="_blank">Logical operators</a> give us the ability to chain together comparisons by using the _and_ (&&) and the _or_ (||) operators.

````javascript
console.log(1 === 1 && 1 < 2);   // prints true
console.log(1 > 2 || 3 === 3);   // prints true
````

Using the && operator, we ask if `1` is strictly equal to `1` _and_ if `1` is less-than `2`: given that both statement are true, the expression evaluates to `true`.  Next, using the || operator, we ask if `1` is greater-than `2` _or_ `3` is strictly equal to `3`.


There are many types of comparison operators, and you'll get to use them all in your programming.  <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Comparison_Operators" target="_blank">Check out this detailed discussion for more information</a>.  An understanding of comparison operators will help you make decisions in your applications, as they are the mechanism powering conditional statements.

Alright, on to the types and syntax of conditional statements...

### The if Statement

You want to do something _if_ and _only if_ something is true.  The if statement is your tool!

####Syntax

The syntax of the `if` statement consists of the _keyword_ `if` followed by parenthesis that contain an expression, followed by a code block that will execute if the expression evaluates to `true` or `false`, somelike like `if (score > highScore) { // code block }` 

````javascript
var isTrue = true;

if (isTrue) {
    // do something ... //
}
````
Above, the Boolean `isTrue` was set to true, and thus evaluates to `true` in the conditional statement, so the code block will execute.

### The if ...else Statement

You want to do something _if_ and _only if_ something is true, _or else_, you want to do something else.  In short, do this or do that!

####Syntax

The `if ...else` builds on the `if` statement to include a code block marked by the keyword `else`.  The `else` code block will execute if the conditional check of the `if` statement returns false:

````javascript
var highScore = 20;
var score = 10;

if (score > highScore) {
    console.log('You set a new high score %d', score);
    highScore = score;
} else {
    console.log('Your score of %d did not beat the high score of %d.', score, highScore);
}
````

In the above example, value of `score` is less than the value of `highScore`, so the code block of the `else` statement is executed, and we print 'Your score of 10 did not beat the high score of 20.'.  If the first conditional statement equates to false, by default, the `else` block will execute.

### The if ...else-if Statement

You want to do something _if_ and _only if_ something is true, _or_, _if_ and _only if_ something _else_ is true!

####Syntax

`if ...else-if` allows us to chain together as many conditional statements as we need.  Following the first if statement, we append the keywords `else if`, followed by another comparison in parenthesis, followed by a code block to be executed if the `else if` comparison returns `true`:

````javascript
var grade = 'a';

if (grade === 'a') {
    console.log('Wow, well done, you scored an %s!', grade);
} else if (grade === 'b') {
    console.log('Pretty good, you scored a %s.  Review and try again!', grade);
}
````

Above, we're asking if grade is strictly equal to a, and if not, we then ask, using another comparison, if the grade is strictly equal to b.  We could keep going with `...else-if` statements, checking the value of lesser grades.

### The if ...else-if ...else Statement

You want to do something _if_ and _only if_ something is true, _or_, _if_ and _only if_ something _else_ is true, _or_, if none of the above are true, do some default action.

####Syntax

We simply add a trailing `else` block to our `if ...else-if` statement:

````javascript
var grade = 'c';

if (grade === 'a') {
    console.log('Wow, well done, you scored an %s!', grade);
} else if (grade === 'b') {
    console.log('Pretty good, you scored a %s.  Review and try again!', grade);
} else {
    console.log('You score a %s! You can do much better!  Please review and try again!', grade);
}
````

Here, we provide a default in the final `else` statement for grades other than a or b.

### The switch Statement

The `switch` statement is essentially the same logic as the `if ...else-if ...else` statement, only perhaps more legible.

####Syntax

The `switch` statement is defined using the `switch` keyword.  The `switch` takes a value to _switch-on_, specified within parentheses, and then we define which cases we want to handle, with an optional default case.  The default case will be executed if no other cases are matched against the switch value.  Each case  block expects a `break` keyword to signify when the case code is to stop executing.  Failing to provide the `break` statement will cause subsequent cases to fire and unexpected results to occur, so make sure you include your breaks:

````javascript
var input = 1;
switch (input) {
    case 1:
        console.log('The input was 1');
        break;
    case 2:
        console.log('The input was 2');
        break;
    default:
        console.log('The input was unexpected');
        break;
}
````

<ul>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/if...else" target="_blank">More on the if, else, and else-if statements</a></li>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/switch" target="_blank">More on the switch statement</a></li>
</ul>

&copy; 2014-2015 Operation Spark
