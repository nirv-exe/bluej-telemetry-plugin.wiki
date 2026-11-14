This page documents the functionality of each test class within our BlueJ extension project.

1. ClassDataListenerTest:
Tests the functionality of the ClassDataListener class. It verifies that class modifications are correctly detected and recorded as telemetry events. It also ensures that compiled classes are not incorrectly recorded as modifications.

2. CompilationEventTest:
Tests the creation and functionality of successful and failed compilation events. It verifies that compilation status, error codes, error messages, affected line numbers, event types, and timestamps are correctly stored.

3. CompilationListenerTest:
Tests the functionality of the CompilationListener class. It verifies that successful compilations, compilation errors, and failed compilation attempts are correctly recorded. It also ensures that automatic compilations are ignored.

4. EditorActivityTrackerTest:
Tests the functionality of the EditorActivityTracker class. It verifies that editing activity is correctly recorded and that metrics such as edit count, average edit interval, idle time, editing duration, and edit frequency are calculated correctly. It also tests input validation, including null events and incorrectly ordered timestamps.

5. EditorDocumentListenerTest:
Tests the functionality of the EditorDocumentListener class. It verifies that inserted, deleted, and replaced text changes are correctly recorded as editor interactions. It also ensures that empty changes are ignored and the correct editing action is identified.

6. EditorInteractionEventTest:
Tests the creation of editor interaction events. It verifies that the correct event type, editing action, and timestamp are assigned when an event is created.

7. EditorRegistrationListenerTest:
Tests the functionality of the EditorRegistrationListener class. It verifies that document listeners are registered when packages are opened, duplicate registrations are prevented, and separate editors receive their own activity trackers. It also checks that null editors are ignored and registered listeners are removed when packages close.

8. ExecutionListenerTest:
Tests the functionality of the ExecutionListener class. It verifies that successful, crashed, and terminated method executions are correctly recorded. It also checks that exceptions are handled appropriately when method information is unavailable.

9. ProjectLifecycleListenerTest:
Tests the functionality of the ProjectLifecycleListener class. It verifies that project opening and closing events are handled correctly and that newly created and deleted classes are detected and recorded as lifecycle events.

10. TelemetryExporterTest:
Tests the functionality of the telemetry export components. It verifies that JSON and PDF reports are generated correctly, that exported reports contain the expected information, and that the PDF report respects its page limit. It also checks that telemetry storage is cleared after successful exports but retained when an export fails.

11. TelemetryReportAggregatorTest:
Tests the functionality of the TelemetryReportAggregator class. It verifies that compilation statistics, including total compilations, successful compilations, compilation errors, and success rates, are calculated correctly. It also checks that intervals between compilation attempts are calculated correctly.

12. TelemetryStorageTest:
Tests the functionality of the TelemetryStorage class. It verifies that telemetry events can be added, retrieved, and cleared correctly. It also checks that retrieving and clearing events leaves the storage empty.