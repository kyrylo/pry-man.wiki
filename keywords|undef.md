Undefines a given method, for the class or module in which it‘s called. If the
method is defined higher up in the lookup path (such as by a superclass), it can
still be called by instances classes higher up.

   class C
     def m
       "Hi"
     end
   end
   class D < C
   end
   class E < D
   end

   class D
     undef m
   end

   C.new.m   # Hi
   D.new.m   # error
   E.new.m   # error

Note that the argument to undef is a method name, not a symbol or string.
