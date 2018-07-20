# Welcome to the XunitWithNSubstitute wiki!

## Information about the Project

* Open Test explorer by navigating to _Tests > Windows > Test Explorer_.
* Build the project to see unit tests in test explorer.
* Refer _SimpleFunctions_ and _SimpleFunctionsTests_ classes first.
* _MainFunctionClass_ has _SomeFunctions_ class injected.
* Used **NSubstitute** to mock _SomeFunctions_ during object creation of _MainFunctionClass_ in unit tests.

## Information about test cases

* Each of the test cases have an _Arrange_ (optional), _Action_ and _Assert_ step following the AAA pattern.
* We mock the output of the dependent functions and test the function under consideration to see if it behaves normally for various scenarios of the dependent functions (Arrange step).
* Call the function to be tested after dependent functions are mocked (Action step).
* Check the results with expected and actual values (Assert step).
