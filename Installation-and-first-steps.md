# Installation and first steps

## Requirements

- A C# IDE or editor, such as Visual Studio, VS Code, Rider, or LINQPad;
- either the UltraDES NuGet package or a reference to `UltraDES/UltraDES.csproj`.

The packages target `netstandard2.1` and `net8.0`:

- **.NET 8 and later** use the optimized `net8.0` build, which adds the .NET 8-only conveniences;
- **.NET Core 3.0 and later, .NET 5 and later, Mono 6.4 and later, and Unity 2021.2 and later** use the `netstandard2.1` build;
- **.NET Framework is not supported**, because .NET Framework does not implement `netstandard2.1`;
- building UltraDES from source requires the .NET 9 SDK.

Create a console app that targets **.NET 8 or later**:

```bash
dotnet new console -n MyUltraDESApp
cd MyUltraDESApp
```

In Visual Studio, choose **Console App** (C#, for .NET, not ".NET Framework") and select .NET 8.0 or a later target framework.

The core library is published on NuGet as [`UltraDES`](https://www.nuget.org/packages/UltraDES). Max-plus algebra is published as the separate package [`UltraDES.MaxPlus`](https://www.nuget.org/packages/UltraDES.MaxPlus), which depends on `UltraDES`. The current version of both packages is **3.1.0** (see [CHANGELOG.md](https://github.com/lacsed/UltraDES/blob/master/CHANGELOG.md) for behaviour changes and migration notes, including the ULDS serialization format and the opacity default initial set).

Install or update the package in an existing project:

```bash
dotnet add package UltraDES --version 3.1.0
```

If you use max-plus algebra, also install:

```bash
dotnet add package UltraDES.MaxPlus --version 3.1.0
```

To work from this repository instead:

```bash
dotnet build UltraDES.sln
```

## First automaton

```csharp
using UltraDES;

var idle = new State("Idle", Marking.Marked);
var active = new State("Active", Marking.Unmarked);
var start = new Event("start", Controllability.Controllable);
var stop = new Event("stop", Controllability.Uncontrollable);

var machine = new DeterministicFiniteAutomaton(new[]
{
    new Transition(idle, start, active),
    new Transition(active, stop, idle)
}, idle, "Machine");

Console.WriteLine($"{machine.Name}: {machine.Size} states");
```

The constructor receives the transitions, initial state, and model name. The state set and event alphabet are inferred from the transitions. It also accepts transition tuples of the form `(state, event, state)`.

## Repository examples

| Project | Demonstrates |
|---|---|
| `DFA Functions and Properties` | DFA properties and transformations |
| `Supervisor Synthesis` | Monolithic and local modular synthesis |
| `Reading Files` | WMod model loading |
| `Algorithms` | Observer-property algorithms |
| `Opacity and Diagnosability` | Observers, diagnosability, and opacity |
| `Petri Nets` | Petri-net construction and coverability |
| `EfaBenchmark` | Extended finite automata: flattening versus symbolic synthesis |
| `MaxPlusBenchmark` | Max-plus spectral algorithms (Karp versus Howard) |
| `UltraDES.MaxPlus.Tests` | xUnit test suite of the `UltraDES.MaxPlus` package |
| `linqpad-samples` | Interactive introductory and control examples |
| `UltraDES.Tests` | xUnit test suite |
| `CifBenchmark`, `SymbolicBenchmark`, `CompositionalBenchmark`, `SynthesisBenchmark`, `UltraDES.Benchmarks`, `AdjacencyMatrix Benchmark` | Performance harnesses (under the *Benchmarks* solution folder) |

## Large-model settings

```csharp
DeterministicFiniteAutomaton.Multicore = true;
DeterministicFiniteAutomaton.UseDiskStorage = true;
DeterministicFiniteAutomaton.DiskStorageTempPath = "/tmp/ultrades";
```

`Multicore` enables internal parallel processing. `UseDiskStorage` moves some adjacency data to disk, reducing memory pressure at the cost of I/O. `DiskStorageTempPath` selects the writable directory used for that storage.
