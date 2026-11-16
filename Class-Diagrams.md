**(1)** This diagram illustrates the overall structure of the BlueJ Telemetry Plugin. TelemetryExtension initializes the event listeners and shared TelemetryStorage, while ExportPackageListener coordinates the generation of JSON and PDF reports. The architecture follows the Single Responsibility Principle (SRP) by separating event collection, storage, data analysis, and reporting into dedicated classes. It also demonstrates the Dependency Inversion Principle (DIP) through the TelemetryExporter interface, allowing report generation to remain independent of specific export implementations.
<img width="1920" alt="overall drawio" src="https://github.com/user-attachments/assets/4cec16f4-d4ee-4a3f-a82a-4e270617db95" />

**(2)** This diagram demonstrates inheritance, abstraction, and polymorphism through the abstract TelemetryEvent superclass and its five subclasses. Each subclass represents a different type of recorded activity while inheriting common information such as timestamps and event types. CompilationEvent, ExecutionEvent, and LifecycleEvent also use static factory methods to simplify object creation and distinguish between different event outcomes.
<img width="1920" alt="telemetryEventClasses drawio" src="https://github.com/user-attachments/assets/44404b3e-8801-4f5d-b68c-2af52f1ceb77" />

**(3)** This diagram shows how ProjectLifecycleListener and ClassDataListener respond to BlueJ project and class events. Both implement listener interfaces provided by BlueJ, demonstrating the Observer design pattern, where registered listeners are notified when relevant actions occur. The implementation also supports the Single Responsibility Principle, as each listener focuses on tracking specific lifecycle activities.
<img width="980" alt="projectAndClassLifecycle drawio" src="https://github.com/user-attachments/assets/979f4b86-816b-4549-bde8-b285c261d516" />

**(4)** This diagram illustrates how editor interactions are captured and analysed. EditorRegistrationListener registers document listeners, EditorDocumentListener records changes, and EditorActivityTracker calculates editing statistics such as idle time, editing duration, and edit frequency. This demonstrates the Observer design pattern through BlueJ's document-listener callbacks and the Single Responsibility Principle through the separation of event detection and activity analysis.
<img width="1434" alt="project diagrams-Editor Interaction and Activity Tracking drawio" src="https://github.com/user-attachments/assets/15735d83-049c-45f2-bf44-df2da9a86754" />

**(5)** This diagram shows how CompilationListener and ExecutionListener track compilation attempts and method executions. Both implement BlueJ listener interfaces, demonstrating the Observer design pattern. The listeners create CompilationEvent and ExecutionEvent objects using static factory methods to represent successful and unsuccessful outcomes. This separation of responsibilities makes the event-handling code easier to maintain, test, and extend.
<img width="1586" alt="project diagrams-Compilation and Execution Listeners drawio" src="https://github.com/user-attachments/assets/41150448-bbc6-4a23-ac58-d8ded6981138" />

**(6)** This diagram demonstrates the Strategy design pattern through the TelemetryExporter interface and its implementations, JsonExporter and PdfExporter. ExportPackageListener works with the interface rather than depending on a specific exporter, allowing both report formats to be generated using a common method. This supports the Open/Closed Principle (OCP) and Dependency Inversion Principle (DIP), as additional export formats can be introduced without modifying the existing export coordination logic.
<img width="1462" alt="project diagrams-JSON and PDF Exporting drawio" src="https://github.com/user-attachments/assets/cff1bab6-1e46-4f8b-b938-caea8dbca5f2" />



