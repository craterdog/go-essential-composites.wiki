[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
A spectrum is an _implicit_ sequence that captures an infinite range of discrete
string values.  The endpoints in the spectrum may be inclusive or exclusive.
Because a spectrum contains an infinite number of string values it cannot be
interated over.

![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-essential-composites/docs/images/SpectrumClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of spectrums.

```go
package main

import (
	fmt "fmt"
	doc "github.com/craterdog/go-essential-composites/v8"
)

func main() {
	// Create some number spectrums using the module constructor shortcut.
	var names = doc.Spectrum[doc.NameLike](
		doc.Inclusive,
		doc.NameFromSource("/nebula/classes/abstract"),
		doc.NameFromSource("/nebula/types"),
		doc.Inclusive,
	)
	fmt.Println(names)

	var quotes = doc.SpectrumClass[doc.QuoteLike]().Spectrum(
		doc.Inclusive,
		doc.QuoteFromSource(`"A"`),
		doc.QuoteFromSource(`"Fe"`),
		doc.Exclusive,
	)
	fmt.Println(quotes)

	var versions = doc.Spectrum[doc.VersionLike](
		doc.Exclusive,
		doc.VersionFromSource("v1.2.3"),
		doc.VersionFromSource("v2"),
		doc.Exclusive,
	)
	fmt.Println(versions)
}
```
[Try it out in the Go Playground...]()
