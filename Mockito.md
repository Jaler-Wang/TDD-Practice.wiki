### TDD means fast.
       we want to quickly code and run all the test quickly. But when out project have other internal or external dependencies and the dependencies run slowly or time-consuming, it will slowly down our test. No one want to write one code then waiting several minutes or hours to see the result. So we need Mocking both external and internal dependencies to help us solve these problems.
 
### mock can isolate all dependencies
we mock all the elements that the method we test dependencies, then we can concentrate on the code of this method.