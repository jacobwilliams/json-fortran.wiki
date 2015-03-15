# List of un-exercised procedures

This is a list of some of the un-exercised procedures compiled from the coverage information posted to [coveralls](https://coveralls.io/r/jacobwilliams/json-fortran). Please try to keep this list up to date as tests are added.

## Un-exercised procedures
Many of the procedures below are private specific procedures only accessible through a public overloaded interface, so to test them the generic procedure must be called with the correct arguments to resolve to an un-exercised specific procedure. Where possible, the generic name has been noted next to the specific name. If more than one specific procedure is un-exercised per generic, they are listed nested under the name of the generic.

### `json_file` methods
* [ ] `json_file%print_file`
  * [ ] `json_file_print_1`
  * [ ] `json_file_print_2`
* [ ] `json_file%get`
  * [ ] `json_file_get_logical_vec`

### `json_value` procedures
* [ ] `json_value_remove_if_present` (`json_remove_if_present`)

### other procedures
* [ ] `json_get`
  * [ ] `json_get_logical_vec`

## Un-exercised optional arguments
* [ ] `n_children` in `json_info`
* [ ] `destroy` in `json_value_remove`
* [ ] in `json_value_add_string_vec`
  * [ ] `trim_str`
  * [ ] `adjustl_str`


