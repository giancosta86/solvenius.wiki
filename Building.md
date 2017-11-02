## Introduction

Solvenius now supports a semi-automatic build process via Gradle.

To build the web app:

> gradle build

## Tasks

* **cleanOutput**: deletes both *app.js* and the *build* subdirectory, without removing the Elm-related files downloaded into *elm-stuff*

* **clean**: removes every non-source artifact

* **compileElm**: compiles the Elm source files into *app.js*

* **buildWebArchive**: builds the zip file containing all the web app files

* **build**: now just depends on **buildWebArchive**, but it's a short and standard name


## Deploying the web app

To deploy the web app:

1. Ensure you run:

   > gradle cleanOutput build

1. Move the zip file within *build* to another directory

1. In the project directory, run:

   > git checkout gh-pages

1. Delete everything except .git and .gitignore

1. Extract the zip file and copy its entries into the project directory

1. Commit and push gh-pages