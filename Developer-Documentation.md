# Developer Documentation
## Overview
* [Repository Structure](#Repository-Structure)
* [Coding Style](#Coding-Style)
  * [Code](#Code)
  * [File](#File)
* [Contributing](#Contributing)

## Repository Structure
```
├── .github/
|   └──workflows/
├── cmake/
├── docs/
├── example/
├── include/
├── other/
└── tests/
    └──unit/
    └──performance/
```

- ```.github/``` This contains github related files including the workflow files governing the 'actions' tab.
- ```cmake/``` This is where any utility cmake files are kept. 
- ```docs/``` This is where the documentation is kept for Atomic (Reference and Regular Documentation). 
- ```example/``` This is where all the example related files are located for Atomic.
- ```include/``` This is where all the actual *.hpp files are located for Atomic.
- ```tests/``` This is where all the test related files are located for Atomic.
- ```other/``` This is where any other data is kept like images. 

## Coding Style: 

### Code
- **Functions**: are named using 'snake_case' e.g. (my_function)
- **Classes & Structs**: are named using 'snake_case' e.g. (my_class)
- **Variables**: are named using 'snake_case' e.g. (my_variable)
- **Constants**: are named using all capital letters e.g. (MY_CONSTANT)
- **Enums**: are named with 'PascalCase' e.g. (MyEnum)
- **Namespaces**: are named in all lowercase letters in one word e.g. (mynamespace)
- **Template Parameters**: are named in all capital letters e.g. (template<typename<T>>)

### File
- **Name**: are named using 'snake_case' e.g. (my_file)
- **Extension**: 
  - **.hpp**: When the definition and declaration are in the same file.
  - **.cpp**: When the definition is in the file.
  - **.h**: When the declaration is in the file.

## Contributing: 

To contribute please read the [contributing](https://github.com/james-d12/Atomic/blob/docs-maintenance/CONTRIBUTING.md) guidelines.

