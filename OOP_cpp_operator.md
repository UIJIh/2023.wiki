# ✏️인프런 홍정모의 따라하며 배우는 C++

## Arithmatic Operator 산술 연산자<br>
- 소수점 뒤 절삭(버림)

## Increment / Decrement Operator 증감 연산자<br>
- 주의할 것<br>
#include <iostream>
```c++
int donotUse(int a, int b)
{
	return a + b;
}

int main()
{
	using namespace std;
	
	int x = 1;
	int v = donotUse(x, ++x);  // x = x++; 이런식으로도 짜지말고 그냥 x++;만

	cout << v << endl;     // 4, 컴파일러 따라 값 달리 나옴

	return 0;
}
```

## sizeof / Comma Oper / Conditional Oper<br>
### sizeof<br>
- sizeof nameofvariable -> 변수명 괄호 제외 가능 (연산자니까)<br>

### Comma Oper
```c++
```c++
```c++
```c++
```c++
```c++
```c++