[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
A continuum is an _implicit_ sequence that captures an infinite range of
continuous element values.  The endpoints in the continuum may be inclusive or
exclusive.  Because a continuum contains an infinite number of element values it
cannot be interated over.

![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-essential-composites/docs/images/ContinuumClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of continuums.

```go
package main

import (
	fmt "fmt"
	doc "github.com/craterdog/go-essential-composites/v8"
)

func main() {
	// Create some number continuums using the module constructor.
	var numbers = doc.Continuum[doc.NumberLike](
		doc.Exclusive,
		doc.Number(-1.23),
		doc.Number(4.56),
		doc.Exclusive,
	)
	fmt.Println(numbers)
	numbers = doc.Continuum[doc.NumberLike](
		doc.Exclusive,
		doc.NumberClass().Undefined(),
		doc.NumberClass().Zero(),
		doc.Inclusive,
	)
	fmt.Println(numbers)
	numbers = doc.Continuum[doc.NumberLike](
		doc.Inclusive,
		doc.NumberClass().Zero(),
		doc.NumberClass().Infinity(),
		doc.Inclusive,
	)
	fmt.Println(numbers)

	// Create an angle continuums using the module constructor shortcut.
	var angles = doc.Continuum[doc.AngleLike](
		doc.Inclusive,
		doc.Angle(0),
		doc.AngleClass().Tau(),
		doc.Exclusive,
	)
	fmt.Println(angles)
}
```
[Try it out in the Go Playground...]()
