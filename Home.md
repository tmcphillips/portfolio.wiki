# Overview of the code and project samples

This page highlights a number of projects I have had the pleasure of working in recent years.
It includes brief descriptions of the projects, samples of code and other artifacts I 
contributed to the projects, and explanations of these samples in the context of the projects.

***

### SKOPE - Web access to paleoclimate models and datasets

***

### YesWorkflow - Provenance declaration and query capabilities for conventional scripts

Artifact | Type | Language | Description
---------|------|----------|------------
[**LanguageModel.java**](https://github.com/yesworkflow-org/yw-prototypes/blob/master/src/main/java/org/yesworkflow/LanguageModel.java) | source code | Java | Class representing the variations in programming languages supported by YesWorkflow.  Enables YesWorkflow to detect YW annotations in the comments in programs written in any of these languages.
[**YW.g4**](https://github.com/yesworkflow-org/yw/blob/master/src/yw-parse/YW.g4) | source code | ANTLR4 | [ANTLR](http://www.antlr.org/) grammar defining the YesWorkflow annotation language.  The ANTLR4 tool generates from this grammar C++ classes used to parse YW annotations in source code.
[*Getting Started*](https://github.com/yesworkflow-org/yw-prototypes/blob/master/README.md) | *documentation* | | *Overview of the YesWorkflow project, tutorial, and instructions for getting started with YesWorkflow.*

***

### Kurator - Scientific workflow framework for curation and cleaning biodiversity data

In the **Kurator** project (see [project wiki](http://wiki.datakurator.org/wiki/)) I helped implement a new scientific workflow specification language for cleaning and integrating biodiversity data, along with a dataflow engine for enacting these workflows using Akka-based actors written in Python or Java.

Artifact | Type | Language | Description
---------|------|----------|------------
[**KuratorActor.java**](https://github.com/kurator-org/kurator-akka/blob/master/src/main/java/org/kurator/akka/KuratorActor.java) | source code | Java | Base class for actors, the computational components in Kurator workflows.
[*Getting Started*](https://github.com/kurator-org/kurator-akka/blob/master/README.md) | *documentation* | | *Description of the Kurator-Akka Framework, with instructions for users and developers of actors and workflows.*


