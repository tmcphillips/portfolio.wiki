This page highlights a number of projects I have had the pleasure of contributing to in recent years.
It includes brief descriptions of the projects, samples of code and other artifacts I 
authored, and explanations of these artifacts in the context of the projects.

Over half of the source files included below represent **automated tests**. Tests are critical components
of each project. They emphasize *what* the software is intended to do 
over how it does it. Automated tests serve as executable documentation of production code that is less
likely to be out of sync with the latest revision of the code.

***

### SKOPE - Web access to paleoclimate models and datasets

The [SKOPE](https://www.openskope.org/) (Synthesizing Knowledge of Past Environments) project is delivering an online resource for discovering, exploring, visualizing, and synthesizing paleoenvironmental data and models. A prototype of the application is available at https://app.openskope.org.  We are currently transitioning the SKOPE platform to technologies --including Docker, Python, Flask, Javascript, and Jupyter--conducive to deployment, extension, documentation, and long-term maintenance by members of the SKOPE user community.

Artifact | Type | Description
---------|------|------------
[raster_dataset.py](https://github.com/openskope/timeseries-service/blob/master/python/skope/src/skope/raster_dataset.py) | Python | Python module defining the `RasterDataset` class.  This class simplifies use of the GDAL libraries for reading, writing, and analyzing raster data sets, while shielding users from the challenges of correctly employing the GDAL python library.
[test_create_dataset.py](https://github.com/openskope/timeseries-service/blob/master/python/skope/tests/raster_dataset/test_create_dataset.py) | Python tests | [Pytest](https://docs.pytest.org) tests of the `RasterDataset.create()` factory method used to create new raster dataset files.
[timeseries.post.tests.js](https://github.com/openskope/timeseries-service/blob/master/javascript/__tests__/timeseries.post.tests.js) | Javascript tests | [Jest](https://jestjs.io/) tests of the timeseries-service REST microservice using POST request.  Written in Javascript, these tests can verify the behavior of the original Java implementation of the timeseries service, as well as that of the new Python (Flask) implementation of the service currently under development.  The tests also serve as examples for use in web applications that invoke either implementation of the service.
[timeseries-service/Dockerfile](https://github.com/openskope/timeseries-service/blob/master/Dockerfile) | Dockerfile | Definition of a Docker image for running the Java implementation of the timeseries microservice in production.
[Exercise_timeseries_service .ipynb](http://nbviewer.jupyter.org/github/openskope/skope-notebooks/blob/master/Exercise_timeseries_service.ipynb) | IPython | Jupyter notebook exercising the time-series service using Python. By default it employs the production time-series service at http://app.openskope.org.
[download_lbda_dataset .ipynb](http://nbviewer.jupyter.org/github/openskope/skope-notebooks/blob/master/download_lbda_v2_dataset_from_noaa.ipynb) | IPython | Jupyter notebook that downloads the original Palmer Modified Drought Index (PMDI) variable of the Living Blended Drought Product (LBDP) dataset from the public data repository hosted by NOAA. Analyzes the downloaded data and metadata, revealing the distribution of dataset values.
[Timeseries-Service README](https://github.com/openskope/timeseries-service/blob/master/README.md) | Documentation | Instructions for deploying the Java implementation of the timeseries service, and for querying the service from other applications.
***

### YesWorkflow - Workflow annotation and provenance support for scripts

I am the primary developer of the **YesWorkflow** (YW) toolkit.  YesWorkflow aims to provide a number of the benefits of using a scientific workflow management system without having to rewrite scripts and other scientific software.  Rather than re-implement code so that it can be executed and managed by a workflow engine, a YesWorkflow user simply adds special YesWorkflow comments to existing scripts. These comments declare how data is used and results produced, step by step, by the script. The YesWorkflow tools interpret the YW comments and produce graphical output that reveals the stages of computation and the flow of data in the script.  There is a working prototype written in Java ([yw-prototypes](https://github.com/yesworkflow-org/yw-prototypes)) and a newer, production-grade C++ implementation currently in development ([yw](https://github.com/yesworkflow-org/yw)). See the [yw-prototypes/README](https://github.com/yesworkflow-org/yw-prototypes/blob/master/README.md) for an introduction to YesWorkflow and links to publications.

Artifact | Type | Description
---------|------|------------
[LanguageModel.java](https://github.com/yesworkflow-org/yw-prototypes/blob/master/src/main/java/org/yesworkflow/LanguageModel.java) | Java | Class representing the variations in programming languages supported by YesWorkflow.  Enables YesWorkflow to detect YW annotations in the comments in programs written in any of these languages.
[TestDefaultExtractor.java](https://github.com/yesworkflow-org/yw-prototypes/blob/master/src/test/java/org/yesworkflow/extract/TestDefaultExtractor.java) | Java tests | [JUnit](https://junit.org/junit4/) tests of the class used to extract YesWorkflow annotations from source code.
[YW.g4](https://github.com/yesworkflow-org/yw/blob/master/src/yw-parse/YW.g4) | ANTLR4 | [ANTLR](http://www.antlr.org/) grammar defining the YesWorkflow annotation language.  The ANTLR4 tool generates from this grammar C++ classes used to parse YW annotations in source code.
[program_block.cpp](https://github.com/yesworkflow-org/yw/blob/master/src/yw-db/program_block.cpp) | C++ | Functions that manage the ProgramBlock table in the YesWorkflow database (SQLite).  The functions employ a custom C++ library ([sqlite-db](https://github.com/yesworkflow-org/yw/tree/master/src/sqlite-db)) for interacting with SQLite.
[block_context_tests.cpp](https://github.com/yesworkflow-org/yw/blob/master/test/yw-parse-tests/block_context_tests.cpp) | C++ tests | Tests of the BlockContext class, one of several classes generated by ANTLR4 from the `YW.g4` grammar.  Although these parser classes are generated automatically, extensive testing is required to ensure that the grammar results in the desired behavior, and that changes to the grammar do not unexpectedly break current behavior.  
[yw-graph-tests.cpp](https://github.com/yesworkflow-org/yw/blob/master/test/yw-graph-tests/yw_graph_tests.cpp) | C++ tests | Tests of the WorkflowGrapher class that renders YW models as DOT for input to GraphViz. Through the use of preprocessor macros, the C++ tests in the YW project can be run using the [Microsoft unit test framework for C++](https://docs.microsoft.com/en-us/visualstudio/test/writing-unit-tests-for-c-cpp) on Windows, or the [Cpputest](https://cpputest.github.io/) framework on Linux and MacOS.
[YesWorkflow README](https://github.com/yesworkflow-org/yw-prototypes/blob/master/README.md) | Documentation | Overview of the YesWorkflow project, user tutorial, and instructions for getting started with YesWorkflow at the command line.
[try.yesworkflow.org](http://try.yesworkflow.org/) | Demo web application | Web application for experimenting with YesWorkflow features.  Includes an in-browser code editor and live visualization of YW annotations in the edited code.  Choose 'Crystals' from the drop-down menu in the upper left corner for a Python script implementing a toy workflow for collecting data from multiple samples at a beam line.
***
<!---
### Kurator - Workflow automation for curating and cleaning biodiversity data

In the **Kurator** project (see [project wiki](http://wiki.datakurator.org/wiki/)) I helped implement a new scientific workflow specification language for cleaning and integrating biodiversity data, along with a dataflow engine for enacting these workflows using Akka-based actors written in Python or Java.

Artifact | Type | Description
---------|------|------------
[KuratorActor.java](https://github.com/kurator-org/kurator-akka/blob/master/src/main/java/org/kurator/akka/KuratorActor.java) | Java | Base class for actors, the computational components in Kurator workflows.
[*KuratorAkka README*](https://github.com/kurator-org/kurator-akka/blob/master/README.md) | *documentation* | | *Description of the Kurator-Akka Framework, with instructions for users and developers of actors and workflows.*
-->

