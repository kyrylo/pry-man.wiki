Boolean or. Differs from || in that or has lower precedence. This code:

   puts "Hi" or "Bye"

is interpreted as (puts "Hi") or "Bye". Since puts "Hi" reduces to nil, the
whole expression reduces to nil or "Bye" which evaluates to "Bye". (The
side-effect printing of "Hi" does take place.)

This code, however:

   puts "Hi" || "Bye"

is interpreted as puts("Hi" || "Bye"), which reduces to puts "Hi" (since "Hi" ||
"Bye" evaluates to "Hi").

* Execute also: ? and
