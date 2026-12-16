# Ex.No:2(E) ACCESS MODIFIERS

## QUESTION:
Create a class Employee with method display(). Inside display(), return the current object using this. Create another method that calls display().printName()


## AIM:
To create an Employee class where the display() method returns the current object using this, and demonstrate method chaining by calling display().printName().

## ALGORITHM :
1. Create a class Employee with a variable name.

2. Write a method setName(String name) to assign the value to this.name.

3. Write a method display() that returns the current object using return this;.

4. Write a method printName() to print the employee name.

5. In the main() method of class prog, read the employee name from the user.

6. Create an Employee object, call setName() to assign the input name, and call display().printName() to demonstrate method chaining.





## PROGRAM:
```
/*
Program to implement a Access Modifiers using Java
Developed by: Anand K
RegisterNumber: 212224040022
*/
```

## SOURCE CODE:
```java
import java.util.Scanner;

class Employee {
    String name;

    void setName(String name) {
        this.name = name;  
    }

    Employee display() {
        return this;  
    }

    void printName() {
        System.out.println("Employee Name: " + name);
    }
}

class prog {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String inputName = scanner.nextLine();

        Employee emp = new Employee();
        emp.setName(inputName);
        emp.display().printName();  
    }
}
```


## OUTPUT:

![Output](output.png)


## RESULT:

Therefore the program successfully returns the current object using this inside the display() method.
