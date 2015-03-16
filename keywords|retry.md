Inside a rescue clause, retry causes Ruby to return to the top of the enclosing
code (the begin keyword, or top of method or block) and try executing the code
again.

   a = 0
   begin
     1/a
   rescue ZeroDivisionError => e
     puts e.message
     puts "Let's try that again..."
     a = 1
     retry
   end
   puts "That's better!"
