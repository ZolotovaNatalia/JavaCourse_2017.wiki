## Introduction into Java
Java is a computer programming language. It is intended to let application developers "write once, run anywhere". This means, that Java applications can run on any platform where Java Virtual Machine is installed.  
As of 2016, Java is one of the most popular programming languages in use, with a reported 9 million developers.

### History
JAVA was developed by Sun Microsystems Inc in 1995, later acquired by Oracle Corporation. It was conceived by James Gosling and Patrick Naughton. Java was originally designed for interactive television, but it was too advanced for the digital cable television industry at the time. Gosling designed Java with a C/C++-style syntax that system and application programmers would find familiar.

Possibilities of Java:
1) Desktop applications - everything that we can load from the Internet and install on our local computer
2) Web applications
3) Web services
4) Mobile applications
5) Games
6) Business solutions

For more information see here : [Java Programming Language](https://en.wikipedia.org/wiki/Java_(programming_language))

### The main goals, that were achived in the creation of the Java language::
1. Simplicity
2. Compatibility: Java code that is written on one machine can run on another machine. The platform independent byte code can be carried to any platform for execution that makes java code portable.
3. Multithreading : Java supports multithreading. It enables a program to perform several tasks simultaneously.

### The Java Virtual Machine
Java is platform independent. This means that it will run on just about any operating system. So whether your computer runs Windows, Linux, Mac OS, it's all the same to Java! The reason it can run on any operating system is because of the Java Virtual Machine. The Virtual Machine is a program that processes all your code correctly. So you need to install this program (Virtual Machine) before you can run any Java code.
Java is owned by a company called Oracle, so you need to head over to Oracle's website to get the Java Virtual Machine, also known as the Java Runtime Environment (JRE). This will help you to run Java programs, but not develop them. Since, we want to create our own applications, we need the Java Software Development Kit as well. It includes compiler, standart libraries useful for developing and testing programs written in the Java programming language and running on the Java platform.

### Install JDK and set Environment Variable
Oracle provides JDK, that includes the JRE, so you do not have to download both separately.
To download it go here : [JDK ](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html). 

After downloading you need to install JDK. If you use Windows, just execute .exe file and follow the instructions.

Then, you have to determine environment variable. You can find how to set environment variable here : [Environment Variables](https://www.java.com/en/download/help/path.xml).

In the system variables create JAVA_HOME and set the path to the jdk (for example: C:\Program Files\Java\jdk1.8.0_91) and add this variable to the PATH variable : %JAVA_HOME%\bin. 

This is it. Now you can open the command line at write your first program.

### Writing the first program "Hello, World!"
Three steps in programming:
* Create source code with the extension .java
* Compile it to transform from Java language into Java Byte Code, that is understandable to Java Virtual Machine
* Execute/Run your program

To write your first program you can use any text editor, for example NotePad. Write the following text into a new text file and save it with the name HelloWorld and .java extension:
```java
public class HelloWorld {
  public static void main(String[] args) {
     System.out.println("Hello World!");
  }
}    
```
This program prints "Hello World!"
Names for the file and for the class should be equal. In our case HelloWorld. Don't use spaces in names - it's not allowed in Java. For now, don't pay attention on what is written in the code sample. It will be explained later. 

No you need to compile your source code to transform it into Java Byte Code. This can be done, by using java compiler javac. 

Open command line and go to the directory with your source code. Type 'javac HelloWorld.java' and press Enter. No you can see, that a new file is created HelloWorld.class. This is binary file that can be executed by Java Machine. 

Now run your program by entering in the command line: java HelloWorld. You can notice that this time we use command "java". This command run JVM and loads the program into JVM. 

### Working with Eclipse IDE
Eclipse is an integrated development environment (IDE) used in computer programming, and is the most widely used Java IDE.
It consists of a source code editor, build automation tools and a debugger and has intelligent code completion. It helps developers to write their programs in fast and effective way.

For more information see here : [Eclipse IDE](https://en.wikipedia.org/wiki/Eclipse_(software))

### Download and install Eclipse IDE
You can download Eclipse IDE from the site Eclipse : [Eclipse Download](https://www.eclipse.org/downloads/eclipse-packages/). Choose the platform that you use and press Download. 

After downloading install as a normal program. If you use Windows, just execute .exe file. 

After installation, open Eclipse IDE. You can be asked to choose the Workspace. This is basically a folder, where you will keep all your programs. Choose any folder as a Workspace. If you want to change the workspace, you can change it easelly directly in the Eclipse IDE. 

Open Eclipse: 

![Eclipse IDE](https://pp.userapi.com/c840220/v840220973/e8df/tUn-pTznzR0.jpg)

In the Welcome tab you can see different tutorials that can help you to start using Eclipse IDE and create Java programs. 
Press "Create a Hello World application". On the right side you will see a tab "Welcome" with the instruction how to create your first project. 

![HelloWorld](https://pp.userapi.com/c840220/v840220973/e8e9/LQoLGifT1Y0.jpg)

But before start programming in the Eclipse, be sure that it knows which JRE to use. Go into "Windows" -> "Preferences" -> "Java" -> "Installed JREs". 

![Eclipse JRE](https://pp.userapi.com/c840220/v840220973/e8f3/gehTB8AidGA.jpg)

Here you should see the list with installed JRE. If you have here no JRE, you need to add one. 

Press "Add" -> "Standart VM" -> "Next".

In "JRE home" choose Dicrectory where your JDK locates: 

![Eclipse JDK](https://pp.userapi.com/c840220/v840220973/e904/C-230MExEzY.jpg)

Now you are ready to create your first project!

In order to make yourself comfortable with your Workspace, please close the unnecessary tabs and leave only "Package Explore" and "Welcome". 

In the Welcome tab you can find a step-by-step instruction hoe to create and run a HelloWorld Java application. In Java class HelloWorld write the code, that was described above. Run it and see that in "Hello, World!" was printed in the console tab at the bottom.

**Congratulation**! You've learnt how to configure environment for Java development, create and run your first java application in Eclipse IDE.  
