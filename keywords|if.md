Ruby's basic conditional statement constructor. if evaluates its argument and
branches on the result. Additional branches can be added to an if statement with
else and elsif.

   if m.score > n.score
     puts "m wins!"
   elsif n.score > m.score
     puts "n wins!"
   else
     puts "Tie!"
   end

An if statement can have more than one elsif clause (or none), but can only have
one else clause (or none). The else clause must come at the end of the entire
statement.

if can also be used in modifier position:

   puts "You lose" if y.score < 10

then may optionally follow an if condition:

   if y.score.nil? then
     puts "Have you even played the game?"
   end

* Execute also: ? unless
* Execute also: ? else
* Execute also: ? elsif
