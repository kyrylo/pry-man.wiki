Not to be confused with lower-case `begin`. Designates, via code block, code
to be executed unconditionally before sequential execution of the program
begins. Sometimes used to simulate forward references to methods.

```
  p 3
  BEGIN { p 1 }
  p 4
  BEGIN { p 2 }
  # prints these out as 1, 2, 3, 4
```

This works because the whole file gets parsed at the beginning (even though
'class' and 'def' lines are not executed early), so the interpreter can reorder
these statements.

* Execute also: ? END