Paired with end, can delimit a code block:

   array.each do |element|
     puts element * 10
   end

In this context, do/end is equivalent to curly braces, except that curly braces
have higher precedence. In this example:

   puts [1,2,3].map {|x| x * 10 }

The code block binds to map; thus the output is:

   10
   20
   30

In this version, however:

   puts [1,2,3].map do |x| x * 10 end

the code is interpreted as `puts([1,2,3].map) do |x| x * 10 end`. Since puts
doesn't take a block, the block is ignored and the statement prints the value of
the blockless [1,2,3].map (which returns an Enumerator).

do can also (optionally) appear at the end of a for/in statement.

* Execute also: ? for
* Execute also: ? in
* Execute also: ? end
