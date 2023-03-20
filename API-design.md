Welcome to the squigglepy wiki!

Scope

There are two main styles for creative coding environments - in the first you make drawing calls directly (in programming lingo, everything lives in the global scope):

```
# global scope
fill()
circle()
```

This style is simpler to read while it hides some of the implementation.


In the second style, all access goes via an object (often called `context` or `ctx`), this makes it explicit what the drawing calls operate on:

```
ctx.fill()
ctx.circle()
```