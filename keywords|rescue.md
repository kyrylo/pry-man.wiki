Designates an exception-handling clause. Can occur either inside a begin...end
block, inside a method definition (which implies begin), or in modifier position
(at the end of a statement).

By default, rescue only intercepts StandardError and its descendants, but you
can specify which exceptions you want handled, as arguments. (This technique
does not work when rescue is in statement-modifier position.) Moreover, you can
have more than one rescue clause, allowing for fine-grained handling of
different exceptions.

In a method (note that raise with no argument, in a rescue clause, re-raises the
exception that‘s being handled):

   def file_reverser(file)
     File.open(file) {|fh| puts fh.readlines.reverse }
   rescue Errno::ENOENT
     log "Tried to open non-existent file #{file}"
     raise
   end

In a begin/end block:

   begin
     1/0
   rescue ZeroDivisionError
     puts "No way"
   end

In statement-modifier position:

   while true
     1/0
   end rescue nil

   david = Person.find(n) rescue Person.new

rescue (except in statement-modifier position) also takes a special argument in
the following form:

   rescue => e

which will assign the given local variable to the exception object, which can
then be examined inside the rescue clause.
