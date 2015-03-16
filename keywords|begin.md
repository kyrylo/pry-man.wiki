Not to be confused with the upper-case `BEGIN`. Together with `end`, delimits
what is commonly called a "begin" block (to distinguish it from the Proc type
of code block).

   x = something_falsy || begin
     several_steps
     go_here
     3
   end
   # Now x == 3

"Begin" blocks also serve to scope exception raising and rescue operations. A
"begin" block can have an else clause, which serves no purpose (and generates a
warning) unless there's also a rescue clause, in which case the else clause is
executed when no exception is raised.

   begin
     1/0
   rescue => e
     p e
   else
     puts 'Cannot get here with that 1/0'
   ensure
     puts 'OK then.'
   end

A "begin" block allows the use of while and until in modifier position with
multi-line statements.

   # Usage with `until` or `while`.
   begin
     i += 1
     puts i
   end until i == 10

* Execute also: ? end
