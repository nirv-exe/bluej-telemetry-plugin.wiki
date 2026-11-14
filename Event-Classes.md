This page relates to project classes that are responsible for the recording of events that occur within BlueJ.

**(1) ClassModificationEvent:**
Represents a modification made to a class within the BlueJ project. It stores the name of the affected class and provides a description of the modification. This event is used to record changes to existing classes.

Methods:
* ClassModificationEvent(String className): Creates a class modification event using the name of the affected class.
* getName(): Returns the name of the class associated with the modification event.
* output(): Returns a textual description identifying the class that was modified.

**(2) CompilationEvent:**
Represents the outcome of a compilation attempt. It records whether compilation was successful and, when unsuccessful, stores the error code, error message, and affected line number. It provides factory methods for creating successful and failed compilation events.

Methods:
* CompilationEvent(boolean success, String errorCode, String errorMessage, int affectedLineNumber): Initializes a compilation event with its success status and associated error information. This constructor is private and is accessed through the factory methods.
* successfulCompilation(): Creates and returns a compilation event representing a successful compilation.
* failedCompilation(String errorCode, String errorMessage, int affectedLineNumber): Creates and returns a failed compilation event containing the supplied error information.
* isSuccess(): Returns whether the compilation was successful.
* getErrorCode(): Returns the error code associated with the compilation failure, if available.
* getErrorMessage(): Returns the error message associated with the compilation failure, if available.
* getAffectedLineNumber(): Returns the line number associated with the compilation error.
* output(): Returns a textual description of the compilation result, including error information when the compilation fails.
* isSuccessfulCompilation(): Indicates whether the event represents a successful compilation.
* isFailedCompilationAttempt(): Identifies failed compilation attempts using the COMPILE_ATTEMPT_FAILED error code.
* isCompilationError(): Identifies individual compilation errors that are not classified as general failed compilation attempts.
* getAdditionalDetails(): Returns a map containing the compilation status and available error information for export.

**(3) ExecutionEvent:**
Represents the outcome of executing a method within the BlueJ environment. It records whether execution was successful, any exception that occurred, and a summary of the console output. Factory methods are provided to create successful and failed execution events.

Methods:
* ExecutionEvent(boolean success, String exceptionThrown, String consoleOutput): Initializes an execution event with its success status, exception information, and console output. This constructor is private and is accessed through the factory methods.
* successfulExecution(String consoleOutput): Creates an execution event representing a successful method execution.
* failedExecution(String exceptionThrown, String consoleOutput): Creates an execution event representing a failed method execution, including the exception details and console output.
* getSuccess(): Returns whether the method execution completed successfully.
* getExceptionThrown(): Returns the exception information associated with a failed execution.
* getConsoleOutputSummary(): Returns the stored summary of the console output associated with the execution.
* output(): Returns a textual description of the execution result, including exception information when execution fails.

**(4) EditorInteractionEvent:**
Represents an editing action performed within a BlueJ code editor. It records the type of action performed, such as inserting, deleting, or replacing text. It provides a description of the recorded editor interaction.

Methods:
* EditorInteractionEvent(String action): Creates an editor interaction event with the specified editing action, such as inserting, deleting, or replacing text.
* getAction(): Returns the editing action associated with the event.
* output(): Returns a textual description identifying the editor action that occurred.

**(5) LifecycleEvent:**
Represents changes to the lifecycle of classes within a BlueJ project. It records whether a class was created or deleted, along with the affected class name. Factory methods are provided for creating class creation and deletion events.

Methods:
* LifecycleEvent(String action, String className): Initializes a lifecycle event with its action and associated class name. This constructor is private and is accessed through the factory methods.
* classCreated(String className): Creates a lifecycle event representing the creation of a class.
* classDeleted(String className): Creates a lifecycle event representing the deletion of a class.
* getAction(): Returns the lifecycle action associated with the event.
* getClassName(): Returns the name of the class affected by the lifecycle event.
* output(): Returns a textual description of the lifecycle action and the affected class.
* isClassCreation(): Indicates whether the lifecycle event represents the creation of a class.