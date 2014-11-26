### Logging in JavaScript and Node.js with console.log()

We’ll use node’s <a href="http://nodejs.org/api/stdio.html" target="_blank">console object</a> a lot to print output to the command-line, it looks like this:

```javascript
#!/usr/bin/env node

console.log("Welcome to our awesome node app!"); // prints: Welcome to our awesome node app!
```

If you ran this in the node <a href="http://nodejs.org/api/repl.html" target="_blank">REPL</a> or in an app you’ll see printed to the command line, “Welcome to our awesome node app!”.  `console.log()` is also available for JavaScript run in a browser, and when invoked, will print textual statements to the browser's debug-console.

When we use `console.log()`, we are actually executing a [function](https://github.com/OperationSpark/javascript-wiki/wiki/Functions) called `log` on the `console` object.  Whenever you see a function name followed by parenthesis, like, `someFunctionName()`, we are actually invoking or calling that function.  The log function takes an Object and will print some evaluated version of that Object.  In other words, what you log doesn't always have to be a String (text), it could be any type of Object.  The log function will try to run a `toString()` function on that Object to generate a _printable_ version of that Object.

Printing stuff allows us not only to give feedback to ourselves or users, but also comes in handy as a debugging tool while writing an app.  This process of printing values for debugging is called introspection.

<a href="https://github.com/OperationSpark/logging/blob/master/README.md" target="_blank"><img src="https://raw.githubusercontent.com/OperationSpark/javascript-wiki/master/images/btn-code.png" alt="Code a little"></a>

<a href="https://docs.google.com/forms/d/1r-giSxysqmMqO36c9_cSKVPCqRRurtTdF-UoYEouGFM/viewform?usp=send_form" target="_blank"><img src="https://raw.githubusercontent.com/OperationSpark/javascript-wiki/master/images/btn-quiz.png" alt="Take the quiz"></a>

&copy; 2014-2015 Operation Spark