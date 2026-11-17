# 1. Testing Frameworks and Tools
The project uses the following testing tools:

* JUnit 5: Provides the framework for writing and executing automated unit tests. The tests use annotations such as @Test and assertions to verify expected behaviour.
* Mockito: Allows dependencies to be mocked so that individual components can be tested without requiring the full BlueJ environment.
* Maven Surefire Plugin: Executes the project's tests as part of the Maven build.
* JaCoCo: Generates a code coverage report to help evaluate how much of the application's code is exercised by the tests.

These dependencies and plugins are configured in the project's pom.xml file.

# 2. Test Suite Organisation
The test suite is organised into 12 classes, each focusing on a particular component or area of functionality.