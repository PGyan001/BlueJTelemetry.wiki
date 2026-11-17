# Design: Patterns, SOLID and Class Diagrams
> **Link note:** the links point to the source on GitHub. Before publishing, find and replace `YOUR_ORG` with your GitHub org/user name (and `master` with your branch if different). If you publish the JavaDoc, you can also link class names to those pages.
## 1. Design overview
BlueJTelemetry is a BlueJ extension that records what a student does in BlueJ (create/edit classes, compile, run methods), then exports a **JSON event log** and a **PDF report**. The design is built around one idea: **events flow in one direction through four layers**, and only the outermost layer knows about BlueJ.
| Layer | Package | Responsibility |
|---|---|---|
| Extension (composition root) | `extension` | Registers with BlueJ, builds and wires every object |
| Adapter | `adapter` | Translates BlueJ API callbacks into plain Java calls |
| Collector | `collector` | Turns those calls into `TelemetryEvent`s |
| Events | `events` | The event model and the `EventSink` abstraction events are written to |
| Aggregate | `aggregate` | Computes report metrics (time, compile stats, error counts, timeline) from events |
| Export | `export` | Serialises to JSON and renders the PDF |
Only `adapter` and `extension` import `bluej.*` / `javafx.*`. Everything else is plain Java, so it can be unit tested without BlueJ running (see the [Testing](Testing) page).
### 1.1 Overall class diagram
```mermaid
classDiagram
    direction TB
    class Extension {
        <<BlueJ API>>
    }
    class TelemetryExtension {
        -EventLog eventLog
        -Instant sessionStart
        -String sessionId
        +startup(BlueJ) void
        -buildSink() EventSink
    }
    Extension <|-- TelemetryExtension
    %% Adapter layer
    class BlueJPackageAdapter
    class BlueJClassAdapter
    class BlueJCompileAdapter
    class BlueJInvocationAdapter
    class AdapterNames {
        <<utility>>
    }
    %% Collector layer
    class LifecycleRecorder
    class CompileRecorder
    class MethodRecorder
    class InvocationRecorder
    class MethodExtractor
    class ErrorClassifier {
        <<utility>>
    }
    %% Events layer
    class EventSink {
        <<interface>>
        +record(TelemetryEvent) void
    }
    class EventLog
    class SafeSink
    class CompositeSink
    class FileDebugSink
    class TelemetryEvent {
        <<record>>
        +Instant timestamp
        +EventType type
        +Map details
        +of(EventType, Map)$ TelemetryEvent
    }
    class EventType {
        <<enumeration>>
    }
    %% Aggregate + export
    class ReportDataFactory
    class ReportData {
        <<record>>
    }
    class SessionExporter
    class ReportRenderer {
        <<interface>>
        +render(ReportData, Path) Path
    }
    class PdfReportRenderer
    class TelemetryJsonSerializer
    TelemetryExtension ..> BlueJPackageAdapter : creates
    TelemetryExtension ..> BlueJClassAdapter : creates
    TelemetryExtension ..> BlueJCompileAdapter : creates
    TelemetryExtension ..> BlueJInvocationAdapter : creates
    TelemetryExtension --> EventLog
    TelemetryExtension ..> SessionExporter : creates
    BlueJPackageAdapter --> LifecycleRecorder
    BlueJClassAdapter --> LifecycleRecorder
    BlueJCompileAdapter --> CompileRecorder
    BlueJCompileAdapter --> MethodRecorder
    BlueJInvocationAdapter --> InvocationRecorder
    BlueJPackageAdapter ..> AdapterNames
    BlueJClassAdapter ..> AdapterNames
    LifecycleRecorder --> EventSink
    CompileRecorder --> EventSink
    MethodRecorder --> EventSink
    InvocationRecorder --> EventSink
    CompileRecorder ..> ErrorClassifier
    MethodRecorder *-- MethodExtractor
    EventSink <|.. EventLog
    EventSink <|.. SafeSink
    EventSink <|.. CompositeSink
    EventSink <|.. FileDebugSink
    SafeSink o-- EventSink : delegate
    CompositeSink o-- EventSink : targets
    EventSink ..> TelemetryEvent
    TelemetryEvent --> EventType
    SessionExporter --> EventLog : snapshots
    SessionExporter *-- ReportDataFactory
    SessionExporter *-- TelemetryJsonSerializer
    SessionExporter o-- ReportRenderer
    ReportRenderer <|.. PdfReportRenderer
    ReportDataFactory ..> ReportData : creates
```
---
## 2. Design patterns
| # | Pattern | Where it is applied | Why |
|---|---|---|---|
| 1 | **Adapter** | `BlueJPackageAdapter`, `BlueJClassAdapter`, `BlueJCompileAdapter`, `BlueJInvocationAdapter` | Isolate BlueJ's listener API from our own code |
| 2 | **Observer** (via BlueJ API) | Adapters registered with `bluej.add…Listener(...)` in `TelemetryExtension.startup` | React to IDE events without polling |
| 3 | **Composite** | `CompositeSink` | Treat several sinks as one `EventSink` |
| 4 | **Decorator** | `SafeSink` | Add failure isolation to any sink without changing it |
| 5 | **Facade** | `SessionExporter` | One simple entry point for JSON + PDF export |
| 6 | **Strategy** | `ReportRenderer` / `PdfReportRenderer` | Make the report format replaceable |
| 7 | **Builder** | `SessionMetadataBuilder` | Build a validated `SessionMetadata` step by step |
| 8 | **Factory** (static factory method / simple factory) | `TelemetryEvent.of(...)`, `ReportDataFactory` | Centralise creation and defaults |
### 2.1 Adapter
**Problem.** BlueJ calls our extension through its own interfaces (`CompileListener`, `ClassListener`, `PackageListener`, `InvocationFinishedListener`). These carry BlueJ types (`CompileEvent`, `BPackage`, …) that we do not want spreading through the code, and they cannot be created in a unit test.
**Solution.** Each adapter implements a BlueJ listener interface and converts the BlueJ event into primitive/`String`/`List` arguments for a recorder.
```mermaid
classDiagram
    direction LR
    class CompileListener {
        <<interface, BlueJ API>>
        +compileStarted(CompileEvent) void
        +compileError(CompileEvent) void
        +compileWarning(CompileEvent) void
        +compileSucceeded(CompileEvent) void
        +compileFailed(CompileEvent) void
    }
    class BlueJCompileAdapter {
        -CompileRecorder recorder
        -MethodRecorder methodRecorder
        +compileStarted(CompileEvent) void
        +compileError(CompileEvent) void
        +compileSucceeded(CompileEvent) void
        -fileNames(CompileEvent)$ List~String~
    }
    class CompileRecorder {
        +started(List~String~) void
        +error(List~String~, int, String) void
        +succeeded(List~String~) void
    }
    class MethodRecorder {
        +sourceCompiled(String, String) void
    }
    CompileListener <|.. BlueJCompileAdapter
    BlueJCompileAdapter --> CompileRecorder
    BlueJCompileAdapter --> MethodRecorder
```
**Where in the code:** [`BlueJCompileAdapter`](https://github.com/YOUR_ORG/BlueJTelemetry/blob/master/src/main/java/org/example/telemetry/adapter/BlueJCompileAdapter.java) (methods `compileStarted`, `compileError`, `compileSucceeded`), [`BlueJInvocationAdapter.toStatus`](https://github.com/YOUR_ORG/BlueJTelemetry/blob/master/src/main/java/org/example/telemetry/adapter/BlueJInvocationAdapter.java), [`BlueJClassAdapter`](https://github.com/YOUR_ORG/BlueJTelemetry/blob/master/src/main/java/org/example/telemetry/adapter/BlueJClassAdapter.java), [`BlueJPackageAdapter`](https://github.com/YOUR_ORG/BlueJTelemetry/blob/master/src/main/java/org/example/telemetry/adapter/BlueJPackageAdapter.java).
**Annotated snippet** (`BlueJCompileAdapter`):
```java
public class BlueJCompileAdapter implements CompileListener {   // 1. implements BlueJ's interface
    private final CompileRecorder recorder;                      // 2. delegates to our own class
    ...
    @Override
    public void compileError(CompileEvent event) {
        // 3. BlueJ type (CompileEvent) is unpacked here and never leaves the adapter;
        //    the recorder only receives List<String>, int and String
        recorder.error(fileNames(event), event.getErrorLineNumber(), event.getErrorMessage());
    }
}
```
`BlueJInvocationAdapter.toStatus` is a second small adapter: it maps BlueJ's `InvocationFinishedEvent.EventType` onto our own [`ExitStatus`](https://github.com/YOUR_ORG/BlueJTelemetry/blob/master/src/main/java/org/example/telemetry/collector/ExitStatus.java) enum, so the rest of the system never depends on BlueJ's enum.
**Benefits**
- If BlueJ's API changes, only the `adapter` package changes. Recorders, aggregation and export are untouched.
- Recorders can be unit tested with plain calls (e.g. [`CompileRecorderTest`](https://github.com/YOUR_ORG/BlueJTelemetry/blob/master/src/test/java/org/example/telemetry/collector/CompileRecorderTest.java)) since no BlueJ objects are needed.
- Each adapter is a thin translation layer (about 30–50 lines), so there is very little logic that can only be tested inside BlueJ.
### 2.2 Observer (provided by BlueJ's extension API)
We do not implement the subject ourselves; BlueJ's `BlueJ` object is the subject and our adapters are the observers. In [`TelemetryExtension.startup`](https://github.com/YOUR_ORG/BlueJTelemetry/blob/master/src/main/java/org/example/telemetry/extension/TelemetryExtension.java) each adapter subscribes:
```java
bluej.addPackageListener(new BlueJPackageAdapter(lifecycle, autoExport));
bluej.addClassListener(new BlueJClassAdapter(lifecycle));
bluej.addCompileListener(new BlueJCompileAdapter(new CompileRecorder(sink), new MethodRecorder(sink)));
bluej.addInvocationFinishedListener(new BlueJInvocationAdapter(new InvocationRecorder(sink)));
```
**Benefit:** the extension is purely event driven. It never polls BlueJ and costs nothing when the student is idle. Combined with the Adapter pattern, each kind of BlueJ event is handled by exactly one class.
### 2.3 Composite: `CompositeSink`
**Problem.** In debug mode we want every event written to the in-memory `EventLog` **and** to a debug file, but recorders should not care how many destinations exist.
**Solution.** `CompositeSink` is itself an `EventSink` that holds a list of `EventSink`s and forwards each event to all of them.
```mermaid
classDiagram
    direction TB
    class EventSink {
        <<interface>>
        +record(TelemetryEvent) void
    }
    class EventLog {
        -List~TelemetryEvent~ events
        +record(TelemetryEvent) void
        +getEvents() List~TelemetryEvent~
        +countByType(EventType) long
    }
    class FileDebugSink {
        -Path file
        +record(TelemetryEvent) void
    }
    class CompositeSink {
        -List~EventSink~ targets
        +record(TelemetryEvent) void
    }
    EventSink <|.. EventLog
    EventSink <|.. FileDebugSink
    EventSink <|.. CompositeSink
    CompositeSink o-- "1..*" EventSink : targets
```
**Where in the code:** [`CompositeSink`](https://github.com/YOUR_ORG/BlueJTelemetry/blob/master/src/main/java/org/example/telemetry/events/CompositeSink.java), used in [`TelemetryExtension.buildSink`](https://github.com/YOUR_ORG/BlueJTelemetry/blob/master/src/main/java/org/example/telemetry/extension/TelemetryExtension.java).
```java
public class CompositeSink implements EventSink {                 // is-an EventSink ...
    private final List<EventSink> targets;                        // ... and has-many EventSinks
    @Override
    public void record(TelemetryEvent event) {
        for (EventSink target : targets) {                        // same call, forwarded to every child
            target.record(event);
        }
    }
}
```
**Benefits**
- Recorders ([`CompileRecorder`](https://github.com/YOUR_ORG/BlueJTelemetry/blob/master/src/main/java/org/example/telemetry/collector/CompileRecorder.java), `LifecycleRecorder`, etc.) call `sink.record(...)` once and are unaware of whether there is one destination or five.
- A new destination (e.g. a network sink) is added by passing one more argument to the constructor; no recorder changes.
- Because a composite is an `EventSink`, composites can be nested.
### 2.4 Decorator: `SafeSink`
**Problem.** Telemetry must **never break BlueJ**. If a sink throws (disk full, bad data), the student's IDE must keep working.
**Solution.** `SafeSink` wraps any `EventSink` (same interface), forwards `record`, and adds one extra behaviour: it catches `RuntimeException`s and remembers the last failure instead of propagating it.
```java
public class SafeSink implements EventSink {
    private final EventSink delegate;           // the wrapped sink (any implementation)
    private volatile Throwable lastFailure;     // extra state added by the decorator
    @Override
    public void record(TelemetryEvent event) {
        try {
            delegate.record(event);             // original behaviour
        } catch (RuntimeException e) {
            lastFailure = e;                    // added behaviour: contain the failure
        }
    }
}
```
**Where in the code:** [`SafeSink`](https://github.com/YOUR_ORG/BlueJTelemetry/blob/master/src/main/java/org/example/telemetry/events/SafeSink.java). It is stacked with the composite in `TelemetryExtension.buildSink`:
```java
return new SafeSink(new CompositeSink(eventLog, new SafeSink(new FileDebugSink(file))));
//      outer: protects BlueJ    composite       inner: a failing debug file can't stop EventLog
```
**Benefits**
- Failure handling lives in one class instead of a `try/catch` in every recorder.
- Decorators compose: here the debug file sink is wrapped separately, so a failure writing the debug file cannot prevent the event from reaching `EventLog`.
- The behaviour is tested in isolation ([`SafeSinkTest`](https://github.com/YOUR_ORG/BlueJTelemetry/blob/master/src/test/java/org/example/telemetry/events/SafeSinkTest.java)).
### 2.5 Facade: `SessionExporter`
**Problem.** Exporting needs several collaborators working in order (snapshot the log → build metadata → serialise JSON → build report data → render PDF → write files). Callers (the Tools menu, the auto-export on project close) should not need to know any of this.
**Solution.** `SessionExporter` offers three simple methods and hides the subsystem.
```java
public List<Path> exportAll() throws IOException {
    Snapshot snapshot = snapshot();                           // 1. one consistent copy of the events
    return List.of(writeJson(snapshot), writePdf(snapshot));  // 2. both outputs come from the same snapshot
}
```
Hidden behind it: `EventLog`, `SessionMetadataBuilder`, `TelemetryJsonSerializer`, `JsonFileWriter`, `ReportDataFactory`, `ReportRenderer`.
**Where in the code:** [`SessionExporter`](https://github.com/YOUR_ORG/BlueJTelemetry/blob/master/src/main/java/org/example/telemetry/export/SessionExporter.java). Clients: [`TelemetryMenuGenerator`](https://github.com/YOUR_ORG/BlueJTelemetry/blob/master/src/main/java/org/example/telemetry/extension/TelemetryMenuGenerator.java) (menu item) and the `autoExport` `Runnable` in `TelemetryExtension`.
**Benefits**
- The UI code is just `exporter.exportAll()`; it has no dependency on Gson, OpenPDF or JFreeChart.
- The JSON and PDF are guaranteed to describe the same data, because they share one `Snapshot`.
### 2.6 Strategy: `ReportRenderer`
`ReportRenderer` defines `render(ReportData, Path)`. `PdfReportRenderer` is the current strategy. `SessionExporter` talks to the interface, so the output format is an interchangeable algorithm.
```mermaid
classDiagram
    direction LR
    class SessionExporter {
        -ReportRenderer renderer
        +exportAll() List~Path~
        +exportPdf() Path
    }
    class ReportRenderer {
        <<interface>>
        +render(ReportData, Path) Path
    }
    class PdfReportRenderer {
        +render(ReportData, Path) Path
        -addSummary(Document, ReportData) void
        -addActivity(Document, ReportData) void
        -addErrors(Document, ReportData) void
        -addTimeline(Document, ReportData) void
    }
    class ChartImages {
        <<utility>>
        ~activityPie(Duration, Duration)$ byte[]
        ~errorBars(Map)$ byte[]
    }
    SessionExporter o-- ReportRenderer
    ReportRenderer <|.. PdfReportRenderer
    PdfReportRenderer ..> ChartImages
```
**Where in the code:** [`ReportRenderer`](https://github.com/YOUR_ORG/BlueJTelemetry/blob/master/src/main/java/org/example/telemetry/export/ReportRenderer.java), [`PdfReportRenderer`](https://github.com/YOUR_ORG/BlueJTelemetry/blob/master/src/main/java/org/example/telemetry/export/pdf/PdfReportRenderer.java).
**Benefits:** a different format (HTML, Markdown) is a new class implementing `ReportRenderer`; the exporter, aggregation and collectors do not change. The renderer only consumes the finished `ReportData` record, so it has no knowledge of events or BlueJ.
### 2.7 Builder: `SessionMetadataBuilder`
`SessionMetadata` has nine fields, several of them derived (counts and duration). The builder supplies defaults, validates the period, and derives the counts from the event list.
```java
SessionMetadata meta = new SessionMetadataBuilder()
        .studentId(studentId)        // ignored if null/blank, keeps the placeholder default
        .sessionId(sessionId)
        .period(sessionStart, end)   // throws IllegalArgumentException if end is before start
        .events(events)
        .build();                    // computes attempts, successes, failures, duration, totalEvents
```
**Where in the code:** [`SessionMetadataBuilder`](https://github.com/YOUR_ORG/BlueJTelemetry/blob/master/src/main/java/org/example/telemetry/aggregate/SessionMetadataBuilder.java), called from `SessionExporter.snapshot()`.
**Benefits:** readable construction instead of a nine-argument constructor call; the derived values cannot be passed in inconsistently; the result is an immutable record.
### 2.8 Factory (static factory method and simple factory)
- **Static factory method:** [`TelemetryEvent.of(type, details)`](https://github.com/YOUR_ORG/BlueJTelemetry/blob/master/src/main/java/org/example/telemetry/events/TelemetryEvent.java) stamps the event with `Instant.now()`, so all recorders create events the same way (`sink.record(TelemetryEvent.of(EventType.COMPILE_SUCCESS, ...))`). The record's compact constructor also validates the fields and defensively copies the `details` map.
- **Simple factory:** [`ReportDataFactory.create(session, events)`](https://github.com/YOUR_ORG/BlueJTelemetry/blob/master/src/main/java/org/example/telemetry/aggregate/ReportDataFactory.java) assembles a `ReportData` by running `ActivityTimeCalculator`, `CompileStats.from`, `ErrorFrequencyAggregator` and `DevelopmentTimeline` over the same event list.
**Benefits:** callers do not need to know how the report numbers are computed, and the creation rules (time stamping, validation, defaults) are in one place.
### 2.9 Supporting design decisions (not GoF patterns)
- **Immutable value objects.** `TelemetryEvent`, `ReportData`, `SessionMetadata`, `ActivityTime`, `CompileStats` are Java `record`s. Once created they cannot change, so they are safe to pass between the BlueJ thread and the exporter.
- **Defensive copying.** `EventLog.getEvents()` returns an unmodifiable copy, so exports work on a stable snapshot while new events keep arriving.
- **Composition root.** `TelemetryExtension.startup` is the only place that uses `new` to connect the recorders, sinks and exporter (manual dependency injection). No other class locates its own collaborators from a global.
- **Data-driven rules.** `ErrorClassifier` keeps its compiler-message categories in an ordered `RULES` map, so a new error category is one line of data.
---
## 3. SOLID principles
### S: Single Responsibility
Each class has one reason to change.
| Class | Its one job |
|---|---|
| `ErrorClassifier` | Map a compiler message to a category |
| `CompileRecorder` | Turn compile callbacks into `COMPILE_*` events |
| `MethodExtractor` | Find method signatures in Java source text |
| `ActivityTimeCalculator` | Compute active vs idle time |
| `ErrorFrequencyAggregator` | Count errors per category |
| `TelemetryJsonSerializer` | Convert events to JSON |
| `JsonFileWriter` | Write a string to a file |
| `PdfReportRenderer` / `ChartImages` | Lay out the PDF / draw the charts |
Collecting events, computing statistics and formatting output are in separate packages (`collector`, `aggregate`, `export`).
### O: Open/Closed
The code is extended by adding classes, not editing existing ones:
- **New event destination:** implement `EventSink`, as `FileDebugSink` does. `EventLog` and the recorders need no changes.
- **New report format:** implement `ReportRenderer`.
- **New compile-error category:** add one entry to `ErrorClassifier.RULES`.
- **New kind of tracked BlueJ event:** add an adapter and a recorder, then register it in `TelemetryExtension.startup`.
### L: Liskov Substitution
`EventLog`, `SafeSink`, `CompositeSink` and `FileDebugSink` all honour the `EventSink` contract ("accept an event and record it"), so any of them can be passed to any recorder. The tests rely on this: `SafeSinkTest` passes a lambda `EventSink` that throws, and `CompositeSinkTest` passes two `EventLog`s, and the code under test works with either. `PdfReportRenderer` likewise substitutes for `ReportRenderer`.
### I: Interface Segregation
Our own interfaces are minimal and focused: `EventSink` has one method (`record`) and `ReportRenderer` has one (`render`), so implementers are never forced to implement methods they do not need. The one exception is imposed by BlueJ: `CompileListener` has five methods, so `BlueJCompileAdapter` provides empty bodies for `compileWarning` and `compileFailed`. This is the cost of the third-party interface, and the empty methods are confined to the adapter.
### D: Dependency Inversion
- The collectors depend on the **`EventSink` abstraction**, not on `EventLog`, so storage can change without touching them.
- High-level logic (`collector`, `aggregate`, `export`) does **not** depend on BlueJ. The dependency points the other way: the low-level `adapter` classes depend on BlueJ and on the recorders.
- `SessionExporter` depends on the `ReportRenderer` interface for rendering.
- Dependencies are supplied through constructors by the composition root (`TelemetryExtension`), which makes the classes easy to test in isolation.
