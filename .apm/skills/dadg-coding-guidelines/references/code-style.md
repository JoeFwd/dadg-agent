# Code style

How C# in DADG should be laid out. This file covers breathing room, not naming or design. It
exists because dense code hides the decisions inside it.

## Braces are never optional

Every `if`, `else`, `foreach`, `for` and `while` gets braces, with its body on its own line. This
holds even when the body is a single `return`, `continue` or call.

```csharp
// no
if (party == null) return null;
if (!donorInBattle) ready.Add(capture);

// yes
if (party == null)
{
    return null;
}

if (!donorInBattle)
{
    ready.Add(capture);
}
```

This rule is about statements. Expression-bodied members, ternaries, null-coalescing and LINQ
chains are single expressions, so they keep their compact forms.

```csharp
private InvasionData? GetConfiguration(Invasion invasion) =>
    _spawnDao.FindByPartyTemplateId(invasion.SpawnTemplateId)?.Invasion;

private static string SkipReason(ReinforcementOutcome outcome) =>
    outcome == ReinforcementOutcome.CapitalUnavailable ? "no_held_capital_to_reinforce" :
    outcome == ReinforcementOutcome.FactionStrengthReached ? "faction_strength" :
    "configuration_changed";
```

## A method is a few paragraphs, not one

Separate semantic blocks with a single blank line. A block is one step of the method's story:
look something up, refuse the cases you cannot handle, do the work, report it. Never use two blank
lines in a row. Three or four paragraphs is fine. A method that needs eight wants splitting.

The usual shape:

```csharp
public void Something(...)
{
    <look up what this step needs>

    <guards that refuse, each with braces>

    <the work>

    <log or return the result>
}
```

## Keep a local next to the block that uses it

Do not hoist every declaration to the top of the method. Introduce a value in the paragraph that
needs it, so that the guard that rejects it sits right underneath.

## A comment opens the block it explains

Put a comment on the line above the block it is about, with a blank line before the comment
(unless the block is the first thing in the method). A comment glued to the end of the previous
paragraph reads as a footnote to the wrong statement.

## A field is named for what it holds

A private field holding a collaborator takes the name of its type, camelCased. For an interface,
drop the leading `I`.

```csharp
// no
private readonly SpawnDao _spawns;
private readonly DynamicSpawnData _parties;
private readonly IInvasionReinforcementQuery _campaign;

// yes
private readonly SpawnDao _spawnDao;
private readonly DynamicSpawnData _dynamicSpawnData;
private readonly IInvasionReinforcementQuery _invasionReinforcementQuery;
```

A shortened name reads like a concept or a collection. `_spawns` sounds like a list of spawns and
`_correlation` like a number, so you have to go back to the declaration to find out what the
thing is. The type already answers that, so use it.

This rule is for fields holding a named collaborator. Primitives, flags, delegates and
collections have no useful type name, so they keep descriptive names: `bool _initialized`,
`Func<int, int> _randomIndex`, `Dictionary<string, bool> _coastalBySettlementId`. Locals and
parameters are unaffected, because they are read next to their own declaration.

## Before and after

Here is a method's opening as first written. It has four unrelated steps with no seam between
them, and one-line guards you have to read character by character:

```csharp
Foothold? previousFoothold = _state.FindFoothold(settlement.StringId);
_state.ObserveOwner(settlement.StringId, settlement.OwnerClan?.StringId);
if (previousFoothold != null && _state.FindFoothold(settlement.StringId) == null)
    Logger.Info("Coastal foothold lost: clan=" + previousFoothold.ClanId + " town=" + settlement.StringId);
if (!settlement.IsTown || detail != ChangeOwnerOfSettlementAction.ChangeOwnerOfSettlementDetail.BySiege) return null;
MobileParty? party = capturer?.PartyBelongedTo;
if (party == null) return null;
```

The same code, with the seams put back:

```csharp
Foothold? previousFoothold = _state.FindFoothold(settlement.StringId);
_state.ObserveOwner(settlement.StringId, settlement.OwnerClan?.StringId);

if (previousFoothold != null && _state.FindFoothold(settlement.StringId) == null)
{
    Logger.Info("Coastal foothold lost: clan=" + previousFoothold.ClanId +
                " town=" + settlement.StringId);
}

if (!settlement.IsTown || detail != ChangeOwnerOfSettlementAction.ChangeOwnerOfSettlementDetail.BySiege)
{
    return null;
}

MobileParty? party = capturer?.PartyBelongedTo;

if (party == null)
{
    return null;
}
```

## Scope

New and edited code follows these rules. Reformatting a file that nobody is otherwise touching is
not worth doing as a change on its own.
