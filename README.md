# Numbers-and-Towers
## Relevant Context or Background Info
Skyscrapers is a logic-based puzzle game that combines the structure of a Latin square with the concept of visual perspective. The game is played on a square grid, typically ranging from 4×4 to 7×7, where each cell contains a “building” of a certain height, represented by numbers from 1 up to the grid size. The key rule is that no building height can be repeated in any row or column. Clues placed around the grid’s borders indicate the number of buildings visible from that vantage point; taller buildings block the view of shorter ones behind them. The player’s task is to use these clues, along with logical reasoning, to determine the correct height and position of every building in the grid.

The motivation for implementing this version of Skyscrapers is twofold. First, it provides an engaging way to challenge and improve a player’s logical thinking, pattern recognition, and problem-solving skills. Second, creating a playable digital version with an interactive graphical interface offers a stimulating programming challenge, involving puzzle generation, clue calculation, and validation to ensure unique solvability. By allowing players to choose their preferred grid size and difficulty level, this implementation aims to cater to a wide range of puzzle enthusiasts.

Our version integrates a mathematical twist where players must first solve a math problem in order to obtain the “clue” needed to progress in the main puzzle, this increases complexity of the game and is exciting for the user before actual game play. This feature also highlights a large core principle of computer science; which is breaking a complex problem into smaller, solvable parts that contribute to the solution of a larger problem.

## Project Objectives or Success Metrics
Most users often complain about the Skyscrapers game being too complex for the mind, hence making the experience boring and frustrating, to mitigate this; our user interface has all the bright colors and cool features like an aero plane flying across the screen to write the name of the game, a point system to purchase clues and grid answers.

The combination of mathematical reasoning and logical deduction makes the game more educational and engaging thus illustrating how computational thinking can enhance games and improve problem-solving activities.

**Success Criteria:**
- Achieved: ?%
- Failure: ?%

## Installation Instructions
The user follows the following set of instructions:
1. Create and name a file
2. Open the command line or terminal in the file you created
3. Type: `git init`
4. Type: `git clone https://gitlab.com/ru-computer-science/cs-102-project-2025/team_2`
5. Type: `javac RunApp.java`
6. Type: `java RunApp`

  After typing all this; the user is exposed to the home page and ready to sign in and play.

## Usage Instructions
- Click the “New User” button to create a username and a password.
- Once logged in; click the “User Guide” button to get insight of how the game is played.
- Click the “Start Game” button to start game play; you will be exposed to different levels of the game where you cannot proceed to the next level without finishing the previous one.

### Usage Instructions During Game Play
- Each level has a timer on your upper left corner which goes down as you play the game, try to finish the level before it reaches 00:00:00 otherwise you have lost.
- The grid is in button form where you input your solutions, the clues buttons have question marks indicating having to solve a math problem and reveal the clue.
- The clues represent the number of skyscrapers/buildings you can see from your current point of view, these skyscrapers are seen from shortest to tallest, i.e. if the clue is 1; that means you only see the tallest skyscraper.
- The skyscrapers are in heights of 1 – 4.
- After solving all clues, you can start playing by inputting the skyscraper heights into the grid buttons.
- You can use the check button to check the validity of your answers for both the clues and grid answers, if you have wrong input; you lose a life.
- The lives are displayed at the top of the screen as red hearts, a full heart represents 2 lives, therefore a life is equivalent to half a heart.
- You can purchase grid answers through points, you purchase these by inputting the numbers of the row and column of the grid button you want.
- There is a restart button that clears everything and displays a new timer, full set of lives, etc.
- The quit button allows the user to quit the entire level and go back to previous screens perhaps to read the user guide again for example.

## File Directory
https://gitlab.com/ru-computer-science/cs-102-project-2025/team_2
(This is the link to the remote GitLab repository where the project is hosted and can be accessed or cloned.)
