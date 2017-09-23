# Prerequisites

Flavour is based on TeaVM.
TeaVM does not need special installation, it's simply available on Maven Central and Bintray, 
so you should simply provide proper dependencies in your `pom.xml`.
The only optional thing your may want is to get TeaVM supported in IDE.
A section below describes how to install TeaVM plugin in IDEA.

Flavour uses Maven as a build system, and it's the only official option, since TeaVM only supports Maven 
(but there may be 3rd party plugins for Gradle).

Of course you need JDK 8+ installed.


# Installing TeaVM

Open *Settings -> Plugins -> Browse repositories...* and pick TeaVM plugin from the list.

After plugin installed, you can enable experimental compiler daemon which speeds up recompilation speed. 
To to so, go to *Settings* -> *Build, Execution, Deployment* -> *Compiler* -> *TeaVM compiler* 
and enable *use build daemon* and *incremental build* flags.

Using TeaVM plugin for IDEA, you won't need to run Maven each time to rebuild JavaScript.
Standard *Build Project* button will rebuild JavaScript as soon as Java compiler completes its work.


# Creating a first project

Run the command provided below:

```
mvn archetype:generate \
  -DarchetypeGroupId=org.teavm.flavour \
  -DarchetypeArtifactId=teavm-flavour-application \
  -DarchetypeVersion=0.1.0
```

This should generate a new minimal Flavour application.

You can build the generated project as usual by `mvn package`.
After successful build you should be able to open `target/hello-1.0-SNAPSHOT/index.html` in your browser.


# Learning by example

While reading this manual, you may want to see code samples which use corresponding concepts.
The easiest way to get these samples is to get Flavour example project.
Clone Flavour source

```
git clone https://github.com/konsoletyper/teavm-flavour.git
```

and import the project into your IDE.
You should get **example** module among the others.
Look at the code while learning Flavour, this hopefully makes understanding much better.
To run the example, you should first configure it.
Go to `example/src/main/webapp/WEB-INF` and create `config.properties` file with the following content:

```
hsqldb.file=<path-to-some-empty-directory>
```

To run the example, build Flavour

```
mvn install
```

You should get resulting file `example/target/teavm-flavour-example-SNAPSHOT.war`.
Deploy it in any servlet container (Tomcat, for example) and open in the browser.

Another examples are:

 * [Minesweeper](https://github.com/konsoletyper/teavm-flavour-minesweeper)
 * [TodoMVC](https://github.com/konsoletyper/teavm-flavour-examples-todomvc) application written in Kotlin.
