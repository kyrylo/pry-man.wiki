while takes a condition argument, and executes the code that follows (up to a
matching end delimiter) while the condition is true.

   i = 0
   while i < 10
     i += 1
   end

The value of the whole while statement is the value of the last expression
evaluated the last time through the code. If the code is not executed (because
the condition is false at the beginning of the operation), the while statement
evaluates to nil.

while can also appear in modifier position, either in a single-line statement or
in a multi-line statement using a begin/end block. In the one-line case:

   i = 0 i += 1 while i < 10

The leading code is not executed at all if the condition is false at the
start. However, in the "begin"-block case:

   i = 0
   begin
     i += 1
     puts i
   end while i < 10

The block will be executed at least once, before the condition is tested the
first time.

* Execute also: ? until
