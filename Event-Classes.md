This page relates to project classes that are responsible for the recording of events that occur within BlueJ.

1. ClassModificationEvent:
Represents a modification made to a class within the BlueJ project. It stores the name of the affected class and provides a description of the modification. This event is used to record changes to existing classes.

2. CompilationEvent:
Represents the outcome of a compilation attempt. It records whether compilation was successful and, when unsuccessful, stores the error code, error message, and affected line number. It provides factory methods for creating successful and failed compilation events.

3. ExecutionEvent:
Represents the outcome of executing a method within the BlueJ environment. It records whether execution was successful, any exception that occurred, and a summary of the console output. Factory methods are provided to create successful and failed execution events.

4. EditorInteractionEvent:
Represents an editing action performed within a BlueJ code editor. It records the type of action performed, such as inserting, deleting, or replacing text. It provides a description of the recorded editor interaction.

5. LifecycleEvent:
Represents changes to the lifecycle of classes within a BlueJ project. It records whether a class was created or deleted, along with the affected class name. Factory methods are provided for creating class creation and deletion events.