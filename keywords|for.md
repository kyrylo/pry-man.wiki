A loop constructor, used with in:

   for a in [1,2,3,4,5] do
     puts a * 10
   end

for is generally considered less idiomatic than each; indeed, for calls each,
and is thus essentially a wrapper around it.

   obj = Object.new

   def obj.each
     yield 1; yield 2
   end

   for a in obj
     puts a
   end

   # Output:
   #=> 1
   #=> 2

However, the difference between for and each is that for does not introduce a
new scope.

   for a in [1, 2]
     n = 1000
   end
   puts n

   # Output:
   #=> 1000

The do keyword may optionally appear at the end of the for expression:

   for a in array do
     # etc.

* Execute also: ? in
* Execute also: ? Array#each
