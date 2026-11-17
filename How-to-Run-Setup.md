Follow these steps in order to build and install the extension. It takes about 10 minutes the first time.

## 1. Prerequisites
- Java JDK 21 (Must be a full JDK, not just a JRE. Check with: java -version and javac -version)
- Apache Maven 3.8 or newer (Check with: mvn -version)
- BlueJ 6.0.1 (Check via BlueJ -> About BlueJ)
- Git and an internet connection (for the first build to download libraries)

## 2. Get the Code
Open a terminal and run:
git clone https://github.com/YOUR-ORG/BlueJTelemetry.git
cd BlueJTelemetry

## 3. Build the Extensions
Run the following command in the project root folder:
mvn clean package
This compiles the code, runs all unit tests, checks code coverage, and creates a single self-contained jar file located at:
target/BlueJTelemetry-1.0-SNAPSHOT.jar

## 4. Install into BlueJ
* Close BlueJ completely
* Copy "target/BlueJTelemetry-1.0-SNAPSHOT.jar" into BlueJ's "extensions2" folder:
   - For all users: Put it in the "extensions2" folder inside BlueJ's main installation "lib" directory (on macOS, right-click BlueJ.app -> Show Package Contents -> Contents/Resources/Java/extensions2).
   - For current user only: Put it in the "extensions2" folder inside your personal BlueJ user configuration directory.
* Open BlueJ.
* Go to BlueJ -> Preferences -> Extensions (or Tools -> Preferences -> Extensions on Windows/Linux) and verify that "Telemetry 1.0.0" is listed.

## 5. How to use it
* Open or create any BlueJ project and work normally (create classes, edit code, compile, and run methods). Recording happens automatically in the background.
* To export your data at any time, click Tools -> Export Telemetry (JSON + PDF). A pop-up will tell you where the files were saved.
* Closing a project will also trigger an automatic export.
* Files are saved inside a folder named "telemetry" within your BlueJ user configuration directory (e.g., telemetry-20261116-144157.json and telemetry-report-20261116-144157.pdf).

## 6. Setting Up Student ID
The student ID printed in the reports defaults to "STUDENT_ID_PLACEHOLDER". Because version 1.0 does not have a settings screen, this can only be changed by manually adding a "studentId" property to BlueJ's user properties file.
