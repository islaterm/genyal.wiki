Another interesting example (very similar to guessing a word) is converting a binary string to an integer.

In the following example the fitness function is defined in such a way that the maximum value it can reach is 0 (i.e. all individuals are going to have a fitness ``<= 0``).

We also define the terminating function so it stops when the fittest individual achieves a fitness of 0.

```python
import random

from genyal.engine import GenyalEngine
from genyal.genotype import GeneFactory


def binary_match(candidates: str, target: int) -> float:
    actual_result = int("".join(candidates), 2)
    return -abs(target - actual_result)


def terminating_function(genyal_engine: GenyalEngine, target: int) -> bool:
    return binary_match(genyal_engine.fittest.genes, target) == 0


if __name__ == '__main__':
    factory = GeneFactory(generator=lambda: random.choice(['0', '1']))
    engine = GenyalEngine(fitness_function=binary_match, terminating_function=terminating_function)
    engine.fitness_function_args = (12345,)
    engine.create_population(50, 20, factory)
    engine.evolve(12345)
    print(engine.fittest.genes)
    print(f"Result found in: {engine.generation} generations.")
    print(f"{''.join(engine.fittest.genes)} = {int(''.join(engine.fittest.genes), 2)}")
```