Causes unconditional termination of a code block or while or until block, with
control transfered to the line after the block.

   ['a', 'b', 'c'].each do |i|
     print i
     9000.times do |j|
       break if j > 2
       print j
     end
   end
   puts

   #=> a012b012c012

If given an argument, returns that argument as the value of the terminated
block.

   x = loop do break 3 end
   p x
   # => 3

* Execute also: ? next
