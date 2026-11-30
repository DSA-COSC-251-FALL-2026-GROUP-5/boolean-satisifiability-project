# Links

- [report pdf](./report/main.pdf)
- [GitHub link here](https://github.com/DSA-COSC-251-FALL-2026-GROUP-5/boolean-satisifiability-project)
- [Video link](https://youtu.be/U-f74idtDv0)

# Programming language

Java version:

```
❯ java --version
openjdk 25.0.2 2026-01-20 LTS
OpenJDK Runtime Environment Temurin-25.0.2+10 (build 25.0.2+10-LTS)
OpenJDK 64-Bit Server VM Temurin-25.0.2+10 (build 25.0.2+10-LTS, mixed mode, sharing)
```

I believe it should be compatible with most `java` versions because we are using standard java libraries (no external dependencies).

# Usage

## Building the program

We can build the program by using the `build` executable.

```
./build
```

In the base directory of the project. 

> [!NOTE]
> On windows, make sure that `javac` is included in your PATH environmental variable, and run the command inside of the build script.

## Running the main program

To run the Main program, we can choose either to run using DPLL or bruteforce

Running using DPLL:

```
./run Main dpll ./dataset/uf50-218/uf50-01.cnf
```

> [!NOTE]
> On windows, make sure that `java` is included in your PATH environmental variable, and run the command inside of the `run` script.

Running using bf:

```
./run Main bf ./dataset/uf20-91/uf20-01.cnf
```

The `Main` program accepts a CNF statement using the DIMAC CNF file. To use the brute force algorithm:

```
./run Main bf ../dataset/uf20-91/uf20-01.cnf
```

And to run it using the DPLL algorithm:

```
./run Main dpll ../dataset/uf20-91/uf20-01.cnf
```

Expected output for a simple dataset:

```
❯ ./run Main dpll ./dataset/custom/001xor.true.cnf 
Expression: [[-1, 2], [1, -2]]
variables: 2
clauses: 2
satisifiable: true
assignment: [true, true]
```

## Custom input

Custom input can be provided, either by constructing the CNF expression in the code explicit, or to write it as a custom CNF file and then pass it into program.

Let's say that we want to evaluate:

$$
x_1 \land (x_2 \lor x_3) \land (\neg x_1 \lor x_2)
$$

We can express this as a `.cnf` file, let's say in `dataset/custom/010customInput.true.cnf`

In that file, we can then store:

```
p cnf 3 3
1 0
2 3 0
-1 2 0
```

And then we can run it:

```
❯ ./run Main bf ./dataset/custom/010customInput.true.cnf 
Expression: [[1], [2, 3], [-1, 2]]
variables: 3
clauses: 3
satisifiable: true
assignment: [true, true, false]
```

Converting a graph coloring problem can be done as such:

```java
Graph graph = KColoring.parseGraph("dataset/cambodia.txt");
String[] myColors = { "R", "G", "B", "Y" };
KColoring kcoloring = new KColoring(myColors, graph);
CNF cnf = kcoloring.toSat();
Result result = DPLL.sat(cnf);
Graph coloredGraph = kcoloring.satAssignmentToSolution(result);
System.out.println(coloredGraph.asFileContent());
```

Some boilerplate code for k-coloring can be found in `src/KColoring.java` in the `main` function.

Converting a Sudoku problem can be done as such:

```java
String puzzleAsString = ".......6.4.18.35..97.5.4.1..9....1...857......1.4.57.....1...........358..3..7...";
Integer[] puzzle = Sudoku.puzzleStringToInteger(puzzleAsString);
CNF sudokuAsSat = Sudoku.toSat(puzzle);
Result result = DPLL.sat(sudokuAsSat);
System.out.println(result);
Integer[] solvedSudoku = Sudoku.satAssignmentToSolution(result);
System.out.println(Sudoku.puzzleIntegerToString(solvedSudoku));
```

We generated the sudoku puzzles using [this site](https://qqwing.com/generate.html).

Some boilerplate code for Sudoku can be found in `src/Sudoku.java` in the `main` function.

# Using the KISSAT wrapper

Make sure that you install `kissat` from [here](https://github.com/arminbiere/kissat/releases), find the binaries, and make sure that you have it in the PATH environmental variable (such that you can run the program from any working directory).

```java
String path = "dataset/uf20-91/uf20-01.cnf";
Result result = KISSAT.solve(path);
System.out.println(result);
```

