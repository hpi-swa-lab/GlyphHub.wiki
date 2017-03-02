> This document only contains proposals and no final decisions. Please try the recommendations and check whether they work for you.

## 1. Embrace cascades
All widget composition and setter functions always return `self`. You won't even need to put a `yourself` in almost all cases. Try using as little temporary variables and mentions of the same variable as possible to make functions more concise and allow readers to get a view of all instantiated widgets at once.

## 2. Build from the most inner to the most outer
To be able to use the most cascades, always start declaring the inner most widgets first and finish with the top-level (or container). Essentially, the return of a function should always be similar to this:
```
^BTTopLevel new
  add: child1;
  add: child2;
  fit
```

## 3. Avoid overriding color schemes
Color schemes 