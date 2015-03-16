Denotes the end of the regular source code section of a program file. Lines
below __END__ will not be executed. Those lines will be available via the
special filehandle DATA. The following code will print out two stanzas of
personal information. Note that __END__ has to be flush left, and has to be the
only thing on its line.

   DATA.each do |line|
     first, last, phone, email = line.split('|')
    puts <<-EOM
    First name: #{first}
    Last name:  #{last}
    Phone:      #{phone}
    Email:      #{email}
       EOM
    end
  __END__
  David|Black|123-456-7890|dblack@...
  Someone|Else|321-888-8888|someone@else
