# Ex.No:3(E) INNER CLASS

## QUESTION:
Write a Java program to create an inner class and access it from the outer class.

## AIM:
To demonstrate accessing an inner class from an outer class in Java.

## ALGORITHM :
1. Create an outer class OuterClass with a String variable name, a constructor to initialize it, and a display() method.
2. Define an inner class InnerClass inside OuterClass with a showMessage() method that accesses name.
3. Inside display(), create an object of InnerClass and call showMessage().
4. In Main.main(), read a string input from the user and create an OuterClass object.
5. Call outer.display() to invoke the inner class method.


## PROGRAM:
```
/*
Program to implement a InnerClass using Java
Developed by: Anand K
RegisterNumber: 212224040022
*/
```


## SOURCE CODE:
```java
import java.util.Scanner;

class OuterClass {
    String name;

    OuterClass(String name) {
        this.name = name;
    }

    void display() {
        InnerClass inner = new InnerClass();
        inner.showMessage();
    }

    class InnerClass {
        void showMessage() {
            System.out.println("Hello, " + name + "! This message is from the Inner Class.");
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        System.out.print("");
        String input = scanner.next();
        scanner.close();

        OuterClass outer = new OuterClass(input);
        outer.display();
    }
}
```

## OUTPUT:

![Output](output.png)

## RESULT:

The program successfully accesses and prints data from the inner class using the outer class.
