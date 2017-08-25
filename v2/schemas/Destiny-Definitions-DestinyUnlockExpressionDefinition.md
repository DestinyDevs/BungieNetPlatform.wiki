<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Where the sausage gets made.  Unlock Expressions are the foundation of the game's gating
mechanics and investment-related restrictions.  They can test Unlock Flags and Unlock Values
for certain states, using a sufficient amount of logical operators such that
unlock expressions are effectively Turing complete.

Use UnlockExpressionParser to evaluate expressions using an IUnlockContext parsed from Babel.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
scope | [[Destiny.DestinyGatingScope|Destiny-DestinyGatingScope]] | A shortcut for determining the most restrictive gating that this expression performs.<br/>See the DestinyGatingScope enum's documentation for more details.

## Example
```javascript
{
    // Type: [[Destiny.DestinyGatingScope|Destiny-DestinyGatingScope]]
    "scope": 0
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyUnlockExpressionDefinition.html#schema_Destiny-Definitions-DestinyUnlockExpressionDefinition
