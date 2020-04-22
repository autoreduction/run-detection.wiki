### Git workflow
As this is a light weight project, we will keep the git workflow simple.
1. Create a feature branch which name includes the issue number and short description (e.g. `git checkout -b 123-add-docs`)
2. Complete your code changes for the feature on your local branch
3. Push your branch to github 
4. Create a pull request for your branch
5. Ask for a review and ensure your pull request passes continuous integration checks
6. Once the reviewer is satisfied the branch can be merged into master

### Coding Standards
* Where possible attempt to use Test Driven Development (TDD). 
* Stick to the PEP8 standards (this will be checked by pylint on the continuous integration builds)
* Readability is king! Whilst this project does have some efficiency constraints to consider readable, maintainable code is best. Try to consider this when writing long functions or naming variables (this includes code changes in the testing framework!).
* Document code as you go. Please add / update README files as you make changes. This is a small project so shouldn't be too difficult to keep up to date.
* When testing please use the following docstring style for each test case:
```
def name_of_test(...):
   """
   Test: The expected outcome of the test
   When: The scenario the test is being run in
   """
```
for examples of this look at the [MessageBrokerCleint Tests](https://github.com/ISISSoftwareServices/ISISFilePolling/blob/master/src/tests/test_message_broker.py)
