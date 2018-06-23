To set various options for parsing, file format, and data access, use the optional arguments to the various `initialize()` routines. See the documentation for [`json_initialize()`](http://jacobwilliams.github.io/json-fortran/proc/json_initialize.html) for details.

### Example

```fortran
program main

  use json_module
  implicit none

  type(json_file) :: json

  ! to parse a JSON file with "#" comments, and if 
  ! there are any errors, then stop immediately:
  call json%initialize(stop_on_error = .true., &
                     comment_char = '#')

  call json%load_file(filename='myfile.json') ! load the file
  call json%print_file() ! print to the console
  call json%destroy() ! free memory

end program main
```