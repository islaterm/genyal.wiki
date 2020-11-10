Now, let's use the same example of guessing a word but for any word and taking more control over the 
engine's parameters.

Let's first define our factory:

```python
import string
from random import Random

from genyal.genotype import GeneFactory

factory = GeneFactory(lambda randn_generator, alphabet: randn_generator.choice(alphabet))
factory.generator_args = (Random(8000), string.ascii_lowercase)

```

Now, notice that instead of defining a generator function without arguments we defined one that 
receives a random number generator and an alphabet, and then we set the actual values of these
arguments.
This arguments will be used to create all the individuals.
Doing it this way give us more control over the individuals that we're generating and allow us to
change those values if needed during the execution of the engine (do this only if you **really** 
know what you're doing).

The fitness and terminating functions are going to stay more or less the same, but note that this 
time both receive an extra argument.
Just like before, this'll give us more control over the flow.

```python
from genyal.engine import GenyalEngine


def match_word_fitness(predicted: List[str], target: str) -> float:
    return sum([predicted[i] == target[i] for i in range(0, len(target))])


def exact_match(engine: GenyalEngine, target: str) -> bool:
    return "".join(engine.fittest.genes) == target
```

Now we can setup and start the engine.
Let's define add some interactivity to it as well:

```python
if __name__ == '__main__':
    target_word = input("Enter a word: ")
    match_word_engine = GenyalEngine(fitness_function=match_word_fitness,
                                     terminating_function=exact_match)
    match_word_engine.fitness_function_args = (target_word,)  # Note that this is a tuple!
    match_word_engine.create_population(10000, len(target_word), factory, mutation_rate=0.1)
    match_word_engine.evolve(target_word)
    print(f"Guessed word: {''.join(match_word_engine.fittest.genes)}")
```

Let's go over the previous code.
First we declare the engine just like before.
Then, we pass the parameters that are going to be used for the fitness function, we pass only one
because the first argument of the fitness function is *always* the list of genes of the individual.
Then we create a population of 10,000 individuals and a mutation rate of ``0.1``.
The last step is the evolution, here we feed the ``evolve`` method with the arguments that are going
to be used by the terminating function, again we pass only one parameter because the first argument
of the terminating function is always the engine.

Try running the code, but beware that the longer the word you input the longer it will take the 
algorithm to finish.