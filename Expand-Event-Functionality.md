Adds more functionality in the UI for further integration and customizability.

# Features

- Forced mutation
- Trait un/locking

## Forced mutation

A list of traits can be picked, and when the event runs, it will follow the steps:
- any traits that are already evolved are trimmed
- any traits that aren't yet available are trimmed
- any traits that can't be mutated at this time (e.g. a Transmission when the player does not have the Transmission mutation gene) are trimmed  
After which, a random trait is picked out of the remaining.  
(or none, if none are left)

## Trait un/locking

Main page: [Terminology/Event locked](https://github.com/9thCore/SCPlus/wiki/Terminology#event-locked)

Two lists of traits can be picked.
The first features traits that will be event locked when the event fires.  
The second features traits that will be event unlocked when the event fires.