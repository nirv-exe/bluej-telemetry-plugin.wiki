This page outlines the main classes related to telemetry management, as well a short description of their respective functionalities.

**(1) TelemetryExtension:**
The TelemetryExtension class serves as the main entry point for the BlueJ Telemetry Plugin. It initializes the telemetry storage, registers the various listeners responsible for collecting project activity, compilation, execution, and editor interaction data, and configures the JSON and PDF exporters. It also adds an option to BlueJ's Tools menu that allows users to enter and save their Student ID, which is included in the generated JSON reports.

Methods:
* startup(BlueJ bluej): Initializes the plugin, creates telemetry storage, and registers the various listeners responsible for collecting project activity. It also configures the JSON and PDF exporters and adds a Student ID option to BlueJ's Tools menu.
* getToolsMenuItem(BPackage pkg): Creates and returns a menu item in BlueJ's Tools menu that allows users to set their Student ID.
* setOnAction(e): Handles selection of the Student ID menu option by displaying an input dialog containing the currently saved ID. It validates the entered value and updates the JSON exporter and BlueJ's extension properties when a non-empty ID is provided.
* isCompatible(): Indicates whether the extension is compatible with the current BlueJ environment. Always returns true.
* getVersion(): Returns the current version number of the plugin.
* getName(): Returns the name of the plugin.
* terminate(): Removes all registered listeners when the extension is stopped, ensuring that the plugin is properly cleaned up.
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
