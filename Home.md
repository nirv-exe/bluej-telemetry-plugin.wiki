# BlueJ Telemetry Plugin - Group 7
Welcome to the wiki for our BlueJ Telemetry Data Collection plugin!

## Project Overview

The BlueJ Telemetry Plugin is a Java extension developed to record selected programming activities performed by students in the BlueJ development environment.

The purpose of this project is to collect information about how students interact with their code while working on a programming task. This information can help show patterns in editing, compiling, and executing Java programs.

The plugin records these activities automatically and generates JSON and PDF reports when a monitored BlueJ project is closed.
## Project Scope and Features

Our plugin provides the following functionality:

* Class tracking: Records class creation, deletion, and certain class modifications.

* Editor activity: Tracks text insertions, deletions, and replacements made in Java editors.

* Compilation tracking: Records user-initiated compilation attempts, whether they succeed or fail, and available compiler error information.

* Execution tracking: Records the results of method executions, including successful execution and reported failures.

* Activity statistics: Estimates active editing time, idle time, and the time between compilation attempts.

* Report generation: Automatically exports collected telemetry as JSON and PDF reports when the project closes.

* Student identification: Allows students to set an ID through the BlueJ Tools menu, which is included in the JSON report.

The JSON report contains recorded events and session statistics. The two-page PDF provides a summary of the session, including compilation statistics, an activity chart, error frequencies, and a class-creation timeline.

## Project Limitations

The plugin records activities available through the BlueJ Extensions API. Some measurements, such as editing and idle time, are estimates based on recorded events.

Execution tracking provides summaries rather than complete console output or exact runtime exception messages. The plugin also uses a general category for compiler errors rather than extracting compiler-specific error codes.

| Members | Roles and Contributions |
| --- | --- |
| Nirav Paltoo | Worked on recording compilation and execution events. Contributed to code refactoring and verification as well as documentation |
| Tyler Peters | Worked on recording editor interaction events. Contributed to code refactoring and verification as well as documentation |
| Jonathan St. Bernard | Worked on recording class lifecycle events. Contributed to code refactoring and verification as well as documentation |

## Wiki Documentation
The following pages explain the project's design, implementation and testing:

- [Class Diagrams](Class-Diagrams) — UML diagrams showing the plugin's architecture, event classes, listeners, and exporters.
- [Event Classes](Event-Classes) — The telemetry event types used to represent recorded activities.
- [Event Listeners and Tracking](Event-Listeners-and-Tracking) — How the plugin receives and processes BlueJ events.
- [Telemetry Management](Telemetry-Management) — Storage and calculation of recorded telemetry.
- [Data Export and Reporting](Data-Export-and-Reporting) — How JSON and PDF reports are generated.
- [Testing](Testing) — Unit tests and testing of the plugin's functionality.

## Setup and Installation

Instructions for building, installing, and using the extension are available in the [Project README](https://github.com/nirv-exe/bluej-telemetry-plugin/blob/main/README.md).

The project uses Java 21, Maven, and the BlueJ Extensions API.

## JavaDoc Documentation

JavaDoc comments are included in the project's Java source files to explain the classes, fields, constructors, and methods.

To generate the HTML API documentation locally, run:

`mvn javadoc:javadoc`

The generated documentation can then be opened from `target/reports/apidocs/index.html`.

## Demonstration Video
[COMP 3607   Group 7 Demonstration Video](https://youtu.be/lVNixiWgV2A)
