[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
A interval is an _implicit_ sequence that captures a finite range of discrete
element values.  The endpoints in the interval may be inclusive or exclusive.
Because an interval contains a finite number of element values it can be
interated over.

![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-essential-composites/docs/images/IntervalClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of intervals.

```go
package main

import (
	fmt "fmt"
	doc "github.com/craterdog/go-essential-composites/v8"
)

func main() {
	// Create some duration intervals using the module constructor shortcut.
	var durations = doc.IntervalClass[doc.DurationLike]().Interval(
		doc.Exclusive,
		doc.DurationFromSource("~P0W"),
		doc.DurationFromSource("~P4W"),
		doc.Inclusive,
	)
	fmt.Println(durations)
	durations = doc.Interval[doc.DurationLike](
		doc.Inclusive,
		doc.DurationFromSource("~P5D"),
		doc.DurationClass().Undefined(),
		doc.Exclusive,
	)
	fmt.Println(durations)

	// Create a moment interval using the module constructor shortcut.
	var moments = doc.Interval[doc.MomentLike](
		doc.Exclusive,
		doc.MomentFromSource("<2001-02-03T04:05:06>"),
		doc.MomentFromSource("<2001-02-03T04:05:07>"),
		doc.Exclusive,
	)
	fmt.Println(moments)

	// Create a glyph interval using the module constructor shortcut.
	var glyphs = doc.Interval[doc.GlyphLike](
		doc.Inclusive,
		doc.Glyph(65),
		doc.Glyph(70),
		doc.Inclusive,
	)
	fmt.Println(glyphs)

	// Iterate through the glyphs in the interval.
	var iterator = glyphs.GetIterator()
	for iterator.HasNext() {
		var glyph = iterator.GetNext()
		fmt.Println(glyph)
	}
}
```
[Try it out in the Go Playground...]()
