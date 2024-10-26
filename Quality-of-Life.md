# Translation patch

Patch translation code to return their non-lowercased version, in case no translation is found.  
Effectively patches the infamous "trait lowercasing" bug, ever so common in scenario creation.  
The absence of side effects is not guaranteed.  

# Disease shape patch

Reorders the disease shape list into the basegame ordering, and removes the mysterious empty value present.