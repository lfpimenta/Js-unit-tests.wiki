Basic blocks are:
- **describe**: this groups a set of tests
- **it**: testcase

Example:

    describe("Weekday - getWeekDay", function () {
        "use strict";
        it("Should return correct day for monday");
    }); 

Please not that the form of each is:

    describe(<somSstuffString>, function () {
        it(<someStuffString>, function () {
           <someCodeExpressions>
        });
    });