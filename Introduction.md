
***
Welcome to the BlueJTelemetry wiki! How our program works is it sits silently in the background and listen to BlueJ's events (project, class, compile and invocation events) and at the end of a session exports:
 - a machine-readable JSON file of every recorded event (schema version 1.0), and
 - a human-readable PDF report with a session summary, active-vs-idle time, compile-error frequency charts and a class/method development timeline.

Scope Objectives:
* Record project lifecycle events and edits - LifecycleRecorder
* Record every compilation: start, success and each error, with the error classified into a category - CompileRecorder, ErrorClassifier
* Record methods and constructors as they are first defined in successfully compiled code - MethodRecorder, MethodExtractor
* Record program executions (method/constructor invocations) and runtime exceptions - InvocationRecorder
* Compute session metrics: compile success rate, error frequency, active vs idle time, development timeline - aggregate
* Export a JSON file and a PDF report with charts - export
* Export automatically when a project closes, and manually - BlueJPackageAdapter, TelemetryMenuGenerator
* Never disrupt BlueJ if telemetry fails - SafeSink
* Verify core logic with automated tests - src/test

How this document is designed:

* Architecture and Design: Overall structure, class diagrams, the eight design patterns used and where, SOLID analysis
* API Reference: Every package, class, field and method, plus how to generate the JavaDoc HTML
* Data Model and Reports: Event catalogue, JSON schema with example, error categories, PDF report contents
* How to Run and Set Up: Prerequisites, build, install into BlueJ, use, troubleshoot
* Testing and Evaluation: Test suite, how to run it, coverage, traceability, demo-video link

Repository Layout:
BlueJTelemetry/
├── pom.xml                      Maven build (Java 21, shade, JaCoCo gate)
├── lib-repo/                    local Maven repo holding bluej-6.0.1.jar
└── src/
    ├── main/java/org/example/telemetry/
    │   ├── extension/           BlueJ entry point, Tools menu, debug sink
    │   ├── adapter/             translate BlueJ listener callbacks
    │   ├── collector/           turn callbacks into TelemetryEvents
    │   ├── events/              event model and sinks
    │   ├── aggregate/           metrics computed from events
    │   └── export/              JSON and PDF output
    └── test/java/...            mirrors the main packages


Peter Gyan 816042384
Rebekah 816042972
Dike Hercules - 816043318