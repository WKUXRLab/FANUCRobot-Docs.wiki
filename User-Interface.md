## Main Menu

The Main Menu consist of 4 Parts:
- [Start](#Start)
- [Options](#Options)
- [Select Level](#Select_Level)
- [Quit](#Quit)

![](https://github.com/WKUXRLab/FANUCRobot-Docs/blob/main/Images/MRTK_example_hand.png)

### Start
First Submenu, appears by default at the beginning of the project.

The Start menu contains all the other options for the submenus

But it also has the script __swtich__ which allow to define the next scene to be loaded. The switch script is called once the first button of the Start submenu is pressed

### Options

The options menu are used to adjust the volume and the grabbable teach pendant.
Right now there are 2 ways for the teach pendant to be used with hand tracking:

- Attached to the hand (by default)

- Grabbable (user grabs the teach pendant )


### Select Level

Although there are more than 15 playable levels. Only a few of them are accessible through the level selector.
This is intentional to prevent confusion with the amount of levels and their name. It also prevents the user to skip related sections of the different levels.

The main 6 levels are shown in the level selector and each level is loaded using the __switch__ script once the user presses that button

#### Sandbox Level

There is an additional level that contains all the functionalities of the training levels without the time constrains and Guy. This game mode is intended to allow the player to practice with the robot functionalities as much as they want without any pressure or distractions.

### Quit

The Quit menu only asks the player if they are sure they want to quit the game.

If yes, the game exits but if no it just goes back to the start submenu

### General Functionality of Menu

All the submenus belong to a different parent inside the MenuProto object.

The script __Disable__ takes care of disabling different submenus of the menu and enabling other ones.

It includes a delay between submenus to make sure the player does not press a button by accident. The delay is called __Wait__ and it is technically a submenu but does not contain any buttons or interactable objects.

The Script __FollowMeToggle__ allows the UI to follow the player, though it appears from the bottom and could be hard to reach. Which is why it is disabled by default.

## Quizzes
Works for MRTK and should work with regular UI menu as well. (Just needs GameObjects which act like buttons to assign the methods to on click / press.)

![](https://github.com/WKUXRLab/FANUCRobot-Docs/blob/main/Images/Menu_2.png)

The Required Inputs for The script to work are:
|__Class__|__Parameters__|__Description__|
|:---|---|---:|
|Menu_2|Next Scene|The name of the scene you would like to load once the quiz is complete|
|Menu_2|Menu Buttons|The parent object which holds all of the 4 button game objects|
|Menu_2|Good |A game object you wish to be displayed when the user gets a question correct|
|Menu_2|No| A game object you wish to be displayed when the user gets a question incorrect|
|Menu_2|Question, A, B, C, D |The game objects holding the text of the question and 4 answers, in the form of TextMeshPro|
|Menu_2|Correct Button |The correct button (only define one)|
|Menu_2|Wrong 1, Wrong 2, Wrong 3| The wrong buttons (only define three)|
|Menu_2|A Button, B Button, C Button, D Button |The positions which the buttons for the answers should display|
|Menu_2|Path Of Qs |The text file in which the questions are stored|

|__Class__|__Method__|__Description__|
|:---|---|---:|
|Menu_2|next()|Intended to be set to the Correct Button, On Press|
|Menu_2|wrong()|Intended to be set to the Wrong 1, Wrong 2, and Wrong 3 buttons, On Press|
|Menu_2|singleMenuCorrect(GameObject menu)|Hides the buttons and question text and Shows the correct answer text for a few seconds|
|Menu_2|incorrect(GameObject currentMenu)|Hides the buttons and question text and Shows the incorrect answer text for a few seconds|
|Menu_2|done(GameObject currentMenu)|Template IEnumerator which waits for 3 seconds|
|Menu_2|falsch()|Just prints false in the debug log, for testing wrong answers attach to On Press|
|Menu_2|updateQuestion()|Using the array which holds the questions, correct answers (a, b, c or d) and answers, updates the displayed text|
|Menu_2|hideQuestion()|Disables the visibility of all question text|
|Menu_2|updateQuestion()|Using the array which holds the questions, correct answers (a, b, c or d) and answers, updates the displayed text|
|Menu_2|showQuestion()|Enables the visibility of all question text|
|Menu_2|buttonCorrectSwitch()|or each correct answer case (a, b, c or d), moves the correct button (correctButton.transform.position) to the correct answer position|


## Game Menu

The game menu can be called in-game show a bunny gesture with the left hand.
Oculus SDK will recognize the gesture and will enable the game menu object.
Here the player can exit the game, resume the level or go back to the main menu

This is not the Oculus Quest 2 Menu