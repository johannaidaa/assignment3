# The dice example

## What it does
The program is a simple dice rolling application that rolls five dice and calculates the total value of the dice. When the program runs, it creates a hand of dice and then rolls the dice. The result is then displayed as five numbers and a total value.

### Class responsibilities
- `Die`: Is responsible for representing one die and rolling it to get a random value between 1 and 6.
- `Hand`: Is responsible for storing the die objects and calculating their total.

### Source files
- [`dice.py`](src/dice/dice.py)
- [`__main__.py`](src/dice/__main__.py)

## The code

```python
    def __init__(self, sides: int = 6, rng: random.Random | None = None) -> None:
        if sides < 2:
            raise ValueError(f"a die needs at least 2 sides, got {sides}")
        self.sides = sides
        self._rng = rng or random.Random()
        self.value: int | None = None
```
 `__init__` is responsible for creating and initializing a die. If no rng is provided, the method instead uses random.Random() to create a random number generator. This is useful for testing because by using FixedRandom() we're able to decide a fixed value for the die and are able to see if the result is as expected.

## Measurements

|The method|cyclomatic complexity|cognitive complexity|
|----|----:|----:|
|`Die.__init__`|3|2|
|`Hand.__init__`|3|1|
|`Hand.total`|3|1|
|`Hand.roll`|2|0|
|`Die.roll`|1|0|

To test the measurements i ran:

```bash
uv run poe metrics
```

Cyclomatic complexity describes how many possible paths exist through the code. Since we can see that the number is low, this means that there aren't many different paths. Cognitive complexity describes how difficult the code is to read for a human. Since the numbers are low here too, it means that the code is easy for humans to understand.

## Test coverage

![Coverage report for the dice package: every line is run by a test](img/coverage.png)

*Figure 1. The coverage report for `dice.py`. The coverage report shows that all 19 statements are covered by tests, meaning that no lines are left untested.*


## Diagrams

### Class diagram

```mermaid
classDiagram
    Hand *-- Die
    class Die {
        +int sides
        +int value
        -Random _rng
        +__init__(sides, rng)
        +roll() int
    }
    class Hand {
        +list dice
        +__init__(count, rng)
        +roll() list
        +total() int
    }
```

</details>

### Flowchart

```mermaid
flowchart TD
    A([Start]) --> B["main()"]
    B --> C["Create Hand"]
    C --> D["Roll the dice"]
    D --> E["Calculate total"]
    E --> F["Print results and total"]
    F --> G([End])
```