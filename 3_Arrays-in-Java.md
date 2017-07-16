### What is an Array?
So far, you have been working with variables that keep only one value. The integer variables you have set up have held only one number, and the string variables just one long string of text. An array is a way to hold more than one value at a time. It's like a list of items. Think of an array as the columns in a table. You can have a table with only one column, or lots of them. The data held in a single-list array might look like this:

|   | Array Values |
|---|--------------|
| 0 | 12           |
| 1 | 100          |
| 2 | 5            |
| 3 | 238          |
| 4 | 45           |
| 5 | 89           |

Arrays have a position number for each row. The positions in an array start at 0 and go up sequentially. Each position in the array can then hold a value. In the table above array position 0 is holding a value of 12, array position 1 is holding a value of 100, position 2 has a value of 2, and so on.

To set up an array of number like that in the table above, you have to tell Java what kind of data is going in to your array (integers, strings, boolean values, etc). Then you give a name to your array and using a keyword ```new``` set up a new array object. In between the square brackets you need to determine the size of the array, also called length of the array, that shows Java how many elements should be there:

```java 
int[ ] myArray = new int[6];
```

So we are telling Java to set up an array with 6 positions in it. After this line is executed, Java will assign default values for the array. Because we've set up an integer array, the default values for all 6 positions will be zero ( 0 ).

To assign values to the various positions in an array, you do it in the normal way:

```java 
myArray[0] = 12;
```

Here, a value of 12 is being assigned to position 0 in the array called myArray. Again, the square brackets are used to refer to each position. If you want to assign a value of 100 to array position 1, the code would be this:

```java 
myArray[1] = 100;
```

And to assign a value of 5 to array position 2, it's this:

```java 
myArray[2] = 5;
```

Don't forget, because **arrays start at 0**, the third position in an array has the index number 2.

If you know what values are going to be in the array, you can set them up like this instead:

```java
int[ ] myArray= { 12, 100, 5, 238};
```

This method of setting up an array uses curly brackets after the equals sign. In between the curly brackets, you type out the values that the array will hold. But this is just for data types of int values, string, and char values. Otherwise, you need the new keyword. So, having a string array you can do this:

```java
String[ ] stringArray = {"One", "Two", "Three", "Four" };
```

But for boolean array only this:

```java 
boolean[ ] booleanArray= new boolean[ ] {false, true, false, true};
```

To get at the values held in your array, you type the name of the array followed by an array position(index of element) in square brackets. Like this:

```java 
System.out.println( myArray[2] );
```

The above code will print out whatever value is held at array position 2 in the array called myArray.

To see print how many elements in the array you can use property ``` length ```, that every array in Java has:

```java 
System.out.println(myArray.length);
```

Let's make some practice!

Create a new project in Eclipse and create class in it with any name you like, for example, MyFirstArray. Add a main method in this class and create an array myFirstArray with elements of any type you like: integer, double, String, char or boolean. Fill the array with elements and print them in console one by one or all together.

For example:

```java
public class MyFirstArray {
        public static void main(String[] args) {
		double[] myFirstArray = new double[5];
		myFirstArray[0] = 0.56;
		myFirstArray[1] = 1.35;
		myFirstArray[2] = 2.09;
		myFirstArray[3] = 3.123;
		myFirstArray[4] = 4.45;
		
		System.out.println(myFirstArray);
		System.out.println(myFirstArray[0]);
		System.out.println(myFirstArray[3]);
		System.out.println(myFirstArray[4]);
                System.out.println(myFirstArray.length);
	}
}
```

Also print out the element with index out of range of the array and see what happens. Think about why.
For example:

```java 
System.out.println(myFirstArray[5]);
```
Create another array of another type and don't fill the last element. Print it out and see what value has the last element depending on the type. For example, the array is of 5 String elements, filled only 4 of them and we print out the 5'th element (index 4):
```java
System.out.println(stringArray [4]);
```