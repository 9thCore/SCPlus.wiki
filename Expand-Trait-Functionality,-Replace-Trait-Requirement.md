# Expand Trait Functionality

## Event lock  
Exposes the [eventLocked](https://github.com/9thCore/SCPlus/wiki/Terminology#event-locked) property of traits.  
If set, requires an event to unlock, else it will not be visible.

# Replace Trait Requirement

Requires the former patch to work.  
Replaces the dependency lists in traits with custom implementations, that allow two things:  
- more than 3 requirements per type (and/or)
- the usage of inverted dependencies: traits that must *not* be evolved for the current trait to become available