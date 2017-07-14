## Why is this necessary?

See next question.

## Why not just use the rule based analyzers?

Their creation requires many years of expert linguistic work specific to the language.
Most of the world's languages lack this.

ML should be able to derive rules from data without supervision.
Children are very good at this.

Morphology changes over time, ML methods can easily be retrained, rule tables need manual updating.

## Why not just use word-level approaches with more data?

The number of possible grammatical word types is just too great for this.

Morphemes carry meaning and syntactic information which we need for any downstream task.
