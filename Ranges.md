[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
The Go language doesn't support arbitrary ranges of values.  This package
provides support for the following types of ranges of primitive values:
 * `Continuum` (an infinite range of continuous elements)
 * `Interval` (a finite range of discrete elements)
 * `Spectrum` (an infinite range of discrete strings)

Each range type also implements the Go `Stringer` interface making logging and
debugging easier.

An interval range allows the traversal of its values using an
[iterator](https://github.com/craterdog/go-essential-composites/wiki/Iterators).

### Class Model
The following UML diagram shows the `ClassLike` interfaces (shown in blue)
that are defined for each collection class.  The `ClassLike` interfaces define
the _constructors_ that are used to create new instances of each class type.

![UML Class Model](https://raw.githubusercontent.com/wiki/craterdog/go-essential-composites/docs/images/RangesClassModel.jpg)

The `ranges` package itself defines global functions (shown in purple) for
accessing each class interface.  The global functions are the only concrete
functions defined in the package—everything else is either an abstract type or
an interface.  This is in accordance with the Crater Dog Coding Conventions
defined
[here](https://github.com/craterdog/go-development-tools/wiki/Coding-Conventions).
