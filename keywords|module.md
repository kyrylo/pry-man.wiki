Opens a module definition block.

   module ModuleName
     # module-contents
   end

Defines a new module, or re-opens an existing module. Inside the module
definition, self is set to the module object itself. Modules in ruby are
collections of code, they have two distinct use-cases:

  1. As a Namespace. Often all of the code in a rubygem will be written in the
     same module to avoid naming collisions with code not in that Gem.

  2. As a set of shared functions. Modules can be included into Classes, which
     makes all of the methods defined in the module available to instances of
     the class. This can be used to emulate multiple-inheritance, or to divide
	 one large class into more manageable chunks.

Note that, though the class `Class` inherits from `Module`, this is more of an
implementation detail than a direct, Liskov-substitutable interface: modules
can be `include`d, `prepend`ed, `extend`ed or `using`d, while classes cannot.
On the other hand, classes can be instantiated, where modules cannot.

* Execute also: ? class
