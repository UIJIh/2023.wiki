# ✏️인프런 홍정모의 따라하며 배우는 C++
## Array

```c++
int my_array[] = { 1, 2, }
int my_array[5] = { 1, 2, 3, 4, 5 } 
int my_array[] { 1, 2, 3, 4, } 

my_array[enum's];  // enum과 함께 쓸 수 있
```

```c++
#include <iostream>

using namespace std;

struct Rectangle
{
	int length; 
	int width;
};

int main() {
	cout << sizeof(Rectangle) << endl;

	Rectangle rect_arr[10];  // sizeof(Rectangle) * 10

	cout << sizeof(rect_arr) << endl;

	return 0;
}
```

**- cin 으로 받은 변수(runtime)를 정적할당된 배열에 할당할 수 없음!! static은 compile때 모두 완료되어야 함! (메모리)**
- 그래서 나온게 매크로로 매우 큰 값 할당 -> 함수 내에서 상수 초기화

<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/d9f68ded-482f-42af-8e69-097e1cdc253d">



```c++
```

```c++
```


```c++
```

```c++
```