## Introduction into Java
Java is a computer programming language. It is intended to let application developers "write once, run anywhere". This means, that Java applications can run on any platform where Java Virtual Machine is installed.  
As of 2016, Java is one of the most popular programming languages in use, with a reported 9 million developers.

### History
JAVA was developed by Sun Microsystems Inc in 1991, later acquired by Oracle Corporation. It was conceived by James Gosling and Patrick Naughton. Java was originally designed for interactive television, but it was too advanced for the digital cable television industry at the time. Gosling designed Java with a C/C++-style syntax that system and application programmers would find familiar.

For more information see here : [Java Programming Language](https://en.wikipedia.org/wiki/Java_(programming_language))

### The main goals, that were achived in the creation of the Java language::
1. Simplicity
2. Compatibility: Java code that is written on one machine can run on another machine. The platform independent byte code can be carried to any platform for execution that makes java code portable.
3. Multithreading : Java supports multithreading. It enables a program to perform several tasks simultaneously.

### The Java Virtual Machine
Java is platform independent. This means that it will run on just about any operating system. So whether your computer runs Windows, Linux, Mac OS, it's all the same to Java! The reason it can run on any operating system is because of the Java Virtual Machine. The Virtual Machine is a program that processes all your code correctly. So you need to install this program (Virtual Machine) before you can run any Java code.
Java is owned by a company called Oracle, so you need to head over to Oracle's website to get the Java Virtual Machine, also known as the Java Runtime Environment (JRE). This will help you to run Java programs, but not develop them. Since, we want to create our own applications, we need the Java Software Development Kit as well. It includes tools useful for developing and testing programs written in the Java programming language and running on the Java platform.

Oracle provides JDK, that includes the JRE, so you do not have to download both separately.
To download it go here : [JDK ](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html). 

After downloading you need to install JDK. If you use Windows, just execute .exe file and follow the instructions.

Then, you have to determine environment variable. You can find how to set environment variable here : [Environment Variables](https://www.java.com/en/download/help/path.xml).
In the system variables create JAVA_HOME and set the path to the jdk (for example: C:\Program Files\Java\jdk1.8.0_91) and add this variable to the PATH variable : %JAVA_HOME%\bin. 
This is it. Now you can open the command line at write your first program.



