## Overview

`SolidStack.Core` contains the minimum code required in all other SolidStack packages such as guard clauses and extension methods.

### Table of contents

- Getting started
- Protecting your methods with the **`Contract` class**

## Getting Started

### What does it look like?

Guard clauses...

```csharp
public string Foo(IEnumerable<string> sequence)
{
	Contract.RequiresNonNull(sequence, nameof(sequence));
	Contract.RequiresAll(sequence, item => !string.IsNullOrEmpty(item));
	
	var result = Bar(sequence);

	Contract.Ensures(() => !string.IsNullOrEmpty(result), "Bar() returned an invalid string.");

	return result;
}
```

### Where can I get it?

First, [install NuGet](http://docs.nuget.org/docs/start-here/installing-nuget). Then, install [SolidStack.Core](https://www.nuget.org/packages/solidstack.core) from the package manager console:

```
PM> Install-Package SolidStack.Core
```

## Protecting your methods with the **`Contract` class**

Preconditions...

Postconditions...

Don't protect internal methods...