This page outlines the main classes related to telemetry management, as well a short description of their respective functionalities.

1. TelemetryExtension:
The main entry point of the BlueJ Telemetry Plugin. It initializes the telemetry storage and registers the various listeners responsible for monitoring class modifications, editor activity, compilations, program execution, and project lifecycle events. It also configures the JSON and PDF exporters and handles the cleanup of listeners when the extension terminates.

2. TelemetryStorage:
Responsible for storing telemetry events collected throughout a BlueJ project session. It provides methods to add events, retrieve a copy of the stored events, retrieve and clear all events, and clear the storage entirely. It acts as the central storage component shared by the various telemetry listeners.

3. TelemetryEvent:
An abstract base class representing a telemetry event recorded by the plugin. It stores the event type and timestamp and defines a common output() method that subclasses must implement. It also provides default methods for identifying specific event categories and retrieving additional event details.
