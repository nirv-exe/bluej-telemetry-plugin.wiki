This page relates to classes that provide functionality regarding the exporting of telemetry data.

**(1) TelemetryExporter:**
An interface that defines the standard method for exporting telemetry data. It requires implementing classes to provide an export() method that accepts a list of telemetry events and the project name. This allows different export formats to share a common structure.

Methods:
* export(List<TelemetryEvent> events, String projectName): Defines the method that implementing exporter classes must use to export telemetry events for a specified project.

**(2) JsonExporter:**
Responsible for exporting collected telemetry data into a formatted JSON file. It includes the Student ID, project name, session duration, active coding time, idle time, compilation statistics, compilation intervals, and individual telemetry events with their associated details. The exporter uses the TelemetryReportAggregator to calculate session statistics and Gson to generate the JSON output. Generated reports are saved to the specified output directory using the project name and session timestamp.

Methods:
* setStudentId(String studentId): Sets the Student ID to be included in generated JSON reports. It ignores null or blank values and removes leading and trailing whitespace from valid IDs.
* export(List<TelemetryEvent> events, String projectName, File outputDirectory): Generates a JSON report containing project information, Student ID, session statistics, compilation intervals, and individual telemetry events. It uses TelemetryReportAggregator to calculate summary statistics and Gson to format the output. The report is saved in the specified output directory using the project name and timestamp of the first recorded event. If the event list is null or empty, no report is generated. If writing the file fails, an UncheckedIOException is thrown.

**(3) PdfExporter:**
Responsible for generating a PDF telemetry report for a BlueJ project session. The report includes session summary metrics, compilation statistics, a breakdown of compilation errors, and a timeline of class creation events. It uses the PDFBox library to generate and save the report.

Methods:
* export(List<TelemetryEvent> events, String projectName): Generates a PDF report containing project session statistics, compilation metrics, and a breakdown of compilation errors. It also creates a separate page displaying a timeline of class creation events, with a maximum of 12 events displayed. The generated report is saved using the project name and session timestamp.

**(4) TelemetryReportAggregator:**
Processes a collection of telemetry events and calculates summary statistics for a project session. These include total events, compilation attempts, compilation success rate, compilation errors, session duration, active coding time, idle time, and intervals between compilations. The calculated metrics are made available through getter methods for use by the report exporters.

Methods:
* TelemetryReportAggregator(List<TelemetryEvent> events): Processes the supplied telemetry events and calculates session statistics, including compilation attempts, successful compilations, compilation errors, compilation success rate, session duration, editing activity, and compilation intervals.
* getTotalEvents(): Returns the total number of telemetry events recorded in the session.
* getTotalCompilations(): Returns the total number of compilation attempts, including successful compilations and failed attempts.
* getSuccessfulCompilations(): Returns the total number of successful compilation attempts.
* getCompilationErrors(): Returns the total number of individual compilation errors recorded.
* getCompileSuccessRate(): Returns the percentage of compilation attempts that completed successfully.
* getTotalSessionSeconds(): Returns the total session duration in seconds, calculated from the timestamps of the first and last events.
* getIdleTimeSeconds(): Returns the total idle time calculated from the recorded editor interactions.
* getActiveTimeSeconds(): Returns the calculated active editing time after subtracting idle time from the editing duration.
* getCompilationIntervals(): Returns a copy of the list containing the time intervals in seconds between consecutive compilation attempts.