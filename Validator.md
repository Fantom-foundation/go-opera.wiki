# Validator

## Validator role

Validator has exactly one role in DAG aBFT Lachesis consensus - it creates and signs DAG vertices (events).
Check out [consensus algorithm](Lachesis).

Aside consensus algorithm, validator and delegators can also vote in the [governance contract](https://github.com/Fantom-foundation/fantom-govern).

## Validator group
When a epoch starts, validators group for the epoch are decided and their stakes 
are fixed for the entire epoch. 
After an epoch gets sealed, a new validators group will be calculated based on the validators list given at the end of the sealed epoch.

Check out [Validator group](Epoch).
