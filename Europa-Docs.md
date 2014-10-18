# This page provides in-depth documentation on understanding and using EUROPA.

# EUROPA Documentation

If you don't know where to start, or just want a quick overview of how to use EUROPA, take a look at the [[Quick Start|EUROPA Quick Start]].  You can also find an overview of the EUROPA framework and philosophy at [[Europa Background|Europa Background]].

### Architecture

- [[Architecture Overview|Overview]]
- Propagation Services
- Plan Database Services
- Modeling Services
- Problem Solving Services
- Ancillary Modules

### Development Tools

- [How to embed EUROPA in an application](EmbeddingEUROPA)
- [[Makeproject Page|makeproject]]:  Automatically create all the pieces for a new project.
- EUROPA UI Options:
- [Eclipse Plugin (SWT)](EclipseIDE):  Edit NDDL, view schema, configure and run solver, and view solution details, all from within your Eclipse IDE.
- [Java PSUI (Swing)](PSUIDocs): View schema, configure and run solver, interact with EUROPA, and view solution details from a plain Java UI.
- [Java UI (Swing, deprecated)](SwingUI): another set of Java UI components, currently being merged with PSUI.
- Low-level debugging:
- [[Debug Output Management|EUROPA Logging]]
- Timelines
- The Token Network
- The Constraint Network
- Metric Resources
- Common Debugging Scenarios

### EUROPA Components

- API
- [is the Client API and the recommended way to embed EUROPA into and application.  This interface is also available in Java (we use [http://www.swig.org SWIG](PSEngine]) to do the mapping automatically).
- Listeners
- Adding a Listener
- [[Cwith Java|Calling your custom C++ code from Java]]
- Doxygen documentation for all the EUROPA classes can be found [here](https://babelfish.arc.nasa.gov/trac/europa/doxygen/).
- NDDL:
- [NDDL Language Reference](NDDLReference)
- [Complete NDDL Grammar](http://code.google.com/p/europa-pso/source/browse/PLASMA/trunk/src/PLASMA/NDDL/base/antlr/NDDL3.g)
- Constraints:
- [[Constraint Library Reference|Constraint Library Reference]]
- [[Custom Constraints|Example: Adding a Constraint]]
- Resources:
- [[Europa Resources|How to Use and Configure Resources]]
- [[Resource Search Notes|Notes on Using Resource Search Operators]]
- [[State Resource Example|Example: Customizing Profile to Fake a Unary State Resource]]
- Solver:
- [[Solver Reference|Built-in Solver Description]]
- [[Planner Cfg|Built-in Solver Configuration]]
- [[Solver Extensions|Extending the built-in Solver]]
- [[Building Own Solver|Building your own Solver]]


### Miscellaneous

- [[Doc Glossary|Glossary]]
- [[Doc References|References]]
- [[Europa Publications|EUROPA Publications]]