In Heinzel you can create your own modules.

First, create a module file in the modules folder
The main program handles 3 functions:
get_initial_list(), handle_entry(value), handle_click(selected).

## get_initial_list()
In this function, you must pass an initial list.
For example:
```
def get_initial_list():
    return []
```
## handle_entry(value)
In this function, in this function you process the entered value ( in the value variable ). And return new list.
For example:
```
def handle_entry(value):
    new_output = value*2
    return new_output
```
