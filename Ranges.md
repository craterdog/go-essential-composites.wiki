[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
The Go language doesn't support arbitrary ranges of values.  This package
provides support for the following types of ranges of primitive values:
 * `Interval` (a finite range of discrete primitives)
 * `Spectrum` (an infinite range of discrete sequences)
 * `Continuum` (an infinite range of continuous primitives)

An interval range allows the
[traversal](https://github.com/craterdog/go-essential-utilities/wiki/Iterators)
of its values.

Each range type also implements the Go `Stringer` interface making logging and
debugging easier.

### UML Class Model
The following UML diagram shows the `ClassLike` interfaces defined for the
range classes.

![UML Class Model](https://raw.githubusercontent.com/wiki/craterdog/go-essential-composites/docs/images/RangesClassModel.jpg)

