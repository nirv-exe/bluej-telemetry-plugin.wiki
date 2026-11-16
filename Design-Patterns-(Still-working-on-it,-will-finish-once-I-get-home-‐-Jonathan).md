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
 