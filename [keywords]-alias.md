Used to make synonyms of methods. This is *not* similar to {Module#alias_method}.
This is a keyword, and not a method call. Note that there's no comma in between
the arguments. The call is happening at compile-time.

@example Basic Usage
    def old_name
      2015
    end
    alias new_name old_name

    new_name #=> 2015
@example Decorators
    alias orig_foo foo
    def foo
      4 + orig_foo
    end
  
    foo #=> 7

  # See also Rails's alias_method_chain for a formalization of this idiom.

See also: http://kresimirbojcic.com/2011/12/01/decorators-in-ruby.html
