Designates, via code block, code to be executed just prior to program termination.

   p 1
   END { p 4 }
   p 2
   END { p 3 }
   # …prints these out as 1, 2, 3, 4
