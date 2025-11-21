error id: file:///C:/DePaul/Fall2025/Homework1/hw1/src/main/scala/hw1-gameoflife.scala:trim.
file:///C:/DePaul/Fall2025/Homework1/hw1/src/main/scala/hw1-gameoflife.scala
empty definition using pc, found symbol in pc: trim.
empty definition using semanticdb
empty definition using fallback
non-local guesses:
	 -contracts/s/stripMargin/trim.
	 -s/stripMargin/trim.
	 -scala/Predef.s.stripMargin.trim.
offset: 7433
uri: file:///C:/DePaul/Fall2025/Homework1/hw1/src/main/scala/hw1-gameoflife.scala
text:
```scala
  // GENERATED
/* INSTRUCTIONS
 *
 * This first assignment makes you familiar with the Scala programming
 * language by translating Java code to Scala.
 * 
 * An overview of Scala can be found at 
 * https://docs.scala-lang.org/scala3/book/introduction.html
 * 
 * The assignment implements Conway's Game of Life, a cellular automation
 * of a zero-player game that evolves in rounds (the game's outcome is 
 * determined by the initial state of the game): 
 * https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life
 * 
 * 
 * Complete the exercises below.  For each "EXERCISE" comment, add code
 * immediately below the comment.
 *
 * Please see README.md for instructions, including compilation and testing.
 *
 * GRADING
 *
 * 1. Submissions MUST compile using SBT with UNCHANGED configuration and tests
 *    with no compilation errors.  Submissions with compilation errors will
 *    receive 0 points.  Note that refactoring the code will cause the tests to
 *    fail.
 *
 * 2. You MUST NOT edit the SBT configuration and tests.  Altering it in your
 *    submission will result in 0 points for this assignment.
 *
 * 3. You may declare auxiliary functions if you like.
 *
 * SUBMISSION
 *
 * 1. Submit this file on D2L before the deadline.
 *
 * RUBRIC
 * Total number of points: 8
 * Number of questions: 8
 * Points per exercise
 *    Exercise 1 (Blinker): 0.5
 *    Exercise 2 (Glider):  0.5
 *    Exercise 3 (print):   1.0
 *    Exercise 4 (Shape):   0.5 
 *    Exercise 5 (board):   0.5 
 *    Exercise 6 (contract):0.5 
 *    Exercise 7 (add):     1.0 
 *    Exercise 8 (step):    1.5 
 *    Bonus Exercise:       1.0
 * Code clarity and style: 2 points
 * Does not compile: 0 points
 */

import contracts.*
object GameOfLife:

  // EXERCISE 1: complete the following definition that returns
  // a Blinker shape.
  //
  // You can look up a Java implementation of this function in  
  //    src/main/java/gameoflife.java#createBlinker
  //
  // Replace ??? with your implementation  
  def createBlinker: Array[Array[Int]] = {
    // TODO: Provide definition here
   //  val shapeObj: Array[Array[Int]] = 
      Array(
      Array(0, 1, 0),
      Array(0, 1, 0),
      Array(0, 1, 0))

  }

  // EXERCISE 2: complete the following definition that returns
  // a Glider shape.
  //
  // You can look up a Java implementation of this function in  
  //    src/main/java/gameoflife.java#createGlider
  //
  // Replace ??? with your implementation  
  def createGlider: Array[Array[Int]] = {
    Array(
      Array(0, 0, 1),
      Array(1, 0, 1),
      Array(0, 1, 1))
      }
  
  
  // EXERCISE 3: complete the following definition, so that print returns a
  // string that renders the two-dimensional array `matrix` with a character
  // space for a zero entry and '#' for a non-zero entry. Every "line" in 
  // the matrix should be its own line in the string.
  //
  // You can look up a Java implementation of this function in  
  //    src/main/java/gameoflife.java#print
  //
  // Replace ??? with your implementation
  //
  // For example, the array
  //   Array(
  //     Array(1, 0, 0), 
  //     Array(1, 0, 1))
  // should result in the string
  //   "#  \n# #"
  def print(matrix: Array[Array[Int]]) : String = {
    // TODO: Provide definition here
    val result = new StringBuilder();
    for(arr <- matrix){
      for(cell <- arr){
        if cell != 0 then
          result.append(' ');
      }
      result.append("\n");
    }
    return result.toString();
  }
  
  
  // EXERCISE 4: add a contract that requires the array pattern to 
  // have at least 1 line and at least 1 column. Implement the
  // `numRows` function to return the number of rows in `pattern`,
  // and the `numCols` function to return the number of columns in
  // `pattern`.
  //
  // You can look up a Java implementation of this class in  
  //    src/main/java/gameoflife.java#Shape
  //
  // Replace ??? with your implementation
  class Shape(val pattern: Array[Array[Int]]):
    // TODO: Provide definition here
    def numRows : Int = pattern.length
    def numCols : Int = pattern(0).length
    if numRows < 1 || numCols < 1 then
      throw new IllegalArgumentException();
    // val pattern = pattern -> will I need to add later?? currently compiling & test successfully

  end Shape
  
  // You can look up a Java implementation of this class in  
  //    src/main/java/gameoflife.java#Game
  class Game(val rows: Int, val cols: Int):
    // EXERCISE 5: instantiate an array with `rows` number of rows
    // and `cols` number of columns. The array should have all entries
    // set to 0.
    var board: Array[Array[Int]] = {
      // TODO: Provide definition here
       Array.ofDim[Int](rows, cols)

    } ensuring {
      (result: Array[Array[Int]]) => result.length == rows && result.forall(_.length == cols)
    }

    // You can look up a Java implementation of the `add` function in  
    //    src/main/java/gameoflife.java#Game.add  
    def add(s: Shape, row: Int, col: Int) : Unit = 
      // EXERCISE 6: implement a `require` contract that checks 
      // that that shape `s` fully fits onto the board when added
      // at `row`/`col`.      
      // TODO: Provide definition here
      if row + s.numRows > rows || col + s.numCols > cols then
        throw new IllegalArgumentException("Shape must fit fully onto game field")
      
      // EXERCISE 7: implement the `add` function that sets the
      // values of the board starting at the upper left corner
      // indicated by `row` and `col` to the values of shape `s`.
      // TODO: Provide definition here
      val pattern: Array[Array[Int]] = s.pattern
        for(i <- 0 until pattern.length){
          val r:Array[Int] = pattern(i)
          for(j <- 0 until r.length){
            board(row+i)(col+j) = r(j)
          }
        }
    end add

    // EXERCISE 8: implement the `step` function by following the
    // Game of Life rules.
    //
    // You can look up a Java implementation of this function in  
    //    src/main/java/gameoflife.java#Game.step
    //
    // GRADING: 1.5 points
    def step() : Unit = 
      // TODO: Provide definition here
      val next:Array[Array[Int]] = Array.ofDim[Int](rows, cols);
      for (i <- 0 until rows)
      {
        for (j <- 0 until cols)
        {
          var alive:Int = 0
          for(ni <- -1 until 1)
          {
            for(nj <- -1 until 1)
            {
              if i + ni >= 0 && i+ ni < rows && j + nj >= 0 && j + nj < cols && (ni != 0 || nj != 0) then
                alive = alive + board(i + ni)(j + nj)
              

            }
          }
          // Cell is lonely and dies
          if board(i)(j) == 1 && alive < 2 then next(i)(j) = 0;
          // Cell dies due to population
          else if board(i)(j) == 1 && alive < 3 then next(i)(j) = 0;
          // A new cell is born
          else if board(i)(j) == 0 && alive == 3 then next(i)(j) = 1;
          // Remains the same
          else next(i)(j) = board(i)(j)
        }
      }
      board = next;
    end step
  end Game
  
  // BONUS EXERCISE: implement the `fromString` function to read
  // a string into a Shape.
  //
  // For example, the string 
  // """    
  //    | ## 
  //    | ## 
  //    |    """.stripMargin
  // should be parsed into the Block pattern.
  //
  // GRADING: 1 point
  def fromString(s: String): Shape =
    // TODO: Provide definition here
    s.stripMargin.tri@@m.split("\n").map {
      line => line.map{
        case '#' => 1
        case _   => 0
      }.toArray
    }
  end fromString

  def main(args: Array[String]) : Unit =
    val blinker = new Shape(createBlinker)
    val glider = new Shape(createGlider)

    val game = new Game(20, 80)
    game.add(blinker, 5, 40)
    game.add(glider, 1, 1)

    println(print(game.board))
    while true do
      game.step()
      println(print(game.board))
      Thread.sleep(100)
    end while
  end main

end GameOfLife

```


#### Short summary: 

empty definition using pc, found symbol in pc: trim.