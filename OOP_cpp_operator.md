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
- 함수나 변수 선언 시 comma 랑 다름<br>
```c++
int z = (++x,, ++y); // 반복문에서 많이 사용. 평소엔 x
// 같음
++x;
++y;
int z = y;
```

```c++
int a = 1, b = 10;
int z;

z = a, b; // 연산자 우선순위에 의해 "대입" 먼저 계산
          // (z = a), b;

z = (a, b); // b 값
```
```c++
#include <iostream>

int main()
{
	using namespace std;

	int x = 1, y = 10;
	int z;

	z = (x++, x + y);  // 2 + 10 

	cout << z << " " << x << endl;

	return 0;
}
```
### Conditional Oper<br>
```c++
#include <iostream>

int main()
{
	using namespace std;
	
	bool onSale = true;

	const int price = ((onSale == true) ? 10 : 100);  // or 함수 따로 선언 가능 (최적화 요즘엔 큰 차이 없음)
										// type 맞추는 것 추천
	cout << price << endl;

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