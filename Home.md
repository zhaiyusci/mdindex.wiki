Welcome to the mdindex wiki!

First thing you should notice is that the work based on the standard container `vector`.
[Learn more](https://en.cppreference.com/w/cpp/container/vector) about `vector` class if you are not familiar with it.

In this work, `mdindex` class is implemented.  To use this class, include the head file
```cpp
#include "path/to/mdindex.h"
```
The method listed below:

## Initialization

```cpp
mdindex(const std::vector <int> &max);
```
Set the integer in max as the largest number of each dimension.  For example, you have

```cpp
std::vector<int> max{3,4,5};
```
This means here we have a three-dimension problem where the number of discrete points in each dimension is 3, 4, or 5, respectively.

Then you can write
```cpp
mdindex in(max);
```
to have a multi-dimension index object.

```cpp
mdindex(const mdindex& rhs);
```
The make a copy of `rhs`.

## Set the status
```cpp
mdindex::reset();
```
Set all the index to 0

## Change the index
+ `++` `--` operators.  To the next or previous one.
+ `+=` `-=` operators.  Run more steps.

You should notice as we are using C++, the index runs from `0` to `(max-1)`.
If it runs out of range, a runtime error is thrown.


## Check the current index
```cpp
mdindex::current();
```
returns the vector contains the indices.
```cpp
mdindex::max();
```
returns the vector contains the max number of each dimension.
```cpp
mdindex::totalindex();
```
returns the overall index of the current one.





