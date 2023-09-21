# ✏️인프런 홍정모의 따라하며 배우는 C++

## Control Flow 제어 흐름
- flow chart 순서도
<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/76037fd9-b8e2-4b60-a3c6-05ffcd18c58f"><br>
- **exit(0)** : 긴급하게 끝내거나 디버깅할 때

## If문
- 두 줄 이상 블럭으로 묶기 (원래 블럭으로 다 묶인 것 local)

```c++
#include <iostream>

using namespace std;

int main()
{
	int x;
	cin >> x;

	if (1) // while(true)
  //{
		int x = 5;
  //}   따라서 이 블럭 벗어나면 x=5 값 없어짐!!!!!

	else
	{ // 안에 다시 if/else 문 계속 넣을 수 있지만 권장 x => else if
		int x = 6;
	}

	cout << x << endl;

	return 0;

}
```

```c++
```

```c++
```

```c++
```

```c++
```

```c++
```

```c++
```

```c++
```