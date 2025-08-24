# The game of set

Team Members: 
Irene Gallini, Caeli Rieger, Shahd Zahaykeh

Project description:
To run the game, users must have Java 17 or Java 21 installed, as well as the KiltGraphics library, which is used to render the graphical interface. Once the project files are downloaded and compiled, running the GameOfSet class will open a window displaying the game board. The user can then begin interacting with the cards by clicking to select them and form potential sets. 

To play Set you are trying to make a set of three cards in which all three cards fully agree or fully disagree on each of the four characteristics. For example, three green cards, that are all ovals, but each have a different fill and number of figures, would be a correct guess. But if two cards were green and the other was red, it would be incorrect. When the player selects the third card, it is automatically registered as a guess. Correct guesses remove the cards from the board but incorrect guesses do not. 

The game starts with a layout of 12 cards, but sometimes there might not be any valid sets available right away. To handle this, we included a refresh button that clears the current board and deals a new set of cards. However, using the refresh button also resets the counters for correct guesses and mistakes, which might be confusing or frustrating for users.

There are a few limitations in the current version of the software. Right now, the game isn’t accessible to blind or colorblind players since it relies heavily on visual features like color. It also assumes that players can use a mouse or touchpad, which could make it hard or impossible for someone using assistive technology or with limited mobility to play.

The design of this project raises important questions about accessibility and inclusion in software development. Although it is a simple game, its reliance on sight and motor control highlights how unintentional design choices can exclude users with disabilities. One possible improvement would be to add a distinguishing symbol to indicate the card's color. 


