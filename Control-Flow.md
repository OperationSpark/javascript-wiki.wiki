In a programming paradigm, we control the flow of an application by asking the runtime to make decisions based on whether a condition is true or false.

Essentially, we ask the interpreter to evaluate an expression that boils down to a Boolean value, true or false.  And these expressions can be complex, too.  The path of execution, that is, what portion of code is executed, can be decided based on the result of the evaluation.  We have certain control-flow constructs in JavaScript that help us do just this, and they are combinations of `if` and `else` statements, as well as `switch` statements:

```javascript
var isTrue = true;
var name = 'John';

// if - statement : do only if true //
if (isTrue) {
    // do something ... //
}

// if-else statement : do if true, otherwise do that //
if (isTrue) {
    // do something ... //
} else {
    // else do this if isTrue === false //
}

// if-else-if statement : do if true, or do if //
if (name === 'John') {
    console.log('John such a great name!');
} else if (name === 'Danielle') {
    // else do this if isTrue === false //
    console.log('Danielle is such a great name!');
}

// if-else-if-else statement : do if true, or do if, or do default//
if (name === 'John') {
    // if the given name is John, do this: //
    console.log('John is such a great name!');
} else if (name === 'Danielle') {
    // if the given name is Danielle, do this: //
    console.log('Danielle is such a great name!');
} else {
    // do this as a default //
    console.log('The name %s is pretty cool, but you may wanna consider changing it! JK, it\'s pretty cool!', name);
}

// switch //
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
```

<a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/switch" target="_blank">More on the if, else, and else-if statements</a>
<a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/switch" target="_blank">More on the switch statement</a>
