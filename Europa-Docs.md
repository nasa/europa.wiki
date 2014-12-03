# This page provides in-depth documentation on understanding and using EUROPA.

# EUROPA Documentation

If you don't know where to start, or just want a quick overview of how to use EUROPA, take a look at the [EUROPA Quick Start](Quick-Start.md).  You can also find an overview of the EUROPA framework and philosophy at [Europa Background](Europa-Background.md).

### Architecture

- [Overview](Architecture-Overview.md)
- Propagation Services
- Plan Database Services
- Modeling Services
- Problem Solving Services
- Ancillary Modules

### Development Tools

- [How to embed EUROPA in an application](EmbeddingEUROPA.md)
- [makeproject](Makeproject-Page.md):  Automatically create all the pieces for a new project.
- EUROPA UI Options:
    - [Eclipse Plugin (SWT)](EclipseIDE.md):  Edit NDDL, view schema, configure and run solver, and view solution details, all from within your Eclipse IDE.
    - [Java PSUI (Swing)](PSUI-Docs.md): View schema, configure and run solver, interact with EUROPA, and view solution details from a plain Java UI.
    - [Java UI (Swing, deprecated)](SwingUI.md): another set of Java UI components, currently being merged with PSUI.
- Low-level debugging:
    - [EUROPA Logging](Debug-Output-Management.md)
    - Timelines
    - The Token Network
    - The Constraint Network
    - Metric Resources
    - Common Debugging Scenarios

### EUROPA Components

- API [is the Client API and the recommended way to embed EUROPA into and application.  This interface is also available in Java (we use [http://www.swig.org SWIG](PSEngine]) to do the mapping automatically).
    - Listeners
        - Adding a Listener
    - [Calling your custom C++ code from Java](Cwith-Java.md)
    - Doxygen documentation for all the EUROPA classes can be found [here](https://babelfish.arc.nasa.gov/trac/europa/doxygen/).
- NDDL:
    - [NDDL Language Reference](NDDL-Reference.md)
    - [Complete NDDL Grammar](http://code.google.com/p/europa-pso/source/browse/PLASMA/trunk/src/PLASMA/NDDL/base/antlr/NDDL3.g)
- Constraints:
    - [Constraint Library Reference](Constraint-Library-Reference.md)
    - [Example: Adding a Constraint](Custom-Constraints.md)
- Resources:
    - [How to Use and Configure Resources](Europa-Resources.md)
    - [Notes on Using Resource Search Operators](Resource-Search-Notes.md)
    - [Example: Customizing Profile to Fake a Unary State Resource](State-Resource-Example.md)
- Solver:
    - [Built-in Solver Description](Solver-Reference.md)
    - [Built-in Solver Configuration](Planner-Cfg.md)
    - [Extending the built-in Solver](Solver-Extensions.md)
    - [Building your own Solver](Building-Own-Solver.md)


### Miscellaneous

- [Glossary](Doc-Glossary.md)
- [References](Doc-References.md)
- [EUROPA Publications](Europa-Publications.md)
