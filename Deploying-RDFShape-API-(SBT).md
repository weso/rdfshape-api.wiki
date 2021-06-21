# Running locally with SBT

## Requirements

* RDFShape API requires [SBT](https://www.scala-sbt.org/) to be built

## Interactive mode with SBT

The way to familiarize yourself with the software is to run the `sbt` command, which will open the _sbt shell_,
and execute commands from there.

1. Clone this repository
2. Go to directory where RDFShape source code is located and execute `sbt`. After some time downloading dependencies and
   compiling the source code, the _sbt shell_ will launch if everything went right.
3. From this point, you may execute several commands from the sbt shell:
    - `run` for the API to launch and be accessible at [localhost:8080](http://localhost:8080).
    - `run --help` to see the [help menu](https://github.com/ulitol97/rdfshape-api#help-menu) with further usage
      information.

## Binary mode

The fastest way to run RDFShape is to compile the code and generate an executable file:

1. Clone this repo and run `sbt`, as seen above.
2. From the sbt shell, run `Universal/packageBin`.
3. A zip file with an executable and all the program dependencies will be created
   inside `(ProjectFolder)/target/universal`.