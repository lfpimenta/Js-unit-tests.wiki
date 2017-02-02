## Non Basic Blocks (Hooks)

With its default "BDD"-style interface, Mocha provides the hooks before(), after(), beforeEach(), and afterEach(). These should be used to set up preconditions and clean up after your tests.

This is quite similar to Phpunit setup, teardown, setupBeforeClass and teardownAfterClass functions.

Take a look at this code illustration:

    describe('hooks', function() {

      before(function() {
        // runs before all tests in this block
      });

      after(function() {
        // runs after all tests in this block
      });

      beforeEach(function() {
        // runs before each test in this block
      });

      afterEach(function() {
        // runs after each test in this block
      });

      // test cases
    });