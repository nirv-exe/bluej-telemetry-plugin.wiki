This page relates to classes that provide functionality regarding the exporting of telemetry data.

1. TelemetryExporter:
An interface that defines the standard method for exporting telemetry data. It requires implementing classes to provide an export() method that accepts a list of telemetry events and the project name. This allows different export formats to share a common structure.

2. JsonExporter:
Responsible for exporting collected telemetry data into a JSON file. It includes project information, session statistics, compilation metrics, compilation intervals, and individual telemetry events with their associated details. The generated JSON file uses pretty printing to make the exported data easier to read.

3. PdfExporter:
Responsible for generating a PDF telemetry report for a BlueJ project session. The report includes session summary metrics, compilation statistics, a breakdown of compilation errors, and a timeline of class creation events. It uses the PDFBox library to generate and save the report.

4. TelemetryReportAggregator:
Processes a collection of telemetry events and calculates summary statistics for a project session. These include total events, compilation attempts, compilation success rate, compilation errors, session duration, active coding time, idle time, and intervals between compilations. The calculated metrics are made available through getter methods for use by the report exporters.