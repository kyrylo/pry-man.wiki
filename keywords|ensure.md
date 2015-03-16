Marks the final, optional clause of a begin/end block, generally in cases where
the block also contains a rescue clause. The code in the ensure clause is
guaranteed to be executed, whether control flows to the rescue block or not.

   begin
     1/0
   rescue ZeroDivisionError
     puts "Can't do that!"
   ensure
     puts "That was fun!"
   end

   # Output
   #=> Can't do that!
   #=> That was fun!

If the statement 1/0 is changed to something harmless, like 1/1, the rescue
clause will not be executed but the ensure clause still will.

* Execute also: ? begin
* Execute also: ? rescue
