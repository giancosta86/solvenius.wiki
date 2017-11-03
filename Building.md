## Introduction

To compile the web application, just run:

> gradle build

## Tasks

* **cleanOutput**: deletes both *app.js* and the *build* subdirectory, without removing the Elm-related files downloaded into *elm-stuff*

* **clean**: removes every non-source artifact

* **compileElm**: compiles the Elm source files into *app.js*

* **buildWebArchive**: builds the zip file containing all the web app files

* **build**: now just depends on **buildWebArchive**, but it's a short and standard name


## Deploying the web app

To deploy the web app, just push its *master* branch.

As an interesting side-effect, the *build* directory contains a zip file providing just the minimal set of files for the web app - which can be copied, for example, into the **assets** directory of the Android app.