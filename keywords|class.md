Opens a class definition block. Takes either a constant name or an expression of
the form << object. In the latter case, opens a definition block for the
singleton class of object.

Classes may be opened more than once, and methods and constants added during
those subsequent openings. class blocks have their own local scope; local
variables in scope already are not visible inside the block, and variables
created inside the block do not survive the block.

   class Person
     def name=(name)
       @name = name
     end
   end

   david = Person.new
   class << david
     def name=(name)
       if name == "David"
         @name = name
       else
         puts "Please don't name me other than David!"
       end
     end
   end

   david.name = "Joe" # Please don't name me other than David!"
   joe = Person.new
   joe.name = "Joe"

Inside a class block, self is set to the class object whose block it is. Thus
it‘s possible to write class methods (i.e., singleton methods on class objects)
by referring to self:

  class Person
    def self.species
      "Homo sapiens"
    end
  end
