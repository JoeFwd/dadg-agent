# Coding rules

How C# in DADG should be designed. Layout (braces, paragraphs, comments, field names) lives in
[code-style.md](code-style.md). This file is about where code goes and how its parts meet.

## Hexagonal: the domain never sees Bannerlord

Game rules live in plain classes that take and return plain data: ids as `string`, counts as
`int`, small `readonly struct`s. These classes live in `DellarteDellaGuerra.Domain`, which has
no `TaleWorlds.*` reference. Everything that touches `TaleWorlds.*` is an adapter in
`DellarteDellaGuerra.Infrastructure` (or the `DellarteDellaGuerra` application project). The
domain reaches it through an interface that the domain owns.

| Project | Holds |
|---|---|
| `DellarteDellaGuerra.Domain` | Rules, plain data, and the port interfaces those rules call |
| `DellarteDellaGuerra.Infrastructure` | Adapters implementing the ports, Harmony patches, events |
| `DellarteDellaGuerra` | Application and feature logic: campaign/mission behaviours and use cases |
| `DellarteDellaGuerra.Integration` | Composition root: `SubModule` and `DI/DadgServiceContainer.cs` |

Group by feature. Each feature is a folder and namespace that has the same name in every
project, such as `Combat`, `Titles`, `SiegeEngines` and `Tournament`. Tests mirror the same
folders in the matching `*.Tests` project.

- A port interface carries no TaleWorlds type, in neither a parameter nor a return value.
  `FindIn(string settlementId)` is right. `FindIn(Settlement settlement)` is not.
- The adapter does the translation. It finds the `Settlement` or `MobileParty` by id, reads what
  the domain asked for, and hands back plain data.
- A decision belongs in the domain even when the adapter could make it. Take a fallback such as
  `FindGarrisonWagePerMan(capital) ?? FindAverageWage()`. Choosing between the two numbers is a
  rule, so the adapter exposes both and the use case chooses.

## An interface is a set of methods

An interface exists so that a use case can ask for something or have something done. It names
behaviour (`HasGarrison`, `DrawFromGarrison`, `Give`). It is not a bag of data properties. Data
travels in structs, and behaviour sits behind interfaces.

Split an interface by who uses it. If one use case only deposits and another only reads, give
them two interfaces, even when one adapter implements both.

## Small classes, one reason to change

A class stays under about 200 lines and does one job. When a change would push a class past that
size, or add a second job, split it first. Make one class per responsibility, each injected
through the composition root. An adapter that keeps a daily update, a siege preference, alliances
and a save format is four classes, not one.

The SOLID principles apply:

- **Single responsibility.** A class has one reason to change. A rule holder holds one family of
  rules: target choice, landing sites and siege scores are separate holders.
- **Open/closed.** Extend behaviour with a new class or a decorated `GameModel`. Do not grow a
  `switch` or add a flag in an existing class.
- **Liskov substitution.** An implementation honours the whole contract of its interface. A fake
  in a test behaves like the adapter it stands in for.
- **Interface segregation.** Split interfaces by the use case that calls them (see above).
- **Dependency inversion.** Use cases depend on ports the domain owns, never on adapters or
  `TaleWorlds.*` types (see above).

Splitting is a refactor: it moves code without changing behaviour, so the existing tests pass
unchanged. Make the split its own step, before or after a behaviour change, never mixed into one.

## No public static methods

Collaborators are objects. The composition root creates them and passes them in through
constructors. A rule holder is a `sealed class` with instance methods, injected where it is used.
It is not a static class called by name. Every dependency then shows in the constructor and can
be replaced in a test.

- `private static` helpers are fine, because they are implementation details of their own class.
- Public statics that the framework requires are exempt: Harmony patch methods,
  `[CommandLineArgumentFunction]` cheats, extension methods and the entry point.
- Do not add new public static members. Remove existing ones only in code you are already
  changing, not as a drive-by.

## No `internal`

Types and members are `public` or `private`. `internal` hides nothing that matters in a mod and
gets in the way of tests and of other modules.

## Prefer the game's extension points over Harmony

Before writing a patch, look for a Bannerlord seam: a `GameModel` to decorate, a campaign or
mission event, a `CampaignBehaviorBase` or a `MissionBehavior`. A Harmony patch is the last
resort, for behaviour that vanilla offers no hook for.

## Every rule has a unit test

Test use cases and rule holders in the `*.Tests` project that mirrors their project (xUnit). Test
them through their ports, with small hand-written fakes standing in for the adapters. Every
behaviour change or bug fix comes with the test that pins it down.

```powershell
dotnet test DellarteDellaGuerra.sln
```

## Scope

New and edited code follows these rules. Converting untouched code to these rules is a refactor
of its own, done when asked, never slipped into an unrelated change.
