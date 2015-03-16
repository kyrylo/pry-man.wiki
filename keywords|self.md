self is the "current object" and the default receiver of messages (method calls)
for which no explicit receiver is specified. Which object plays the role of self
depends on the context.

* In a method, the object on which the method was called is self
* In a class or module definition (but outside of any method definition
  contained therein), self is the class or module object being defined.
* In a code block associated with a call to class_eval (aka module_eval), self
  is the class (or module) on which the method was called.
* In a block associated with a call to instance_eval or instance_exec, self is
the object on which the method was called.

self automatically receives message that don‘t have an explicit receiver:

   class String
     def upcase_and_reverse
       upcase.reverse
     end
   end

In this method definition, the message upcase goes to self, which is whatever
string calls the method.
