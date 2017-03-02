> This document only contains proposals and no final decisions. Please try the recommendations and check whether they work for you.

## 0. Use the examples
Find them in the `BTExamples` class, on the class side. There are a lot of them for most use-cases and you should feel free to add new ones (or extend old ones) whenever you experiment with something cool and new or add a new widget. Generally, try grouping related widgets in a single example, rather than creating a bunch of individual examples.

## 1. Embrace cascades
All widget composition and setter functions always return `self`. You won't even need to put a `yourself` in almost all cases. Try using as little temporary variables and mentions of the same variable as possible to make functions more concise and allow readers to get a view of all instantiated widgets at once.

## 2. Build from the most inner to the most outer
To be able to use the most cascades, always start declaring the inner most widgets first and finish with the toplevel (or container). Essentially, the return of a function should always be similar to this:
```
^BTTopLevel new
  add: child1;
  add: child2;
  fit
```

## 3. Avoid overriding color schemes
> **Technical background:** Color schemes in their current state support so called "color modes", which allows e.g. badges to use an inverted color scheme (light text on dark background) while still inheriting the scheme from its parent. These modes, however, are only defined for the default colorschemes (#danger, #success, #warning, #secondary, #info) and creating with your own colors will disable modes.

In general, assigning a new color scheme is not a problem if you build a "leaf" widget (aka one that does not have children, like a label), in particular if it has a background of its own. Never assign a custom color scheme in a container widget though, as it will break color modes for all its children as well, due to the inheritance mechanism.

## 4. Use semantic containers
Any widget can act as a container if you call `withLayout` on it, however, for semantic purposes, try using `BTPage new`, which is essentially a bare widget with a layout, whenever you need a column of widgets. There is also a class side constructor `BTPage row` for horizontal containers. Both of these assign spacing by default, but you can unset it via `page spacing: 0`.

For toplevels, use the BTTopLevel class (which contains a vertical layout by default), and for dialogs the BTDialog class.

Don't subclass from `BTPage` though, always subclass from `BTWidget` and call `withLayout` if needed. `BTPage` is only for building the widget hierarchy. (Exception here is of course, if you want to build a specialized page container)

## 5. Use predefined values wherever possible
Try to use a multiple of `BTWidget class>>spacing` or `BTWidget class>>borderRadius`. If you realize that the value is to small or too high, try using e.g. `BTWidget spacing / 2` or `BTWidget spacing * 3` first.