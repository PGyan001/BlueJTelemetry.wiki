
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




Peter Gyan 816
Rebekah 816042972
Dike Hercules - 816043318