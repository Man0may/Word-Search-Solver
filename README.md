# Word Search Solver

A Java command-line program that solves word search puzzles. It finds each word in any of the 8 directions, forward or backward, and prints where it starts and ends.

![Java 24](https://img.shields.io/badge/Java-24-ED8B00) ![Maven 3.9](https://img.shields.io/badge/Maven-3.9-C71A36) ![JUnit 5](https://img.shields.io/badge/JUnit-5-25A162)

## Example

Give it a text file with the grid size, the grid, and the words to find:

```
5x5
H A S D F
G E Y B H
J K L Z X
C V B L N
G O O D O
HELLO
GOOD
BYE
```

It prints the row and column where each word starts and ends, counting from 0:

```
HELLO 0:0 4:4
GOOD 4:0 4:3
BYE 1:3 1:1
```

`HELLO` runs diagonally, `GOOD` runs left to right, and `BYE` is backward.

## How it works

```mermaid
flowchart LR
    A[Read the file] --> B[Pick a word]
    B --> C[Try each cell<br/>in all 8 directions]
    C -- found --> D[Print start and end]
    C -- not found --> E[Skip it]
    D --> B
    E --> B
    D ~~~ P[" "]:::hidden ~~~ Q[" "]:::hidden
    classDef hidden fill:none,stroke:none,color:transparent
```

For each word, the solver goes through the grid cell by cell. From each cell it walks in all 8 directions and stops as soon as a letter doesn't match or it reaches the edge. It prints the first match it finds.

## Run it

You need Java 24 and Maven.

```bash
mvn compile
mvn exec:java -Dexec.args="puzzle.txt"
```

## Input format

| Line | What goes there |
|---|---|
| First line | Grid size as `ROWSxCOLUMNS`, such as `5x5` |
| Next lines | One line per grid row, with a space between letters |
| Remaining lines | One word per line. Spaces inside a word are ignored |

The program expects a correctly formatted file. Words that aren't in the grid are skipped.

## Tests

```bash
mvn test
```

Nine JUnit tests cover horizontal, vertical and diagonal matches, plus edge cases: repeated letters, missing words, words longer than the grid, a 1x1 grid, and a grid that isn't square.

## Project structure

```
.
├── src/main/java/AlphabetSoup.java            # The solver
├── src/test/java/AlphabetSoupJUnitTest.java   # Tests
└── pom.xml                                    # Maven build file
```
