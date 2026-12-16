# Ex.No:5(D) THREAD PRIORITY

## QUESTION:
Write a Java program to implement a extending thread class

## AIM:
To write a Java program that demonstrates multithreading by creating a user-defined thread class that extends Thread and executes its own run() method.

## ALGORITHM :
1. Create a class MyThread that extends the Thread class.

2. Override the run() method to print numbers from 1 to 5.

3. In the main() method: Print a message indicating the main thread execution.

4. Create an instance of MyThread.

5. Call the start() method to begin execution in a separate thread.

6. Allow the thread to run independently from the main thread.





## PROGRAM:
```
/*
Program to implement a Thread Priority Concept using Java
Developed by: Anand K
RegisterNumber: 212224040022
*/
```

## SOURCE CODE:
```java
public class MyThread extends Thread {
    public void run() {
        for (int i = 1; i <= 5; i++) {
            System.out.println("Thread: " + i);
        }
       
    }

    public static void main(String[] args) {
        System.out.println("Main thread finished");
        MyThread t = new MyThread();
        t.start();
    }
}
```


## OUTPUT:

![Output](output.png)

## RESULT:

Therefore the program successfully creates a separate thread by extending Thread and executes the overridden run() method.
