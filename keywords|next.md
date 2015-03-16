Bumps an iterator, or a while or until block,to the next iteration,
unconditionally and without executing whatever may remain of the block.

   [0,1,2,3,4].each do |n|
     next unless n > 2
     puts "Big number: #{n}"
   end

   # Output
   #=> Big number: 3
   #=> Big number: 4

next is typically used in cases like iterating through a list of files and
taking action (or not) depending on the filename.

next can take a value, which will be the value returned for the current
iteration of the block.

   sizes = [0,1,2,3,4].map do |n|
     next("big") if n > 2
     puts "Small number detected!"
     "small"
   end

   p sizes

   # Output
   #=> Small number detected!
   #=> Small number detected!
   #=> Small number detected!
   #=> ["small", "small", "small", "big", "big"]

Execute also: ? break
