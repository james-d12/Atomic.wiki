## Installation

### Terminal

1. Open a terminal program such as powershell, the command prompt, or any other terminal application.
2. Run ```git clone https://github.com/james-d12/Atomic.git```
3. Copy the ```Atomic/include``` folder to the C++ project you wish to use it with.
4. Include the ```atomic.hpp``` file in any of your project files that you wish to use Atomic with.
5. Compile your code as normal.
6. Done!

### Web
1. Go to https://github.com/james-d12/Atomic
2. Click 'Code' and select 'Download Zip' 
3. Extract the downloaded archived file. 
4. Copy the ```Atomic/include``` folder to the C++ project you wish to use it with.
5. Include the ```atomic.hpp``` file in any of your project files that you wish to use Atomic with.
6. Compile your code as normal.
7. Done!


## Usage

Using Atomic is as easy as including any of the header files and using any of the tools provided by the library. There are plenty of example files located in the [example](https://github.com/james-d12/Atomic/tree/main/example) folder.

Below is a small example of using Atomic's linear algebra components in an application:

```cpp
#include <iostream>
#include <atomic/linear-algebra.hpp>

int main()
{
    atomic::linalg::dvector<float> v3 = { 10.5f, 100.5f, 25.5f };
    atomic::linalg::fvector<float, 3> v4 = { 75.6f, 12.54f, 10.54f };
    atomic::linalg::dvector<float> exp3 = { 739.5f, 1817.13f, -7466.13f };
    atomic::linalg::dvector<float> exp4 = { -739.5f - 1817.13f, 7466.13f };

    auto res3 = cross_product(v3, v4);
    auto res4 = cross_product(v4, v3);

    return 0;
}
```