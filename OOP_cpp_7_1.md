# ✏️인프런 홍정모의 따라하며 배우는 C++


## Parameter & Argument 구분
- arguments == actual parameters

```cpp
#include <iostream>

using namespace std;

int foo(int x, int y);

int foo(int x, int y)
{
	return x + y;
}

int main()
{
	int x = 1, y = 2;
	
	foo(6, 7); // 6, 7 : arguments, actual parameters
	foo(x, y + 1); // 1, 3 : arguments

}
```


## Passing Arguments by Value (Call by Value)
```cpp
```

```cpp
```