# Overview
This page goes over any required information for new developers / contributors to the project.

## Folder Structure
- **include/**: This is where all the actual *.hpp files are located for Atomic.
- **tests/**: This is where all the test related files are located for Atomic.
- **example/**: This is where all the example related files are located for Atomic.
- **docs/**: This is where the documentation is kept for Atomic (Reference and Regular Documentation). 

## Coding Style: 
The coding style is as follows:

### Naming
- **Functions**: Functions are named using 'snake_case' e.g. (calculate_dot_product)
- **Classes & Structs**: Classes & Structs are named using 'snake_case' e.g. (line_segment)
- **Variables**: Variables are named using 'snake_case' e.g. (my_variable)
- **Constants**: Constants are named using all capital letters e.g. (MY_CONSTANT)
- **Enums**: Enumerations are named with 'PascalCase' e.g. (MyEnum)
- **Namespaces**: Namespaces are named in all lowercase letters in one word e.g. (mynamespace)
- **Template Parameters**: Template Parameters are named in all capital letters e.g. (template<typename<T>>)