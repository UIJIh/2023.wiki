# ✏️인프런 홍정모의 따라하며 배우는 C++
[+ reference](https://ansohxxn.github.io/cpp/chapter7-3/)

***

## Function Pointers
- **함수도 포인터다!!** : 주소를 가지고 있단 뜻
- int(*fcnptr)() = func;
- fcnptr 포인터가 가리키는 것을 return()할건데 return 타입은 int형, 그런데 func 주소 대입 -> func의 리턴값() 출력
- 대입하려는 파라미터 리턴 타입과 함수 리턴 타입 일치해야 함!!
- 함수 포인터에 다른 함수를 대입을 하려면 **리턴타입, 매개변수타입, 매개변수의 개수**가 서로 일치해야 가능

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/a62e4694-3c9f-4ff5-a532-cf49331b1624">

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/bb43c442-a1e7-492a-90a9-0c3822b032be">

```cpp
int func(int x)
{
    return x;
}

int main()
{
    cout << func << endl; 
    int (*funcptr)(int) = func;  // (int) <- parameter (int x)니까
    cout << funcptr << endl; 

    cout << funcptr(5) << endl;  // func 함수의 주소를 가지고 있는 포인터 funcptr로 fun 함수를 사용
}
```

### 함수 포인터를 parameter로 넘기기 

#### - 함수 포인터 없이
```cpp
void printNumbers(const array<int, 10> &my_array, bool print_even)
{
    for (auto element : my_array)
    {
        if (print_even && element % 2 == 0) cout << element;
        if (!print_even && element % 2 == 1) cout << element;
    }
    cout << endl;
}
int main()
{
    std::array<int, 10> my_array{ 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };

    printNumbers(my_array, true); // 짝수인 원소만 출력
    printNumbers(my_array, false); // 홀수인 원소만 출력
}
```

#### - 함수 포인터 사용

```cpp
bool isEven(const int & number)
{
    if (number % 2 == 0) return true;
}

bool isOdd(const int & number)
{
    if (number % 2 != 1) return true;
}

void printNumbers(const array<int, 10> &my_array, bool(*check_fcn)(const int &))
{
    for (auto element : my_array)
    {
        if (check_fcn(element) == true) cout << element;
    }
    cout << endl;
}

int main()
{
    std::array<int, 10> my_array{ 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };

    printNumbers(my_array, isEven); // 짝수인 원소만 출력
    printNumbers(my_array, isOdd); // 홀수인 원소만 출력
}
```

```cpp
```

```cpp
```

```cpp
```

```cpp
```

```cpp
```

```cpp
```

```cpp
```

```cpp
```

```cpp
```

```cpp
```

```cpp
```

```cpp
```
```cpp
```

```cpp
```

```cpp
```

```cpp
```

```cpp
```

```cpp
```

```cpp
```

```cpp
```

```cpp
```

```cpp
```

```cpp
```

```cpp
```