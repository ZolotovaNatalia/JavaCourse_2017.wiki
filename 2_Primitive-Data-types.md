### Definition of variables
Programmers work by manipulating data placed in memory. The data can be numbers, text, objects, pointers to other memory areas, and more besides. The data is given a name, so that it can be re-called whenever it is need. The name, and its value, is known as a Variable. 
Since Java is a strongly typed language, each variable should have a type.

### Numbers
In Java You can store a number in different ways. Whole numbers such as 1, 3, 10, 12, etc, are stored using the **byte**, **shor**, **int** or **long** variable. (The int stands for integer.) Floating point numbers like 8.4, 10.5, 12.8, etc, are stored using the **double** or **float** variable. You do the storing with an equals sign ( = ). 

Example: 
```java
int number1 = 10;
long number2 = 100;
double number3 = 10.45;
float number4 = 13.78;
```
All these types differ from each other by possible values and reserved area allocated in memory. 

<md-table-container>
  <table md-table>
    <thead md-head>
      <tr md-row>
        <th md-column>Type</th>
        <th md-column>Size</th>
        <th md-column>Range of values that can be stored)</th>
        </tr>
    </thead>
    <tbody md-body>
      <tr md-row >
        <td md-cell>byte</td>
        <td md-cell>1 byte</td>
        <td md-cell>−128 to 127</td>
      </tr>
      <tr md-row >
        <td md-cell>short</td>
        <td md-cell>2 bytes</td>
        <td md-cell>−32768 to 32767</td>
      </tr>
      <tr md-row >
        <td md-cell>int</td>
        <td md-cell>4 bytes</td>
        <td md-cell>−2,147,483,648 to 2,147,483,647</td>
      </tr>
      <tr md-row >
        <td md-cell>long</td>
        <td md-cell>8 bytes</td>
        <td md-cell>9,223,372,036,854,775,808 to 9,223,372,036,854,755,807</td>
      </tr>
      <tr md-row >
        <td md-cell>float</td>
        <td md-cell>4 bytes</td>
        <td md-cell>3.4e−038 to 3.4e+038</td>
      </tr>
      <tr md-row >
        <td md-cell>double</td>
        <td md-cell>8 bytes</td>
        <td md-cell>1.7e−308 to 1.7e+038</td>
      </tr>
    </tbody>
  </table>
</md-table-container>




