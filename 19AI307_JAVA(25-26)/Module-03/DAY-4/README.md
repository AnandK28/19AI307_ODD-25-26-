# Ex.No:3(D)    INTERFACE 

## QUESTION:
You’re developing a multi-console gaming platform that supports different controllers. Each controller has its own way of mapping buttons for actions like Jump, Shoot, and Pause.

To unify this behavior, you're asked to design a system using Java Interfaces. The interface will standardize the controls, and each controller will implement them differently.

Your Task:
Create an interface GameController with methods:

jump()
shoot()
pause()
Implement three controller types:

PlayBoxController
XCubeController
RetroFunController

## AIM:
To design a unified controller system using Java Interfaces where different gaming consoles implement their own button mappings for actions like Jump, Shoot, and Pause.

## ALGORITHM :
1. Define an interface GameController with methods :jump(),shoot(),pause()

2. Create class PlayBoxController implementing the interface and defining console-specific button actions.

3. Create class XCubeController implementing the interface with its own button mapping.

4. Create class RetroFunController implementing the interface using classic button controls.

5. In GameInputSimulator.main(), read the controller type and action from the user.

6. Create the corresponding GameController object (PlayBoxController, XCubeController, or RetroFunController) using a switch statement.

7. Call jump(), shoot(), or pause() on the controller based on the selected action.




## PROGRAM:
```
/*
Program to implement a Interface using Java
Developed by: Anand K
RegisterNumber: 212224040022
*/
```

## SOURCE CODE:
```java
import java.util.*;

interface GameController {
    void jump();
    void shoot();
    void pause();
}

class PlayBoxController implements GameController {
    public void jump() {
        System.out.println("PlayBox: Press X to Jump!");
    }
    public void shoot() {
        System.out.println("PlayBox: Press R2 to Shoot!");
    }
    public void pause() {
        System.out.println("PlayBox: Press Start to Pause.");
    }
}

class XCubeController implements GameController {
    public void jump() {
        System.out.println("X-Cube: Press A to Jump!");
    }
    public void shoot() {
        System.out.println("X-Cube: Press RT to Shoot!");
    }
    public void pause() {
        System.out.println("X-Cube: Press Menu to Pause.");
    }
}

class RetroFunController implements GameController {
    public void jump() {
        System.out.println("RetroFun: Use Up Arrow to Jump!");
    }
    public void shoot() {
        System.out.println("RetroFun: Press B to Shoot!");
    }
    public void pause() {
        System.out.println("RetroFun: Press P to Pause.");
    }
}

public class GameInputSimulator {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String controllerType = sc.nextLine().toLowerCase();
        String action = sc.nextLine().toLowerCase();

        GameController controller;

        switch (controllerType) {
            case "playbox":
                controller = new PlayBoxController();
                break;
            case "xcube":
                controller = new XCubeController();
                break;
            case "retro":
                controller = new RetroFunController();
                break;
            default:
                System.out.println("Unsupported controller!");
                return;
        }

        switch (action) {
            case "jump":
                controller.jump();
                break;
            case "shoot":
                controller.shoot();
                break;
            case "pause":
                controller.pause();
                break;
            default:
                System.out.println("Unknown action!");
        }
    }
}

```


## OUTPUT:

![Output](output.png)


## RESULT:

Therefore the program successfully unifies different gaming controllers using a common interface.
