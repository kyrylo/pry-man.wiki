Boolean conjunction. Only evaluates to `true` if both its left and right side
are true.

``` Truth table
  true  and true  #=> true
  false and true  #=> false
  true  and false #=> false
  false and false #=> false
```

The `and` operator is lower precedence operator than `&&`, so

```
  an_expression and another_expression
```

is roughly equivalent to

```
  (an_expression) && (another_expression)
```

``` Precedence
  true and not false #=> true
  true && not false #=> SyntaxError
  a = true and false; a #=> true
  a = true && false; a #=> false
```

* Execute also: ? &&
* See also: [difference between "and", "&&", "or", "and"](http://goo.gl/n9zfSe)
* See also: [operator precedence](http://goo.gl/mXYHgu)

