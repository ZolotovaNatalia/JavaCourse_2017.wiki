# Task: Echo

Echo is a simple program that reads the input arguments and prints them concatenated to the console, e.g.:

`java -classpath bin Echo hello world`

should print

`hello world`

This is a simple task to teach you how to
* read input arguments
* use variables
* use foreach loops
* print outputs to the console

## Preperation

For this task I want you to step back and write the program solely with a simple editor of your choise.
This is necessary in order to learn how the compiling and execution process works.

Before you start, please create these two folders in your project's root directory: src and bin.
The first one should contain your source files and the second one your generated class files (bin stands for binaries).
Then you can start coding.

After you finished, you can start to compile and execute your code.
However, I recommend to compile the code as early as possible to find and fix compile errors right away.

## Compilation and exectuion

```bash
# assuming you are in your projects root directory and your class with the main-method is called Echo.java
javac -sourcepath ./src -d ./bin src/Echo.java
```
If everything works fine, you should see no further messages and the bin directory should contain the class file.
The class file is the output of the compilation process and is written in the java byte code language which
can be understood by the JVM.

```bash
# assuming you are in your projects root directory
java -classpath bin Echo hello world
```
This will tell the JVM to execute your program. If you don't understand what the javac and java program options mean,
you can type the name of the program without any options (e.g. `javac`).
This will cause the help page to be printed to the console.

You can find the solution to this task here: https://github.com/ZolotovaNatalia/JavaCourse_2017/tree/master/lecture1/tasks/echo