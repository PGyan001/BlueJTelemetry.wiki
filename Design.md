SYSTEM ARCHITECTURE AND DESIGN
This document outlines the architectural structure, software design patterns, and SOLID principles applied in our implementation of BlueJ Telemetry.

## 1. Architectural Patterns
* We structured the application as a unidirectional data-processing pipeline:
* Event Capture (adapter): BlueJ triggers listener callbacks when the user interacts with the IDE. Our adapters extract plain Java strings and primitives from BlueJ's proprietary event objects.
*  Event Interpretation (collector): Recorders analyze the incoming data (for instance, tracking state to distinguish a brand-new class from an edited one) and construct standardized TelemetryEvent records.
* Storage (events): Events are passed through a protective wrapper into a thread-safe, in-memory EventLog.
* Aggregation (aggregate): At export time, calculator classes process the event list to derive metrics such as compile success rates and active time.
* Output Generation (export): The aggregated data is serialized to JSON and rendered into a visual PDF report.

## 2. Design Patterns
To keep the codebase modular and maintainable, we incorporated these design patterns:

*  Adapter Pattern (adapter package): Translates BlueJ's specific listener interfaces (ClassListener, CompileListener, etc.) into simple method calls on our collector classes.
*  Observer Pattern (BlueJ event listeners): Our adapters register as observers with the BlueJ runtime, allowing the extension to react passively to user actions without background polling.
*  Decorator Pattern (SafeSink): Wraps the core EventLog to intercept and suppress any runtime exceptions, fulfilling the requirement that telemetry must never disrupt the host IDE.
*  Strategy Pattern (ReportRenderer & PdfReportRenderer): Decouples report calculations from document formatting, allowing alternative output formats (e.g., HTML or CSV) to be added easily.
*  Builder Pattern (SessionMetadataBuilder): Manages the construction of immutable session summary records by applying default values, validating timestamps, and computing event totals.
*  Factory Pattern (TelemetryEvent.of & ReportDataFactory): Centralizes object instantiation—automatically timestamping new events and assembling all calculated metrics into a unified ReportData object.
*  Facade Pattern (SessionExporter): Provides a single, simplified interface ("exportAll()") that coordinates snapshotting the event log, running aggregations, and writing both output files.

## 3. SOLID Principles
- Single Responsibility Principle: Each class has one focused task. For example, ErrorClassifier only maps compiler messages to categories, while JsonFileWriter only handles file output.
- Open/Closed Principle: The system can be extended without modifying existing logic. New error categories are added via a rule table, and new export formats only require implementing ReportRenderer.
- Liskov Substitution Principle: Any implementation of EventSink (EventLog, SafeSink, CompositeSink) can be substituted seamlessly without affecting the collectors.
- Interface Segregation Principle: Interfaces are kept intentionally small—both EventSink and ReportRenderer define only a single method.
- Dependency Inversion Principle: High-level collector classes depend on the abstract EventSink interface injected via their constructors rather than concrete storage classes. (Note: SessionExporter currently instantiates its PDF renderer directly; injecting this dependency via its constructor is identified as a future refinement.)





## 4. Tradeoffs

- Flexible Event Payloads: Storing event metadata in a Map<String, String> simplifies JSON serialization and schema evolution, trading off compile-time type checking for flexibility.
- On-Demand Aggregation: Metrics are computed at export time from the raw event log rather than maintained incrementally, ensuring the event log remains the single source of truth.
- Heuristic Source Scanning: MethodExtractor uses a custom brace-depth scanner rather than a full Java parser so that syntax errors in student code never cause parsing exceptions.