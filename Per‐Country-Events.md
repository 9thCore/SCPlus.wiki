# General

A per-country event is an event that will attempt to run for every country.  
It will not run for every country at once, but individually.  

Normal event rules apply with regards to the Event Counter.  
It will be highlighted in a light blue in editor to differentiate it from normal events.  
Any country-specific variable can be used even without a country condition.

### Note: this is nothing more than a simplfication - syntactic sugar, if you will.  
It's still a normal event, at the end of the day.  
What events cannot do, this cannot either.  

Works in conjunction with [Expanded Event Functionality](https://github.com/9thCore/SCPlus/wiki/Expand-Event-Functionality).

# Technical info

Really, it just expands to an event per country when saving (and contracts back down when loading).  