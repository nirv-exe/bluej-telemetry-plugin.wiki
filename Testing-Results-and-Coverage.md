# (1) Testing Frameworks and Tools
The project uses the following testing tools:

* JUnit 5: Provides the framework for writing and executing automated unit tests. The tests use annotations such as @Test and assertions to verify expected behaviour.
* Mockito: Allows dependencies to be mocked so that individual components can be tested without requiring the full BlueJ environment.
* Maven Surefire Plugin: Executes the project's tests as part of the Maven build.
* JaCoCo: Generates a code coverage report to help evaluate how much of the application's code is exercised by the tests.

These dependencies and plugins are configured in the project's pom.xml file.

# (2) Test Suite Organisation
The test suite is organised into 12 classes, each focusing on a particular component or area of functionality.

Further detail can be found [here](https://github.com/nirv-exe/bluej-telemetry-plugin/wiki/Testing).

# (3) Testing by Functionality
## Telemetry Event and Listener Testing
The event and listener tests verify that telemetry information is correctly created and recorded when different BlueJ activities occur.

For example:

* CompilationEventTest checks the creation of successful and failed compilation events.
* CompilationListenerTest verifies that compilation outcomes are recorded correctly and that automatic compilations are ignored.
* ExecutionListenerTest checks how successful, crashed, and terminated method invocations are handled.
* ProjectLifecycleListenerTest verifies that project and class lifecycle changes are detected.
* ClassDataListenerTest checks that class modifications are recorded appropriately.

These tests help ensure that the plugin correctly responds to the events it is designed to monitor.

## Editor Activity Testing
The editor-related tests evaluate the plugin's ability to monitor interactions with the BlueJ editor.

EditorDocumentListenerTest checks whether inserted, deleted, and replaced text is recorded correctly.

EditorActivityTrackerTest verifies calculations and behaviour related to:

* Number of edits recorded.
* Average time between edits.
* Idle time.
* Edit frequency.
* Editing duration.
* Handling of null and out-of-order timestamps.

EditorRegistrationListenerTest also verifies that editors are registered correctly, duplicate registrations are prevented, and listeners are removed when packages close.

Together, these tests help ensure that editor activity is tracked consistently and that the resulting telemetry information is reliable.

## Storage and Report Generation Testing

The storage and reporting tests verify that collected telemetry can be managed and exported correctly.

TelemetryStorageTest checks that events can be added to storage and retrieved while clearing the stored collection.

TelemetryReportAggregatorTest verifies the calculation of compilation statistics and compilation intervals.

TelemetryExporterTest checks several important reporting operations, including:

* Successful generation of JSON files.
* Successful generation of PDF files.
* Triggering exporters through ExportPackageListener.
* Clearing storage after successful exports.
* Retaining stored events when an export fails.
* Including compilation error information in JSON and PDF reports.
* Keeping PDF reports within the two-page limit.
* Including class creation timelines and compilation intervals.

These tests help verify that the collected telemetry is processed and presented correctly in the generated reports.

# (4) Running the Test Suite
The project uses Maven to compile the application, execute the tests, and generate the code coverage report.

To run the complete test suite:

* Open a terminal in the bluej-telemetry-plugin project directory.
* Ensure that Maven and the required Java version are installed.
* Execute the following command:
`mvn clean verify`

This command cleans the previous build, compiles the project, executes the tests, and runs the verification phase.

The results can be examined in the following locations: (Output - Location)

* Test execution reports - target/surefire-reports/
* JaCoCo coverage report - target/site/jacoco/index.html
* Compiled application files - target/

The JaCoCo HTML report can be opened in a web browser to inspect coverage information for individual classes, methods, and lines of code.

# 5. Code Coverage and Evaluation
Code coverage provides an indication of how much of the application's source code is exercised during testing.

The project uses JaCoCo to generate coverage reports as part of the Maven verify phase. The project rubric specifies a target of at least 75% code coverage for the highest testing standard.

The generated JaCoCo report should therefore be examined to determine whether this target has been achieved.

Coverage results should be included here once the test suite has been executed. The report can be used to identify:

* Overall instruction and branch coverage.
* Classes and methods with high test coverage.
* Areas of the application that are not adequately exercised by the existing tests.

A high coverage percentage does not necessarily guarantee that every possible behaviour is correct, but it provides useful evidence of how thoroughly the application has been tested.

# (6) Screenshots
## Maven Test Execution
<img width="1484" alt="image" src="https://github.com/user-attachments/assets/7beb3053-03e2-43b7-8ff5-5428193a616f" />
<img width="1482" alt="image" src="https://github.com/user-attachments/assets/f3c12ab5-e68c-4fa0-95c7-5d90796506f5" />

## JaCoCo Coverage Report
<img width="1534" alt="image" src="https://github.com/user-attachments/assets/a92f52ab-38f7-412d-8236-a9654f4b4b7d" />
<img width="1534" alt="image" src="https://github.com/user-attachments/assets/6744a108-e1cd-47ca-a187-3413e0755bb5" />
<img width="1534" alt="image" src="https://github.com/user-attachments/assets/b418bfac-2734-45a1-8118-34943a202fd8" />
<img width="1534" alt="image" src="https://github.com/user-attachments/assets/34672499-f0a5-49d4-bc57-c6ad23dde174" />
<img width="1534" alt="image" src="https://github.com/user-attachments/assets/cc62a97a-5079-4415-b60f-1757bf107874" />
<img width="1534" alt="image" src="https://github.com/user-attachments/assets/0e9a08ac-8fc8-47ea-8493-75e708d2450b" />
<img width="1534" alt="image" src="https://github.com/user-attachments/assets/948d4ddc-8868-4f42-84fd-53f04c48cbd8" />
<img width="1534" alt="image" src="https://github.com/user-attachments/assets/4692939d-a5b6-4267-9fe5-dcf4436e9277" />
<img width="1534" alt="image" src="https://github.com/user-attachments/assets/96943917-5668-4ace-9230-d7c80cd49831" />
<img width="1534" alt="image" src="https://github.com/user-attachments/assets/06c30b66-fac7-4242-b67b-ce7cd890047c" />
<img width="1534" alt="image" src="https://github.com/user-attachments/assets/1cf7b035-5a23-4dde-9b7c-22708ab8590f" />
<img width="1534" alt="image" src="https://github.com/user-attachments/assets/d951cb7e-a21d-4e25-a0d7-26146af921eb" />
<img width="1534" alt="image" src="https://github.com/user-attachments/assets/0d2afab4-389e-42fe-8bf5-3c7c9323bb9f" />
<img width="1534" alt="image" src="https://github.com/user-attachments/assets/be79aa9d-f436-4543-a42a-0950df9eb5eb" />



