Inside a method definition, executes the ensure clause, if present, and then returns control to the context of the method call. Takes an optional argument (defaulting to nil), which serves as the return value of the method. Multiple values in argument position will be returned in an array.

   def three
     return 3
   ensure
     puts "Enjoy the 3!"
   end

   a = three    # Enjoy the 3!
   puts a   # 3

Inside a code block, the behavior of return depends on whether or not the block
constitutes the body of a regular Proc object or a lambda-style Proc object. In
the case of a lambda, return causes execution of the block to terminate. In the
case of a regular Proc, return attempts to return from the enclosing method. If
there is no enclosing method, it‘s an error.

   ruby -e 'Proc.new {return}.call'
   => -e:1:in `block in <main>': unexpected return (LocalJumpError)

   ruby19 -e 'p lambda {return 3}.call'
   => 3
