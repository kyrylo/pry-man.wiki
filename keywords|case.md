The case statement operator. Case statements consist of an optional condition,
which is in the position of an argument to case, and zero or more when
clauses. The first when clause to match the condition (or to evaluate to Boolean
truth, if the condition is null) "wins", and its code stanza is executed. The
value of the case statement is the value of the successful when clause, or nil
if there is no such clause.

A case statement can end with an else clause. Each when statement can have
multiple candidate values, separated by commas.

   case x
   when 1,2,3
     puts "1, 2, or 3"
   when 10
     puts "10"
   else
     puts "Some other number"
   end

Case equality (success by a when candidate) is determined by the case-equality
or "threequal" operator, ===. The above example is equivalent to:

  if 1 === x or 2 === x or 3 === x
    puts "1, 2, or 3"
  elsif 10 === x
    puts "10"
  else
    puts "Some other number"
  end

=== is typically overriden by classes to reflect meaningful case-statement
behavior; for example, /abc/ === "string" checks for a pattern match from the
string.

* Execute also: ? when
