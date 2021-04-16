# Atomic

## What is it?
Atomic is a general purpose, header only,  C++ library, that aims to include features that are not present the in current C++ standard. It has no real focus on subject and is instead a collection of classes, functions, tools, etc that I have found to be useful over my time developing C++ code. 

## How do I use it?
You can easily and readily integrate the Atomic library into your current C++ code as a result of it being a header only library. This means that it does not require independent compilation beforehand to use the features in your own C++ code. As a result, simply downloading the latest release and including the 'atomic.hpp' file (with the source files) is enough to get started. 

## What are the requirements?
Atomic is entirely third-party free and is only dependent on C++ based dependencies such as the STD and STL libraries that are included on most if not all platforms and compilers. It has been thoroughly tested on a variety of platforms including Windows and Linux operating systems. In addition to this, it also has been tested on a wide variety of compilers such as MSVC, CLANG and GCC.

## Features
Atomic has a continually growing number of features, with the current release it has: 

**Matrices**
- Can create NxM matrices of type T.
- Supports row and column major ordering for matrices. 
- Can be managed using fixed or dynamic memory management, and work together. 
- Matrix Arithmetic operations can be performed between varying types of matrices. (e.g. dynamic 4x3 integer matrix multiplied by a fixed 3x4 real matrix)#

**Vectors**
- Can create N-dimensional vectors of type T 
- Can and can be managed using fixed or dynamic memory management. 
- Arithmetic and comparison operations can be performed between varying types and dimensions of vectors. (e.g. a vector4 multiplied by a vector2)

**Other**
- Can create Quarternions of type T (Fixed as quarternions have a fixed number of components - x,y,w,z)
- Contains basic structures for geometrical structures like rays, segments and lines.
- Contains basic random number generation for a variety of arithmetic types.



 