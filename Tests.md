This page documents the functionality of each test class within our BlueJ extension project.

**(1) ClassDataListenerTest:**
Tests the functionality of the ClassDataListener class. It verifies that class modifications are correctly detected and recorded as telemetry events. It also ensures that compiled classes are not incorrectly recorded as modifications.

Methods:
* setUp(): Creates a new telemetry storage instance and initializes the class data listener before each test.
* testClassModifiedDetected(): Verifies that an uncompiled class modification is detected and recorded as a class modification event with the correct class name and description.
* testCompiledClassIsNotRecordedAsModified(): Verifies that a compiled class is not incorrectly recorded as a modification event.

**(2) CompilationEventTest:**
Tests the creation and functionality of successful and failed compilation events. It verifies that compilation status, error codes, error messages, affected line numbers, event types, and timestamps are correctly stored.

Methods:
* testSuccessfulCompilation(): Verifies that a successful compilation event contains the correct success status, default error information, event type, and timestamp.
* testFailedCompilation(): Verifies that a failed compilation event correctly stores its error code, error message, affected line number, and failure status.

**(3) CompilationListenerTest:**
Tests the functionality of the CompilationListener class. It verifies that successful compilations, compilation errors, and failed compilation attempts are correctly recorded. It also ensures that automatic compilations are ignored.

Methods:
* setUp(): Creates a new telemetry storage instance and initializes the compilation listener before each test.
* testCompileSucceeded(): Verifies that a user-initiated successful compilation is recorded with the correct success status and default affected line number.
* testCompileError(): Verifies that an individual compilation error is recorded with its error code, error message, and affected line number.
* testCompileFailed(): Verifies that a failed compilation attempt is recorded using the appropriate failure error code.
* testAutomaticCompilationIsIgnored(): Verifies that automatically initiated compilations do not generate telemetry events, including successful, failed, and error callbacks.

**(4) EditorActivityTrackerTest:**
Tests the functionality of the EditorActivityTracker class. It verifies that editing activity is correctly recorded and that metrics such as edit count, average edit interval, idle time, editing duration, and edit frequency are calculated correctly. It also tests input validation, including null events and incorrectly ordered timestamps.

Methods:
* shouldStartWithZeroEdits(): Verifies that a newly initialized editor activity tracker contains no recorded editing events.
* shouldCountRecordedEdits(): Verifies that the tracker correctly counts all recorded editing events.
* shouldCalculateAverageEditInterval(): Verifies that the average time between consecutive editing events is calculated correctly.
* shouldCalculateIdleTime(): Verifies that time gaps exceeding the 30-second idle threshold are included in the total idle time.
* shouldCalculateEditFrequency(): Verifies that the average number of editing events per minute is calculated correctly.
* shouldRejectNullEvent(): Verifies that attempting to record a null editing event results in an IllegalArgumentException.
* shouldRejectNullTimestamp(): Verifies that attempting to record an event with a null timestamp results in an IllegalArgumentException.
* shouldRejectOutOfOrderTimestamps(): Verifies that the tracker rejects editing events with timestamps earlier than the previously recorded event.
* shouldCalculateEditingDuration(): Verifies that the total editing duration is correctly calculated using the timestamps of the first and last recorded edits.
* shouldReturnZeroDurationWithOneEdit(): Verifies that the editing duration is zero when only one editing event has been recorded.

**(5) EditorDocumentListenerTest:**
Tests the functionality of the EditorDocumentListener class. It verifies that inserted, deleted, and replaced text changes are correctly recorded as editor interactions. It also ensures that empty changes are ignored and the correct editing action is identified.

Methods:
* shouldRecordInsertedText(): Verifies that inserting text into the editor generates an insertion event and records it in telemetry storage and the activity tracker.
* shouldRecordDeletedText(): Verifies that deleting text generates a deletion event and records it correctly.
* shouldRecordReplacedText(): Verifies that replacing existing text generates a replacement event.
* shouldIgnoreEmptyChanges(): Verifies that changes involving no inserted or removed text are ignored and do not generate telemetry events.
* shouldRecordCorrectEditAction(): Verifies that the appropriate editing action is identified and recorded for the supplied text modification.

**(6) EditorInteractionEventTest:**
Tests the creation of editor interaction events. It verifies that the correct event type, editing action, and timestamp are assigned when an event is created.

Methods:
* shouldCreateEditorInteractionEvent(): Verifies that an editor interaction event is created with the correct event type, editing action, and timestamp.

**(7) EditorRegistrationListenerTest:**
Tests the functionality of the EditorRegistrationListener class. It verifies that document listeners are registered when packages are opened, duplicate registrations are prevented, and separate editors receive their own activity trackers. It also checks that null editors are ignored and registered listeners are removed when packages close.

Methods:
* setUp(): Initializes the telemetry storage, editor registration listener, and mocked BlueJ package and editor objects before each test.
* testEditorRegisteredWhenPackageOpened(): Verifies that opening a package causes available Java editors to be registered for document change tracking.
* testEditorNotRegisteredTwice(): Verifies that an editor that has already been registered does not receive duplicate document listeners.
* testNullEditorIsIgnored(): Verifies that classes without an available Java editor are safely ignored during editor registration.
* testNoRegistrationAfterPackageClosing(): Verifies that editors are not registered after the active package has been closed.
* testDifferentEditorsHaveSeparateTrackers(): Verifies that separate Java editors receive their own individual editor activity trackers.
* testDifferentProxiesDoNotRegisterSameEditorTwice(): Verifies that multiple references to the same underlying editor do not result in duplicate listener registrations.
* testEditorListenersRemovedWhenPackageCloses(): Verifies that document listeners are removed from registered editors and their tracking information is cleared when a package closes.

**(8) ExecutionListenerTest:**
Tests the functionality of the ExecutionListener class. It verifies that successful, crashed, and terminated method executions are correctly recorded. It also checks that exceptions are handled appropriately when method information is unavailable.

Methods:
* setUp(): Creates a new telemetry storage instance and initializes the execution listener before each test.
* testSuccessfulInvocationIsStored(): Verifies that a normally completed method invocation is recorded as a successful execution event.
* testCrashedInvocationIsStored(): Verifies that an invocation ending due to an exception is recorded as a failed execution event with the appropriate exception information.
* testTerminatedInvocationIsNotSuccessful(): Verifies that an invocation that does not finish normally is recorded as a failed execution rather than a successful one.
* testExceptionWithUnknownMethod(): Verifies that an exception occurring when method information is unavailable is handled correctly and still produces a telemetry event.

**(9) ProjectLifecycleListenerTest:**
Tests the functionality of the ProjectLifecycleListener class. It verifies that project opening and closing events are handled correctly and that newly created and deleted classes are detected and recorded as lifecycle events.

Methods:
* setUp(): Creates a new telemetry storage instance and initializes the project lifecycle listener before each test.
* testPackageOpened(): Verifies that opening a package correctly identifies the active package and initializes the list of known classes.
* testNewClassDetected(): Verifies that a newly added class is detected and recorded as a class creation lifecycle event.
* testDeletedClassDetected(): Verifies that a removed class is detected and recorded as a class deletion lifecycle event.
* testPackageClosed(): Verifies that closing a package performs a final class change check and clears the listener's tracked package information.

**(10) TelemetryExporterTest:**
Tests the functionality of the telemetry export components. It verifies that JSON and PDF reports are generated correctly, that exported reports contain the expected information, and that the PDF report respects its page limit. It also checks that telemetry storage is cleared after successful exports but retained when an export fails.

Methods:
* setReportFiles(List<TelemetryEvent> events): Configures the expected JSON and PDF report file locations based on the supplied telemetry events and test project name.
* tearDown(): Cleans up generated report files after each test to prevent leftover files from affecting subsequent tests.
* testJsonExporterCreatesValidFile(): Verifies that the JSON exporter successfully generates a JSON report containing the expected project and telemetry information.
* testPdfExporterCreatesValidFile(): Verifies that the PDF exporter successfully generates a non-empty PDF report.
* testExportPackageListenerTriggersExportersAndClearsStorage(): Verifies that closing a package triggers the configured exporters and clears telemetry storage after successful exports.
* testFailedExportDoesNotClearStorage(): Verifies that telemetry events remain in storage when an exporter fails, preventing collected data from being lost.
* testCompilationErrorJsonFields(): Verifies that compilation error information, including the error code, error message, affected line number, and success status, is correctly included in the generated JSON report.
* testPdfContainsErrorBreakdown(): Verifies that the generated PDF report contains a compilation error breakdown with the correct error codes and occurrence counts.
* testPdfDoesNotExceedTwoPages(): Verifies that the generated PDF report contains exactly two pages, even when a large number of telemetry events are supplied.
* testPdfContainsClassCreationTimeline(): Verifies that the PDF report contains a class creation timeline displaying the appropriate class creation events.
* testJsonContainsCompilationIntervals(): Verifies that the generated JSON report includes compilation intervals and correctly records the interval between compilation attempts.

**(11) TelemetryReportAggregatorTest:**
Tests the functionality of the TelemetryReportAggregator class. It verifies that compilation statistics, including total compilations, successful compilations, compilation errors, and success rates, are calculated correctly. It also checks that intervals between compilation attempts are calculated correctly.

Methods:
* shouldCalculateCompilationStatistics(): Verifies that compilation statistics, including total attempts, successful compilations, individual compilation errors, and compilation success rate, are calculated correctly.
* shouldCalculateCompilationIntervals(): Verifies that the time interval between consecutive compilation attempts is calculated and included in the report statistics.

**(12) TelemetryStorageTest:**
Tests the functionality of the TelemetryStorage class. It verifies that telemetry events can be added, retrieved, and cleared correctly. It also checks that retrieving and clearing events leaves the storage empty.

Methods:
* setUp(): Creates a new telemetry storage instance before each test.
* testAddAndClearEvents(): Verifies that telemetry events can be added to storage and retrieved correctly, and that retrieving events using getEventAndClear() empties the storage collection.