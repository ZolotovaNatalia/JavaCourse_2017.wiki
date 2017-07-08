### Definition of variables
Programmers work by manipulating data placed in memory. The data can be numbers, text, objects, pointers to other memory areas, and more besides. The data is given a name, so that it can be re-called whenever it is need. The name, and its value, is known as a Variable. 
Since Java is a strongly typed language, each variable should have a type.
You can call them almost anything you like, but there are a few rules:
* Variable names can't start with a number. So ```myVariable``` is OK, but not ```1myVariable``` . You can have numbers elsewhere in the variable name, just not at the start: ```myVariable1``` , ```my1Variable```.
* Variable names can't be the same as Java keywords. There are quite a lot of these: public, private, void, static etc. You can find the whole list here: [Java keywords](https://en.wikipedia.org/wiki/List_of_Java_keywords)
* You can't have spaces or points in your variable names. The variable declaration ```int my Variable```  will get you an error. We've used the underscore character, but it's common practise to have the first word start with a lowercase letter and the second or subsequent words in uppercase: ```myVariable```. If you put a comma in the name it is considered as a declaration of two variables : ```int my,Variable``` will create two variables ```int my``` and ```int Variable```.
* Variable names are case sensitive. So ```myVariable``` and ```Myvariableare``` are different variable names.

### Numbers
In Java You can store a number in different ways. Whole numbers such as 1, 3, 10, 12, etc, are stored using the **byte**, **shor**, **int** or **long** variable. (The int stands for integer.) Floating point numbers like 8.4, 10.5, 12.8, etc, are stored using the **double** or **float** variable. You do the storing with an equals sign ( = ). 

Example: 
```java
int number1 = 10;
long number2 = 100;
double number3 = 10.45;
float number4 = 13.78;
```
All these types differ from each other by possible values and memory that they occupy. 

| Type   | Size    | Range of values that can be stored)                    |
|--------|---------|--------------------------------------------------------|
| byte   | 1 byte  | −128 to 127                                            |
| short  | 2 bytes | −32768 to 32767                                        |
| int    | 4 bytes | −2,147,483,648 to 2,147,483,647                        |
| long   | 8 bytes | 9,223,372,036,854,775,808 to 9,223,372,036,854,755,807 |
| float  | 4 bytes | 3.4e−038 to 3.4e+038                                   |
| double | 8 bytes | 1.7e−308 to 1.7e+038                                   |


### Arithmetic Operators
Arithmetic operators refer to the standard mathematical operators: addition, subtraction, multiplication, and division. 
Assume we have two integer variable ```A = 10``` and ```B = 20```:

| Operator           | Description                                                            | Example             |
|--------------------|------------------------------------------------------------------------|---------------------|
| + (Addition)       | Adds values on either side of the operator.                            | A + B will give 30  |
| - (Subtraction)    | Subtracts right-hand operand from left-hand operand.                   | A - B will give -10 |
| * (Multiplication) | Multiplies values on either side of the operator.                      | A * B will give 200 |
| / (Division)       | Divides left-hand operand by right-hand operand.                       | B / A will give 2   |
| % (Modulus)        | Divides left-hand operand by right-hand operand and returns remainder. | B % A will give 0   |
| ++ (Increment)     | Increases the value of operand by 1.                                   | B++ gives 21        |
| -- (Decrement)     | Decreases the value of operand by 1.                                   | B-- gives 19        |

### Char and String
Char data type is used to store any character: ```char letterA = 'A' ```. 

Strings, which are widely used in Java programming, are a sequence of characters. In Java programming language, strings are treated as objects, but we will talk about it on the next lessons. For now it is enough to know how to create a variable of the type String: ```String myText = "This is a text"```.

### Boolean
This data type is used for simple flags that track true/false conditions. Boolean variable can have only two values: true or false. Default value is false. 
Example: ```boolean one = true```.

### Have fun with primitive types! 
We recommend you to play with different data types by creating variables and performing arithmetic operations with them.
You can do it in the method ```main()``` and print a result using ```System.out.println();``` that was discussed in the [first lecture](https://github.com/ZolotovaNatalia/JavaCourse_2017/wiki/1_Introduction-into-Java). 

For example: 
```
	public static void main(String[] args){
		int a = 1;
		int b = 10;
		double c = 12.59;
		double d = 15.30;
			
		System.out.println(a + b);
		System.out.println(a + d);
		System.out.println(c + d);
		
		String name = "Pater";
		int age = 10;
		System.out.println("My name is " + name + ". I have " + age + " cats.");
	}
```



