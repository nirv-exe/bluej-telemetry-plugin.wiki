# (1) Observer Pattern
## Overview
The Observer pattern establishes a relationship in which one component receives notifications when certain events occur. This allows changes or activities to be monitored without requiring the observing component to continuously check for them.
## Implementation
The Observer pattern is demonstrated through the event-listener classes used throughout the plugin. These classes implement listener interfaces provided by BlueJ or Java, allowing them to receive notifications when specific events occur.

Examples include:
* CompilationListener – monitors compilation-related events.
* ExecutionListener – monitors method execution events.
* ClassDataListener – monitors class modification events.
* ProjectLifecycleListener – monitors project and class lifecycle changes.
* EditorDocumentListener – monitors changes within the editor document.

Each listener handles its respective notifications independently. When a relevant notification is received, the listener processes the information and creates or records the corresponding telemetry event.
## Relevant Code

### CompilationListener.java
The class declaration demonstrates the implementation of BlueJ's compilation-listener interface:

`public class CompilationListener implements CompileListener`

Its callback methods include:

* compileStarted()
* compileError()
* compileWarning()
* compileSucceeded()

These methods allow the plugin to respond to different compilation notifications.

### EditorDocumentListener.java
The class implements Java's DocumentListener interface:

`public class EditorDocumentListener implements DocumentListener`

It implements the following methods:

* insertUpdate(...)
* removeUpdate(...)
* changedUpdate(...)

These callbacks allow the plugin to detect changes made within the editor document.

### TelemetryStorage.java
Once the relevant event has been processed, it can be stored using:

`public void addEvent(TelemetryEvent event) {`
    `this.eventList.add(event);`
`}`

## Benefits
* Separates event monitoring from telemetry storage.
* Allows different types of events to be monitored independently.
* Reduces the need for unrelated components to directly monitor BlueJ events.
* Makes the plugin easier to maintain and extend by keeping event-handling functionality organised.

# (2) Strategy Pattern
## Overview
The Strategy pattern allows different implementations of an operation to be used through a common interface. This makes it possible to change or select how an operation is performed without requiring the component using it to understand the internal implementation of each strategy.
## Implementation
The Strategy pattern is implemented through the TelemetryExporter interface and its concrete implementations, JsonExporter and PdfExporter.
The TelemetryExporter interface defines a common export operation. Both exporter classes implement this interface but provide different approaches to generating output.

* JsonExporter generates telemetry reports in JSON format.
* PdfExporter generates telemetry reports in PDF format.

The ExportPackageListener uses the common exporter interface to invoke the configured export implementations without needing to depend directly on their individual implementations.
## Relevant Code
### TelemetryExporter.java
The interface establishes the common export operation:

`public interface TelemetryExporter {`
    `void export(...);`
`}`

### JsonExporter.java

The class implements the common interface:

`public class JsonExporter implements TelemetryExporter`

It provides the implementation responsible for generating JSON telemetry files.

### PdfExporter.java

Similarly, the PDF exporter implements the same interface:

`public class PdfExporter implements TelemetryExporter`

It provides the implementation responsible for generating PDF reports.

### ExportPackageListener.java

The listener uses the common interface when invoking the configured exporters:

`for (TelemetryExporter exporter : exporters) {`
    `exporter.export(...);`
`}`

This demonstrates that the listener can execute different export implementations through the same interface.
## Benefits

* Separates export functionality from the implementation of individual formats.
* Allows different export strategies to share a common interface.
* Reduces direct dependencies on concrete exporter classes.
* Makes the export functionality easier to maintain and extend.
* Allows additional export implementations to be introduced without changing the export listener's underlying invocation logic.

# (3) Adapter Pattern
## Overview
The Adapter pattern allows components with different interfaces or representations to work together by providing an intermediary that translates between them.
## Implementation
The Adapter pattern is demonstrated through the integration between BlueJ's event system and the plugin's internal telemetry event system.

BlueJ provides its own event classes and listener interfaces for notifications such as compilation, method execution, class modifications and package lifecycle changes. However, the plugin uses its own telemetry event classes to represent and store this information.

Listener classes such as CompilationListener, ExecutionListener, ClassDataListener and ProjectLifecycleListener act as an intermediary between these two systems.

They implement the appropriate BlueJ listener interfaces, receive framework-specific notifications, extract the relevant information and convert it into corresponding internal telemetry event objects.

For example, ExecutionListener implements InvocationFinishedListener and receives InvocationFinishedEvent notifications. It interprets the execution outcome, extracts relevant information such as the method name and available return value, and creates either a successful or unsuccessful ExecutionEvent. The resulting event is then stored using TelemetryStorage.

Similarly, CompilationListener converts BlueJ compilation notifications into CompilationEvent objects, while ClassDataListener converts class-related notifications into ClassModificationEvent objects.

This creates an adaptation layer between BlueJ's external event representation and the plugin's internal telemetry model, allowing the telemetry system to process events consistently without directly depending on BlueJ's event classes.
## Relevant Code
### ExecutionListener.java

The class implements BlueJ's execution-listener interface:

`public class ExecutionListener implements InvocationFinishedListener`

Its callback receives a BlueJ execution event:

`@Override`
`public void invocationFinished(InvocationFinishedEvent event) {`
    `// Existing execution-event handling`
`}`

Within this method, the listener interprets the execution outcome and creates the corresponding internal telemetry event:

`execEvent = ExecutionEvent.successfulExecution(...);`

The resulting event is then recorded:

`storage.addEvent(execEvent);`

This demonstrates the translation of BlueJ's execution notification into the plugin's internal telemetry representation.

### CompilationListener.java

The class implements BlueJ's compilation-listener interface:

`public class CompilationListener implements CompileListener`

Its compileError() callback receives a BlueJ CompileEvent, extracts information such as the error message and affected line number, and creates an internal CompilationEvent:

`CompilationEvent compEvent = CompilationEvent.failedCompilation(errorCode, errorMessage, lineNum);`

`storage.addEvent(compEvent);`

This demonstrates how external compilation information is converted into the plugin's own event representation.

### ClassDataListener.java

The class implements BlueJ's class-listener interface:

`public class ClassDataListener implements ClassListener`

Its classNameChanged() method receives a BlueJ ClassEvent, extracts the modified class name and creates a project-specific telemetry event:

`String newName = event.getBClass().getName();`

`ClassModificationEvent modEvent = new ClassModificationEvent(newName);`

`storage.addEvent(modEvent);`

This demonstrates the same adaptation process for class-related notifications.

## Benefits

* Separates BlueJ-specific event handling from the internal telemetry representation.
* Allows external framework notifications to be converted into consistent project-specific event objects.
* Reduces the need for the internal telemetry storage system to depend on BlueJ event classes.
* Organises event processing by translating different notification types into their corresponding telemetry event types.
* Helps isolate the telemetry model from changes to external event representations.