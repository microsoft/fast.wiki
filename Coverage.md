To ensure clarity around coverage, it's helpful to understand the differences between code coverage and test coverage.

## Code coverage
The quantitative measurement by number of lines covered by all test cases that also reports total number of lines in the code and lines executed.

* Function coverage
* Branch coverage
* Condition coverage
* Loop coverage
* Statement coverage
* Parameter value coverage

If all code functions include tests, functional coverage is said to be 100%. 

## Test coverage
The qualitative measurement based on effectiveness of testing determined by test cases written to cover complete  functional requirements.

* Unit testing
* Functional testing
* Performance testing
* Integration testing
* Acceptance testing

Unit tests are written at a granular level to check if a function performs as expected where as functional testing is written to ensure all requirements are met. 

## Code coverage vs Test coverage
It's much easier to setup and measure code coverage, but, test coverage will give a much more accurate picture of application functionality. Unfortunately, it's very difficult to measure.

Our philosophy is a blended approach where you can feel confident in the amount of testing that is taken place, but, with more quality meaning around code requirements and functionality.

## Methodology
We've chosen to use [Code Climate](https://docs.codeclimate.com/docs/getting-started-test-coverage) which integrates with GitHub and leverages the built in build system already running Jest to retrieve and publish information on code and test coverage as part of the continuous integration process. [Jest](https://facebook.github.io/jest/) now includes [Istanbul](https://github.com/gotwarlost/istanbul/tree/master/lib/report) by default, to capture and report on coverage.


## Resources
[Mock is a code smell](https://medium.com/javascript-scene/mocking-is-a-code-smell-944a70c90a6a)