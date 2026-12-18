# Pure.Primitives.Switches

Switch-based conditional primitives for the **Pure** ecosystem — evaluate one of N branches selected by matching a selector value by hash.

[![.NET build & test](https://github.com/kudima03/Pure.Primitives.Switches/actions/workflows/build-and-test.yml/badge.svg?branch=main)](https://github.com/kudima03/Pure.Primitives.Switches/actions/workflows/build-and-test.yml)
[![Build and Deploy](https://github.com/kudima03/Pure.Primitives.Switches/actions/workflows/publish-nuget.yml/badge.svg?branch=main)](https://github.com/kudima03/Pure.Primitives.Switches/actions/workflows/publish-nuget.yml)
[![NuGet](https://img.shields.io/nuget/v/Pure.Primitives.Switches)](https://www.nuget.org/packages/Pure.Primitives.Switches)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Overview

`Pure.Primitives.Switches` provides a `*Switch` type for every primitive in the Pure ecosystem. Each switch implements the corresponding `Pure.Primitives.Abstractions` interface and is generic in a **selector type** `TSelector` (any type you like; it does not have to be a Pure primitive).

A switch is built from:

- a `parameter` of type `TSelector` — the value to look up;
- `branches` — an `IEnumerable<KeyValuePair<TSelector, TResult>>`, where `TResult` is the result interface (for example `IBool`). The key is a selector value and the value is the result returned when the key matches;
- a `hashFactory` — a `Func<TSelector, IDeterminedHash>` that turns a selector into a determined hash;
- an optional `defaultValue` of type `TResult`.

Matching is done by hash, not by equality or predicates: a branch matches when the bytes of `hashFactory(key)` equal the bytes of `hashFactory(parameter)`. The first matching branch (in enumeration order) provides the result. If no branch matches, the default value is returned when one was given; otherwise reading the value throws `InvalidOperationException`.

## Types

| Type | Implements | Result of each branch |
|------|-----------|-----------------------|
| `BoolSwitch<TSelector>` | `IBool` | `IBool` |
| `CharSwitch<TSelector>` | `IChar` | `IChar` |
| `StringSwitch<TSelector>` | `IString` | `IString` |
| `NumberSwitch<TSelector, TNumber>` | `INumber<TNumber>` | `INumber<TNumber>` |
| `GuidSwitch<TSelector>` | `IGuid` | `IGuid` |
| `DateSwitch<TSelector>` | `IDate` | `IDate` |
| `TimeSwitch<TSelector>` | `ITime` | `ITime` |
| `DateTimeSwitch<TSelector>` | `IDateTime` | `IDateTime` |
| `DayOfWeekSwitch<TSelector>` | `IDayOfWeek` | `IDayOfWeek` |

Every type has two constructors: `(parameter, branches, hashFactory)` and `(parameter, branches, hashFactory, defaultValue)`. For `NumberSwitch`, `TNumber` must satisfy `System.Numerics.INumber<TNumber>`.

All types are `sealed record`s and implement `Equals`, `GetHashCode` and `ToString` as `throw new NotSupportedException()` — equality and formatting flow through the underlying value, not the wrapper.

## Usage

```csharp
using Pure.HashCodes;
using Pure.Primitives.Abstractions.String;
using Pure.Primitives.Switches.String;
using String = Pure.Primitives.String.String;

IString selector = new String("b");

IString result = new StringSwitch<IString>(
    selector,
    [
        new KeyValuePair<IString, IString>(new String("a"), new String("first")),
        new KeyValuePair<IString, IString>(new String("b"), new String("second")),
    ],
    x => new DeterminedHash(x)
);

Console.WriteLine(result.TextValue); // second

// With a default value, an unmatched selector returns the default.
IString withDefault = new StringSwitch<IString>(
    new String("z"),
    [new KeyValuePair<IString, IString>(new String("a"), new String("first"))],
    x => new DeterminedHash(x),
    new String("fallback")
);

Console.WriteLine(withDefault.TextValue); // fallback

// Without a default, an unmatched selector throws InvalidOperationException
// when the value is read.
IString noMatch = new StringSwitch<IString>(
    new String("z"),
    [new KeyValuePair<IString, IString>(new String("a"), new String("first"))],
    x => new DeterminedHash(x)
);

try
{
    _ = noMatch.TextValue;
}
catch (InvalidOperationException)
{
    Console.WriteLine("no matching branch");
}
```

The example uses `Pure.HashCodes` for `DeterminedHash`; any `Func<TSelector, IDeterminedHash>` works.

## Design Principles

- **Lazy evaluation** — the selector and branch hashes are computed only when the value property is accessed (and again on every access).
- **Composable** — switch results are Pure primitives and can be nested inside other operations.
- **AOT-compatible** — no reflection; fully compatible with Native AOT.

## Dependencies

- [`Pure.Primitives.Abstractions`](https://github.com/kudima03/Pure.Primitives.Abstractions) — Pure primitive interfaces
- [`Pure.HashCodes.Abstractions`](https://github.com/kudima03/Pure.HashCodes.Abstractions) — `IDeterminedHash`
