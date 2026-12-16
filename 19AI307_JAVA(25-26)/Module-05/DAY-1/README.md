# Ex.No:5(A) INPUTSTREAMREADER 

## QUESTION:
Write a program to demonstrate chaining of streams (BufferedReader on top of InputStreamReader on top of System.in)

## AIM:
To write a Java program that demonstrates stream chaining by placing a BufferedReader on top of an InputStreamReader, which in turn wraps System.in, and then reading user input using this chained stream.

## ALGORITHM :
1. Create a BufferedReader object by chaining: System.in → InputStreamReader → BufferedReader.

2. Inside a try block, use readLine() to read the user's name.

3. Use readLine() again to read the user's age.

4. Print the collected details.

5. Catch any IOException and display an appropriate error message.



## PROGRAM:
```
/*
Program to implement a InputStreamReader using Java
Developed by: Anand K
RegisterNumber: 212224040022
*/
```

## SOURCE CODE:
```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;

public class ChainingStreamsExample {
    public static void main(String[] args) {
        // Chaining: System.in -> InputStreamReader -> BufferedReader
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        try {
            String name = br.readLine();
            String age = br.readLine();
            System.out.println("--- User Details ---");
            System.out.println("Name: " + name);
            System.out.println("Age: " + age);
        } catch (IOException e) {
            System.out.println("An error occurred: " + e.getMessage());
        }
    }
}
```


## OUTPUT:

![Output](output.png)


## RESULT:

Therefore the program successfully demonstrates chaining of input streams by reading user data through a BufferedReader wrapped over an InputStreamReader.
