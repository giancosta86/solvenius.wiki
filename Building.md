## Introduction

To compile the web application, just run:

> gradle build

## Tasks

* **cleanOutput**: deletes compilation products (including *app.js*, the *build* subdirectory and the project-related output under the *elm-stuff* directory).

* **clean**: removes every non-source artifact - including files downloaded by Elm and stored in *elm-stuff*

* **compileElm**: compiles the Elm source files into *app.js*

* **buildWebArchive**: builds a zip file containing all the web app files

* **build**: now just depends on **buildWebArchive**, but it's a short and standard name

* **deployToAndroidProject**: deletes the *solvenius* asset directory in the Android project, then copies in it all the web app files. It assumes the Android project is in the *Solvenius-android* sibling project directory.


## Deploying the web app

To deploy the web app, just push its *master* branch.

