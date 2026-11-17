## Group Members: 
Peter Gyan 816042384
Rebekah 816042972
Dike Hercules - 816043318

## 1. Introduction
Welcome to the BlueJTelemetry wiki! How our program works is it sits silently in the background and listen to BlueJ's events (project, class, compile and invocation events) and at the end of a session exports:
 - a machine-readable JSON file of every recorded event (schema version 1.0), and
 - a human-readable PDF report with a session summary, active-vs-idle time, compile-error frequency charts and a class/method development timeline.

## 2. Scope Objectives:
* Record project lifecycle events and edits - LifecycleRecorder
* Record every compilation: start, success and each error, with the error classified into a category - CompileRecorder, ErrorClassifier
* Record methods and constructors as they are first defined in successfully compiled code - MethodRecorder, MethodExtractor
* Record program executions (method/constructor invocations) and runtime exceptions - InvocationRecorder
* Compute session metrics: compile success rate, error frequency, active vs idle time, development timeline - aggregate
* Export a JSON file and a PDF report with charts - export
* Export automatically when a project closes, and manually - BlueJPackageAdapter, TelemetryMenuGenerator
* Never disrupt BlueJ if telemetry fails - SafeSink
* Verify core logic with automated tests - src/test

## 3. How this document is designed:
* Architecture and Design: Overall structure, class diagrams, the eight design patterns used and where, SOLID analysis
* API Reference: Every package, class, field and method, plus how to generate the JavaDoc HTML
* Data Model and Reports: Event catalogue, JSON schema with example, error categories, PDF report contents
* How to Run and Set Up: Prerequisites, build, install into BlueJ, use, troubleshoot
* Testing and Evaluation: Test suite, how to run it, coverage, traceability, demo-video link

## 4. Repository Strcuture
- pom.xml: Maven build configuration (Java 21, packaging, and test coverage rules).
- lib-repo/: Local folder containing the BlueJ API jar file.
- src/main/java/org/example/telemetry/:
  * extension: BlueJ entry point, Tools menu item, and debug logger.
  * adapter: Translates BlueJ's internal events into plain Java data.
  * collector: Decides what events mean and creates telemetry records.
  * events: The data model for events and the storage sinks.
  * aggregate: Calculates session statistics and metrics.
  * export: Generates the JSON and PDF output files.
- src/test/java/: Unit tests mirroring the main code folders.


Peter Gyan 816042384
Rebekah 816042972
Dike Hercules - 816043318