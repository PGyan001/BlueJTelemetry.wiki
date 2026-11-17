Code Structure

## 1. Packages (org.example.telemetry)
All classes and methods have standard JavaDoc comments in the source code (which can be generated with "mvn javadoc:javadoc"). Here is what each package does:
- extension: The main entry point for BlueJ, sets up the Tools menu item, and handles debug logging.
- adapter: Listens to BlueJ callbacks and translates them into plain Java data.
- collector: Decides what events mean (like telling a new class apart from an edited one) and classifies compiler errors.
- events: Holds the TelemetryEvent record, the 14 EventType values, and the EventLog / SafeSink classes.
- aggregate: Takes the list of events and calculates stats like compile success rate, active time, and the timeline.
- export: Turns the data into a JSON file (using Gson) and a PDF report with charts (using OpenPDF and JFreeChart).

## 2. What events we record
Every event saves a timestamp, an event type, and a map of details:
- Project events: PROJECT_CREATED, PROJECT_OPENED, PROJECT_CLOSED
- Class events: CLASS_CREATED, CLASS_MODIFIED, CLASS_RENAMED, CLASS_DELETED, EDIT
- Code & Compile events: METHOD_DEFINED, COMPILE_STARTED, COMPILE_SUCCESS, COMPILE_ERROR
- Run events: PROGRAM_RUN, RUNTIME_EXCEPTION

## 3. How Metrics are Recorded
- Compile Success Rate: Successful compiles divided by total compile attempts.
- Error Categories: ErrorClassifier checks compiler messages against 18 common patterns (like CANNOT_FIND_SYMBOL, SYNTAX_ERROR, and INCOMPATIBLE_TYPES).
- Active vs. Idle Time: We sort events by time and ignore extra edit events that happen within 1 second of a compile error. Any gap between events of 60 seconds or less counts as active time; longer gaps count as idle time.
- Output Files: Saved to BlueJ's user configuration folder under a "telemetry" directory as telemetry-YYYYMMDD-HHMMSS.json and telemetry-report-YYYYMMDD-HHMMSS.pdf.