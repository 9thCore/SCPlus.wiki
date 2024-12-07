# Lift Variable Type Check

Remove the disease type restriction on variables.  
Results in minor collisions regarding translation (Vampire & Z Com forts), but overall stable.

# Expose More Variables

All variables exposed by SCPlus are prefixed with `[+]`.  
Useful information is available in the ` ? ` help tooltip, similar to base variables.

# Widen Variable Accessibility

Increases the accessibility of certain variables, such as 'Cure Complete Flag' (allowing it to be set).  
Affected variables will have the `[+] Widened access` (translated to language, if possible) suffix applied to their tooltip.

# Describe Variable Type

Shows the type of the selected variable. Affects all variables.  
The variable's tooltip will be prefixed with `[+] Type: TYPE` (translated to langauge, if possible). Possible types are as follows:  
- `Single`: floating point value; can store a fractional part besides the whole part, but may become less accurate the farther it is from 0
- `Int32`: whole number; can store a value from `-2 147 483 648` to `2 147 483 647`, but only whole numbers (fractional part gets truncated off)
- `Int64`: whole number; can store a value from `-9 223 372 036 854 775 808` to `9 223 372 036 854 775 807`, but only whole numbers (fractional part gets truncated off)
- `Boolean`: truth value; can store either `True` or `False`, and cannot be used in equations

If it's not any of the above, then it's an `Enum`: can store one of a few, limited options (dropdown), and cannot be used in equations