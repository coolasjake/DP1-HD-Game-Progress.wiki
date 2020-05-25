Test Driven Development  (TDD) is a fundamental agile tool, commonly used by software developers. There exists three commonly accepted forms of TDD: Unit Testing, Integration Testing, and Functional Testing. These three forms should be prioritised as such:
![Test Pyramid](https://user-images.githubusercontent.com/61999686/82773691-0088e800-9e86-11ea-806e-eb36588188df.png)

**Unit Testing** focuses on testing individual modules in complete isolation, **Integration Testing** checks whether modules are interacting as desired, and **Functional Testing** tests a portion of functionality in a system. For more information on this topic, refer to [9.1 Test-Driven Development](https://drive.google.com/open?id=1POPdJvFsRPl7t2BNdIkFBIouZE7FvRXI).

Generally speaking, the more traditional benefits of TDD were not experienced by the team. This is because TDD was not implemented from the start of the project as it needs to be in order to have its effects. TDD was researched and attempted later in the project, requiring drastic change in workflow. Because of the outweighing detrimental effects of completely renovating our workflow, the team was unable to fully implement a more traditional TDD system. Having said this, we still managed to setup a basic TDD workflow which still proved useful to the team. 

The following outlines the different ways we implemented TDD in our project.
## Unit Testing
The team set up **Unit Testing** in **Unity** rather than **Visual Studio** like we did in the **Battleships**. Such was achieved by doing the following:
1. Create edit mode test folder in Project Assets
2. Create C# test script for “pass” and “fail”
3. Open Test Runner Window, hit run
4. Update code in “pass” and “fail” to pass and fail respectively
5. Open Test Runner Window, hit run

![Unit Tests](https://user-images.githubusercontent.com/61999686/82775405-f9b0a400-9e8a-11ea-9593-b26ccd4fbceb.png)

The team did not use **Unit Testing** very much, rather we all just familiarised ourselves with how to set it up so that we can all do so in future projects. **Unit Tests** need to be implemented as the project proceeds or before code is implemented. They are otherwise extremely time consuming and confusing if done post production. 

## Integration Testing 
As with all game development environments, it is essential for elements to work together. Some examples of this include:
* Object interacting with Scene
* Scripts applied to Objects 
* Assets applied to Objects
* Assets working with Scripts 
* Objects interacting with Objects
* Objects interacting with Planes

**Unit Testing** is not an ideal tool for testing interaction between elements as it only handles single tasks. In order to achieve **Integration Testing**, the team created test environments to run simulations in on **Unity**. Most of these were done locally on team member's devices.

![local repositories](https://user-images.githubusercontent.com/61999686/82776822-9117f600-9e8f-11ea-9763-da0dc4773eb0.png)

![example](https://user-images.githubusercontent.com/61999686/82776956-f4a22380-9e8f-11ea-9e21-1587ce03b066.png)

![example](https://user-images.githubusercontent.com/61999686/82776968-fcfa5e80-9e8f-11ea-878e-eb02a0af274f.png)

## Functional Testing
A lot of bugs and issues are not possible to identify until the entire game is compiled and played by a test user. Such can be described as **Functional Testing**. The team ran this style of testing by using **Unity**'s in built game play function. Additionally, we had our product owner test play the game with no previous interaction with the environment/game play at the end of the first iteration. This was useful in identifying player inconveniences that otherwise may not have been identified by the development team. 

![Unity Game play](https://user-images.githubusercontent.com/61999686/82777902-f9b4a200-9e92-11ea-85c1-fa58feb9cdf2.png)
