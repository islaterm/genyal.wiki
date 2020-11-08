Let's check a very simple example.
A program to guess a given word.

First, we need a way to create the individuals of the population, in this case, each individual will
represent a word, and each gene of the individual will be a letter (lowercase).
For this we can implement a generator function like:

```python
import random
import string

def random_char():
    return random.choice(string.ascii_lowercase)
```

And then we create a factory with that function as its generator:

```python
from genyal.genotype import GeneFactory

gene_factory = GeneFactory[str]()
gene_factory.generator = random_char
```

Next, we're gonna need a way to check how close the individual is to our target word, let's try to 
make it guess _owo_.

```python
from genyal.engine import GenyalEngine

# This is how the engine will select the fittest individuals
def fitness_fun(word: list[str]) -> float:
    return sum([word[i] == "owo"[i] for i in range(0, 3)])

# This is the condition to stop the evolution
def target(genyal_engine: GenyalEngine) -> bool:
    return "".join(genyal_engine.fittest.genes) == "owo"
```

Now, we'll start the engine.
The engine will take care of maintaining and evolving the population.

```python
engine = GenyalEngine(fitness_function=fitness_fun, terminating_function=target)
# We create an initial population of 16 words (Individuals) of 3 characters (genes)
# using our previously defined gene factory.
engine.create_population(16, 3, gene_factory)
engine.evolve()
print(f"Found solution in {engine.generation} generations")
print(
    f"Fittest individual: \"{''.join(engine.fittest.genes)}\" with fitness: "
    f"{engine.fittest.fitness}")
```

If you run the code it will print something like:
```
Found solution in 543 generations
Fittest individual: "owo" with fitness: 3
```