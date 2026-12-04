<p align="center">
<img src="screenshots/logo_1.png" alt="Logo" width="160">
</p>

# Breaking a Password Using Genetic Algorithm

A JavaFX app that uses a genetic algorithm to find a random 32-bit binary passcode. Instead of trying
every possible combination (there are about 4.3 billion), it starts with a population of random
guesses and evolves them using selection, crossover and mutation until one of them matches.

This was Project 1 for the AI course (COMP338, Fall 2025).

> [!WARNING]
> The project uses JavaFX 22. JavaFX isn't bundled with the JDK anymore, so if you run it from your
> IDE without Maven you need the JavaFX SDK installed and configured (VM arguments). Running it with
> `mvn javafx:run` downloads JavaFX automatically.

## Screenshots

**Splash screen**

![Splash Screen](screenshots/splash-screen.png)

**Simulation window before running**

![App Empty](screenshots/app-empty.png)

**Running, with the fitness chart**

![App Running](screenshots/app-running.png)

**Success report**

![Success Report](screenshots/success-report.png)

## How it works

Each candidate passcode is a chromosome of 32 bits. Its fitness is the number of bits that match the
target, so it goes from 0 to 32.

```
1. Generate a random 32-bit target passcode
2. Create a random population
3. Repeat for up to 200 generations:
   a. Calculate the fitness of every chromosome
   b. If one of them has fitness 32, the passcode is found
   c. Otherwise build the next generation:
      - pick two parents with tournament selection
      - combine them with crossover
      - mutate the child
4. Show the result
```

- **Tournament selection:** pick 5 random chromosomes and keep the best one.
- **Crossover:** choose a random point. The child takes the bits before it from the first parent and
  the rest from the second.
- **Mutation:** every bit has a small chance (the mutation rate) of being flipped.

If it doesn't find the passcode in 200 generations it stops and shows "STUCK" so it doesn't run
forever.

You can change the population size (default 100) and the mutation rate (default 0.01) before each
run. Every run is added to the chart as a new line, so you can run a few experiments with different
settings and compare how fast each one converges. When the passcode is found, a small window shows
the number of generations, the time it took and the final fitness.

`convergence_data.csv` has the best fitness per generation from one of my runs. In that run it found
the passcode in 8 generations. More details and results are in `docs/report.pdf`.

## Project structure

```
├── src/main/java/com/example/aiproject1/
│   ├── Main.java                  # splash screen, launches the app
│   ├── GeneticAlgorithmApp.java   # main window: inputs, chart, log
│   ├── GeneticAlgorithm.java      # the GA loop, selection, evolution
│   ├── Chromosome.java            # 32-bit candidate, fitness, crossover, mutation
│   └── StatisticsWindow.java      # success report window
├── src/main/resources/            # logo and background image
├── docs/
│   ├── report.pdf                 # project report
│   └── assignment.pdf             # assignment description
├── screenshots/
├── convergence_data.csv
└── pom.xml
```

## How to run

You need Java 22 or newer.

```bash
git clone https://github.com/WasFia3/Breaking-a-Password-Using-Genetic-Algorithm.git
cd Breaking-a-Password-Using-Genetic-Algorithm
./mvnw javafx:run
```

On Windows use `mvnw.cmd javafx:run`. If you have Maven installed you can use `mvn javafx:run` instead.

## Resources

This YouTube video helped me understand the idea before implementing it:
https://www.youtube.com/watch?v=-kpcAa-qKwY&t=51s
