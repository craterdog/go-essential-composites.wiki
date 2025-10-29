[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
The Go language and its native libraries do not provide any high-level data
structures—only the low-level `array`, `slice` and `map` intrinsic types.

This module provides a generics-based collection framework with additional
agent support for common operations required by collections.

![UML Package Model](https://raw.githubusercontent.com/wiki/craterdog/go-essential-composites/docs/images/PackageModel.jpg)

To view the details of a particular collection type, or any of the agents used
by the collections, click on links listed in the side bar in the upper right
corner [↗️](Home) of this page.

Each of the classes defined in these packages is defined using the Crater Dog
Coding Conventions found [here](https://github.com/craterdog/go-development-tools/wiki/Coding-Conventions).

### Module Interface
The following UML diagram shows the public constructor functions defined for
each package contained in the module.

![UML Module Constructor Functions](https://raw.githubusercontent.com/wiki/craterdog/go-essential-composites/docs/images/ModuleConstructorFunctions.jpg)

The module interface exports these functions as a way to promote the class
constructors—defined in each package—to the module level as universal
constructor functions making them easier to use.
