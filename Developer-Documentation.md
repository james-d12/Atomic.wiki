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

### Naming
- **Functions**: are named using 'snake_case' e.g. (calculate_dot_product)
- **Classes & Structs**: are named using 'snake_case' e.g. (line_segment)
- **Variables**: are named using 'snake_case' e.g. (my_variable)
- **Constants**: are named using all capital letters e.g. (MY_CONSTANT)
- **Enums**: are named with 'PascalCase' e.g. (MyEnum)
- **Namespaces**: are named in all lowercase letters in one word e.g. (mynamespace)
- **Template Parameters**: are named in all capital letters e.g. (template<typename<T>>)

## Contributing: 

To contribute please read the [contributing](https://github.com/james-d12/Atomic/blob/docs-maintenance/CONTRIBUTING.md) guidelines.

