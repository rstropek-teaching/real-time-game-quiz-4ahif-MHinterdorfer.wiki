## Introduction
[Battleship](https://en.wikipedia.org/wiki/Battleship_(game)) is a guessing game for two players.
The players try to guess the location of the ships each player hides on their grid that can´t be seen by his opponent.

## Rules
The game is played on four grids, two for each player. On the one grid, the player arranges ships and records the shots by the opponent. On the other grid, the player records their own shots. 

Before play begins, each player secretly arranges their shops on their primary grid. The ship can be arranged either horizontally or vertically, but cannot overlap. The numbers of squares, which each ship occupies on the grid, is determined by the type of the ship.

**There are five types of ships:** 

| # | Class of Ship | Size |
| --- | --- | --- |
| 1x | [Carrier](https://en.wikipedia.org/wiki/Aircraft_carrier) | 5 |
| 1x | [Battleship](https://en.wikipedia.org/wiki/Battleship) | 4 |
| 1x | [Cruiser](https://en.wikipedia.org/wiki/Cruiser) | 3 |
| 2x | [Submarine](https://en.wikipedia.org/wiki/Submarine) | 3 |
| 2x | [Destroyer](https://en.wikipedia.org/wiki/Destroyer) | 2 |

After the ships have been positioned, the game proceeds in a series of rounds. In each round, the players can choose a target square which is to be shot at. You can see the squares you have already bombed in your tracking field.

![Battleship](http://www.papg.com/images/battleships2.gif)

> The goal of the game is to sink all of the opponent´s ships by correctly guessing their location.

## Technical concept
* Written in Typescript
* Websockets for the data exchange between client and server
* The game stores the highscore, which is the shortest time you need to beat your opponent, permanently on disk
* Design the grid in an [isometric view](https://phaser.io/content/news/2017/05/creating-isometric-worlds-tutorial-part-1.png)
  * to realize this, I planned to use [phaser.io](http://phaser.io/) with the [isometric plug-in](http://rotates.org/phaser/iso/)