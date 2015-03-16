Boolean negation.

   not true  # false
   not 10    # false
   not false # true

Similar in effect to the negating bang (!), but has lower precedence:

  not 3 == 4 # true; interpreted as not (3 == 4)
  !3 == 4    # false; interpreted as (!3) == 4, i.e., false == 4

The unary ! also differs in that it can be overridden.
