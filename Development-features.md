# Project organisation

The project is build on Xcode 9 and language is Swift 4.0, every non compliant Swift code won't be considered for commit.

Main classes:
* SquareButton.swift
* ViewController.swift
* Square.swift
* ConwayGame.swift

## SquareButton

Extends UIButton,contains properties of a UIButton, in case it is a single cell into game space and can be changed depending its state. Contains a reference to class Square.
On method change we change its collor and the reference state of square depending on the condition if active or not.

## Square

Is a single class with a point to row and col in the space and if its active or not. When it changes the cell turns to white or black.

## ViewController

The view are hooked to game view and controls every action in the game, responsible for getting the model data and put into screen.
Its main properties are these

* @IBOutlet weak var scrollView: UIScrollView!
Reference to scrollview
* @IBOutlet weak var movesLabel: UILabel!
Reference to generations counter
* @IBOutlet weak var myView: UIView!    
Reference to view inside scrollview
* var gameLogic:ConwayGame?
Reference to game logic containing the world space
* @IBOutlet weak var controlButton: UISwitch!  
Start pause button
* var timer:Timer?
Thread responsible for triggering the generations calculus.    
* var squareButtons:[SquareButton] = []
References all buttons in the screen uses the same pointers inside Game world space. Its a unidimensional array, inside Game is bidimensional.

## ConwayGame

Model game inside it we have methods for putting new values in current generation and important methods for calculation of next.

Main attributes
1. world: [[SquareButton]] = []
Bidimensional array with every cell in the game.
1. generations: Int = 0    
Generations counter.
1. nextGeneration: [(Int,Int)] = []
Array containing the next generation to be in game.
1. currentGeneration: [(Int,Int)] = []
Array containing the current generation to be in game in the current generation.
1. generationsHistory: [String]
A historic of last N generations for comparison with current, if there are any equals to current in historic game stops.
1. gameStatus:GameStatus?
Game status allowed which changes according game evolution.
* RUNNING
* STOPPED
* STABLE
* OVER
* PAUSED