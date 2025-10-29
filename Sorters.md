[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
A `Sorter[Value]` is an agent that can be used to reorder the values in an
intrinsic Go array.  The agent sorts the values in place using an iterative
merge sort along with a ranking function associated with the sorter.  The
algorithm is documented
[here](https://en.wikipedia.org/wiki/Merge_sort#Bottom-up_implementation).

This iterative approach saves on memory allocation by swapping between two Go
arrays of the same size rather than allocating new Go arrays for each sub-array.
This results in stable O[nlog(n)] time and O[n] space performance.

![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-essential-composites/docs/images/AgentsClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the use
of `Sorter[Value]` agents.

```go
package main

import (
	fmt "fmt"
	fra "github.com/craterdog/go-essential-composites/v8"
)

func main() {
	// Create a sorter with the default (natural) ranker.
	var sorter = fra.Sorter[string]()

	// Create an array.
	var array = []string{
		"alpha",
		"beta",
		"gamma",
		"delta",
	}
	fmt.Println("The initial ordering of the values:", array)
	fmt.Println()

	// Sort the values in alphabetical order.
	sorter.SortValues(array)
	fmt.Println("The values in alphabetical order:", array)
	fmt.Println()

	// Sort the values in reverse order.
	sorter.ReverseValues(array)
	fmt.Println("The values in reverse order:", array)
	fmt.Println()

	// Shuffle the order of the values.
	sorter.ShuffleValues(array)
	fmt.Println("The values in random order:", array)
	fmt.Println()

	// Sort the values with a custom ranking function.
	sorter = fra.SorterWithRanker[string](
		func(first, second string) fra.Rank {
			switch {
			case first < second:
				return fra.GreaterRank
			case first > second:
				return fra.LesserRank
			default:
				return fra.EqualRank
			}
		},
	)
	sorter.SortValues(array)
	fmt.Println("The values in custom order:", array)
	fmt.Println()
}
```
⚠️  Note that the order of the shuffled array will likely be different each time
the example is run.

[Try it out in the Go Playground...]()
