# (1) Single Responsibility Principle
## Definition
A class should have one primary responsibility and should not be responsible for unrelated tasks.
## Implementation
The project separates telemetry collection, storage, and report generation into different classes.

CompilationListener, ExecutionListener, and ClassDataListener are responsible for responding to specific BlueJ events and recording the corresponding telemetry.

TelemetryStorage is responsible for storing telemetry events. Its addEvent(TelemetryEvent event) method adds events to the collection, while getEventAndClear() returns a snapshot and clears the stored events.

JsonExporter and PdfExporter handle the generation of their respective report formats.

For example, TelemetryStorage does not generate reports or interpret BlueJ events. It focuses on managing the collection of telemetry events.

## Benefits
Separating these responsibilities makes the code easier to understand, test, and maintain. Changes to report generation can be made without unnecessarily modifying the event listeners or storage class.

# (2) Open/Closed Principle
## Definition
Software components should be open for extension but closed for modification. New functionality should be added without requiring unnecessary changes to existing code.
## Implementation
The project uses the TelemetryExporter interface to provide a common abstraction for report generation.

JsonExporter implements TelemetryExporter to generate JSON reports.

PdfExporter implements TelemetryExporter to generate PDF reports.

ExportPackageListener works with a collection of TelemetryExporter objects rather than depending directly on a particular exporter implementation.

This allows different export formats to be supported through separate implementations of the same interface. For example, another exporter could be introduced by implementing TelemetryExporter, without needing to rewrite the listener's exporter-processing logic.

## Benefits
This design makes the reporting functionality easier to extend. New export formats can be added while keeping the existing exporter implementations and the general export-processing logic largely unchanged.

# (3) Liskov Substitution Principle
## Definition
Objects of a subclass should be usable wherever an object of its parent class is expected, without causing unexpected behaviour.
## Implementation
The project uses inheritance for its telemetry event classes.

TelemetryEvent acts as the parent class for specialised event types.

Classes such as ClassModificationEvent and ClassDeletionEvent extend TelemetryEvent.

These subclasses provide their own implementations of the output() method to describe their specific event information.

The JsonExporter processes events through the general TelemetryEvent type. It iterates through the supplied event list and calls methods such as getEventType(), getTimestamp(), and output() without needing to identify each concrete event subclass.

This demonstrates how specialised event objects can be handled through their shared parent type.

## Benefits
Using a common parent class allows different telemetry event types to be processed through a consistent interface. This reduces the need for code that handles every event subclass separately.

# (4) Interface Segregation Principle
## Definition
Classes should not be forced to depend on methods or functionality that they do not use. Interfaces should provide focused sets of operations.
## Implementation
The TelemetryExporter interface provides a focused abstraction for report-exporting functionality. The JSON and PDF exporters implement this interface to provide their respective export operations.

This keeps the export responsibility separate from unrelated functionality, such as telemetry collection and event storage.

The principle is demonstrated most clearly through the separation of the export contract from the individual report-generation implementations.

## Benefits
A focused interface reduces unnecessary dependencies and makes it easier to provide alternative implementations. Each exporter can concentrate on its own report format while following the same general export contract.

# (5) Dependency Inversion Principle
## Definition
High-level components should depend on abstractions rather than directly depending on low-level implementations.
## Implementation
The project demonstrates dependency inversion through the use of the TelemetryExporter interface.

ExportPackageListener receives a TelemetryStorage object and a List<TelemetryExporter> through its constructor.

It works with the exporter interface instead of requiring specific classes such as JsonExporter or PdfExporter.

In TelemetryExtension.startup(), the concrete exporter objects are created and added to the exporter list before being passed to ExportPackageListener.

This means the listener can work with any exporter that implements TelemetryExporter, without needing to know the details of how each report is generated.

## Benefits
Depending on abstractions reduces coupling between components. It also makes the export functionality easier to extend and test because different exporter implementations can be supplied without changing the listener's general processing logic.