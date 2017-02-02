Welcome to the Js-unit-tests wiki!

# Mocha 

The BDD style interface provides many global functions like:
- **describe**()
- **it**()
- before()
- after()
- beforeEach()
- afterEach() 

And they just provide a way to keep tests easier to read and organized. 

Each test must have [**basic blocks**](Mocha-Basic-Blocks) and could have the other blocks. The main blocks are:

1. [Basic Blocks](Mocha-Basic-Blocks)
2. [Non Basic Blocks](Mocha-Non-Basic-Blocks)

# <a name="chai"></a>Chai - assert

«Chai is a BDD / TDD assertion library for node and the browser that can be delightfully paired with any javascript testing framework»

We will use only the assert part of this library because it is more similar to phpUnit asserts ;)

In order to use that import it like this:

    var assert = require('chai').assert;
    var foo = 'bar';
    assert.equal(foo, 'bar', 'foo equal `bar`');

Documentation on [chai site](http://chaijs.com/guide/styles/#assert)
