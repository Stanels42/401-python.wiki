# Read 6
## Random and Big O
### Random
* random()
This is the traditional random that returns a float between 0.0 and 1.0
* randint(start, stop)
Like the random returns a random number. but now it is an int between the start(inclusive) and stop(exclusive) values
* choice(list, **weight_list, *number_returned_values)
With a list as the input the function selects a value to return. You can have the function return a list based on the input.
The * values are optional. **Is very optional
* shuffle(list)
Returns a list with the same values in a random order. Think shuffling cards.
* randrange(start, stop, step)
### Big O
When writing Bog O you can use any number variable on necessarily 'n'. Any constant numbers are dropped(2n = n) and only keep the highest value (n+n^2 = n^2)