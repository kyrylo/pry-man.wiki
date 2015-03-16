Paired with a terminating end, constitutes a method definition. Starts a new
local scope; local variables in existence when the def block is entered are not
in scope in the block, and local variables created in the block do not survive
beyond the block.

def can be used either with or without a specific object:

  * def method_name
  * def object.singleton_method_name

The parameter list comes after the method name, and can (and usually is) wrapped
in parentheses.

* Execute also: ? end
