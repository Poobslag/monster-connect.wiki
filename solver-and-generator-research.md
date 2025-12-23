# Summary

A lot of people have written solvers. A few people have written generators. The only successful generators I found involve generating a random wall, generating random clues for those walls, trying to solve it, and then fudging the results repeatedly. This works for smaller puzzles but fails for larger ones.

The fastest solvers utilize linear programming or constraint programming languages. These do not result in human-like steps and would not mimic how a person solves the puzzle. They might still be useful for quickly testing puzzles.

# Solvers

  * [Linear Nurikabe Solver](https://miklla.github.io/LinearNurikabeSolverInternet/) by Miklla (TheLazyHat) ([Github](https://github.com/miklla/LinearNurikabeSolverInternet)) . It is the fastest solver I've found, it can handle the largest puzzles such as [Janko #1055](https://www.janko.at/Raetsel/Nurikabe/1055.a.htm). The source code is not available.
  * C9 Lectures: Stephan T. Lavavej - Standard Template Library (STL): [Part 4](https://learn.microsoft.com/en-us/shows/c9-lectures-stephan-t-lavavej-standard-template-library-stl-/4-of-n), [Part 5](https://learn.microsoft.com/en-us/shows/c9-lectures-stephan-t-lavavej-standard-template-library-stl-/5-of-n). Stephen's solver works very similar to the Javascript solver.
  * [Nurikabe Garden](https://github.com/shlomif/Nurikabe-Garden/blob/master/src/net/huttar/nuriGarden/NuriSolver.java), a solver similar to yours in design.
  * [Nurikabe Solver in Copris](https://cspsat.gitlab.io/copris-puzzles/nurikabe/index.html). Fast, uses Copris, a constraint programming language embedded in Scala. Does not solve puzzles "like a person", but the rules are extremely elegant and simple. It solved almost all puzzles from Janko within 3600 ms, including a 31x45 puzzle in 633 msec.
  * [Solving Nurikabe with Ant Colony Optimization](http://www.cmap.polytechnique.fr/~nikolaus.hansen/proceedings/2019/GECCO/companion/companion_files/pos223s1-file1.pdf). This is a compelling idea but it would not guarantee unique solutions.

# Generators

  * [Nurikabe Solver And Generator](https://www.kakuro-online.com/nurikabe/) from kakuro-online.com. The solver uses human-style heuristics. The generator generates a 10x10 puzzle in about 10 seconds. It generates a random wall, and adds clues prioritizing clues which allow adjacency. If the puzzle is unsolvable, it alternates deleting and adding walls randomly. For larger puzzles, this process never finishes.
  * [Solving & Generating Nurikabe Puzzles](https://iacgm.com/projects/nurikabe/), by Iacgm. They generate puzzles by generating a random wall, randomly labeling their islands, repeatedly tweaking the result with a Metropolis-Hastings approach, and then fudging things at the end. They said this approach falls apart for larger board sizes, and takes 12 seconds to generate a 14x10 puzzle.
  * [Nurikabe - Johan Groenen](https://theses.liacs.nl/pdf/18-JohanGroenen.pdf). This academic paper details a method for brute forcing puzzle solutions, and then brute forcing puzzle generation. This works for very small grids (5x5) but is not workable for larger ones.

# Puzzles

  * [Nurikabe @ janko.at](https://www.janko.at/Raetsel/Nurikabe/index.htm). 1140 Nurikabe puzzles. Resources such as the Linear Nurikabe Solver and Copris Solver both reference these puzzles.
  * [puzz.link](https://puzz.link/). This website generates grids from a URL. [Google linked this one.](https://puzz.link/p?nurikabe/24/14/i6j4z6m6l8s2zx6j6h5j2g4k2x6u4k6s6h5h7zg8zy4h3k4h3g5k6g6zu6w6q6h5i)