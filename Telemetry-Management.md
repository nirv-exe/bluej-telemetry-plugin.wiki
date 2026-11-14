This page outlines the main classes related to telemetry management, as well a short description of their respective functionalities.

**(1) TelemetryExtension:**
The main entry point of the BlueJ Telemetry Plugin. It initializes the telemetry storage and registers the various listeners responsible for monitoring class modifications, editor activity, compilations, program execution, and project lifecycle events. It also configures the JSON and PDF exporters and handles the cleanup of listeners when the extension terminates.

Methods:
* startup(BlueJ bluej): Initializes the plugin, creates telemetry storage, and registers the various listeners with BlueJ. It also configures the JSON and PDF exporters.
* isCompatible(): Indicates whether the extension is compatible with the current BlueJ environment. Always returns true.
* getVersion(): Returns the current version number of the plugin.
* getName(): Returns the name of the plugin.
* terminate(): Removes all registered listeners when the plugin is stopped, ensuring that the extension is properly cleaned up.
* getDescription(): Returns a short description of the plugin's functionality.
* getURL(): Returns the URL associated with the extension. Currently returns null.

**(2) TelemetryStorage:**
Responsible for storing telemetry events collected throughout a BlueJ project session. It provides methods to add events, retrieve a copy of the stored events, retrieve and clear all events, and clear the storage entirely. It acts as the central storage component shared by the various telemetry listeners.

Methods:
* TelemetryStorage(): Initializes an empty list for storing telemetry events.
* addEvent(TelemetryEvent event): Adds a telemetry event to the storage collection.
* getEventAndClear(): Returns a copy of all stored events and then clears the original collection.
* getEvents(): Returns a copy of all stored telemetry events without modifying the original collection.
* clearEvents(): Removes all telemetry events currently held in storage.

**(3) TelemetryEvent:**
An abstract base class representing a telemetry event recorded by the plugin. It stores the event type and timestamp and defines a common output() method that subclasses must implement. It also provides default methods for identifying specific event categories and retrieving additional event details.

Methods:
* TelemetryEvent(String eventType): Initializes a telemetry event with its specified event type and records the current timestamp.
* getTimestamp(): Returns the timestamp indicating when the telemetry event was created.
* getEventType(): Returns the type of telemetry event.
* output(): Abstract method that requires subclasses to provide a textual description of their event.
* isSuccessfulCompilation(): Indicates whether the event represents a successful compilation. Returns false by default.
* isFailedCompilationAttempt(): Indicates whether the event represents a failed compilation attempt. Returns false by default.
* isCompilationError(): Indicates whether the event represents an individual compilation error. Returns false by default.
* isClassCreation(): Indicates whether the event represents the creation of a class. Returns false by default.
* getAdditionalDetails(): Returns a map containing additional event information. Returns an empty map by default.
