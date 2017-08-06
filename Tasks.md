# Task 1: Echo

Echo is a simple program that reads the input arguments and prints them concatenated to the console, e.g.:

`java -classpath bin Echo hello world`

should print

`hello world`

This simple task covers concepts introduced in lecture 1-3:
* using variables
* using loops
* printing outputs to the console

However it will also teach you how to
* read input arguments
* compile and execute your application
* organize your project

## Preperation

For this task I want you to step back and write the program solely with a simple editor of your choise.
This is necessary in order to learn how the compiling and execution process works.

Before you start, please create these two folders in your project's root directory: src and bin.
The first one should contain your source files and the second one your generated class files (bin stands for binaries).
Then you can start coding.

After you finished, you can start to compile and execute your code.
However, I recommend to compile the code as early as possible to find and fix compile errors right away.

## Accessing the input arguments

If you don't know yet, you can access the input arguments of your program by reading the array passed to your main method:
```java
public static void main(String[] args) {
   String firstArgument = args[0]
```
Usually, you should not access the array without checking its length before since you might get an `ArrayIndexOutOfBoundsException`. However, you won't need it in this exercise.

## Compilation and execution

```bash
# assuming you are in your projects root directory and your class with the main-method is called Echo.java
javac -sourcepath ./src -d ./bin src/Echo.java
```
If everything works fine, you should see no further messages and the bin directory should contain the class file.
The class file is the output of the compilation process and is written in the java byte code language which
can be understood by the JVM.

The `-sourcepath` option tells javac where to find the dependencies of your program (other source files). The `-d` determines the target directory in which the compilation output should be stored to. The last argument(s) are the source files you want to compile now. In most cases it is enough to compile the entry point of your application. All of its dependencies will be compiled automatically. For further information about the options, you can type `java` without any options. This will cause the help page to be printed out to the console.

To execute your program, type
```bash
# assuming you are in your projects root directory
java -classpath bin Echo hello world
```
The `-classpath` option will tell java where it can find the class files - the compilation results of the previous step. In this case they lie in the `bin` directory. The next argument `Echo` is the name of the class containing the main-method. The remaining arguments are forwarded to you application as input arguments.


You can find the solution to this task here: https://github.com/ZolotovaNatalia/JavaCourse_2017/tree/master/lecture1/tasks/echo