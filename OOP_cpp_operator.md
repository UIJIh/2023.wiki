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
## Relational Operator 관계 연산자<br>
**- 주의사항 : 부동소수점(float/double) 비교 **
```c++
#include <iostream>
#include <iomanip>  // 몇째 짜리까지 출력할 것인가 조절 가능

int main()
{
	using namespace std;

	double d1(100 - 99.99);  // 0.01
	double d2(10 - 9.99);   // 0.01

	cout << d1 << " " << d2 << endl; // 같아보임 0/01

	cout << std::setprecision(16);
	cout << d1 << " " << d2 << endl; // 다름

	if (d1 == d2)
		cout << "equal" << endl;
	else
		cout << "not equal" << endl;
		cout << std::abs(d1 - d2) << endl;

	return 0;

}
```

**- 오차 한계 지정**

```c++
	const double epsilon = 1e-10;   

	if (std::abs(d1 - d2) < epsilon)
		cout << "Approx Equal" << endl;

	else
		cout << "nein" << endl;
```
## Logical Operator
- 비교 연산자보다 논리 연산자가 우선순위 더 높다!<br>
- && 우선순위가 || 보다 높으니 괄호사용 <br>
<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/d7db0b6c-470f-4302-be7d-a0a80879a60b"><br>
```c++
#include <iostream>

int main()
{
	using namespace std;
	int x = 2;
	int y = 2;

	if ((!x) == y)  // boolean 0이 아니면 다 true
		cout << ((!x) == y) << endl;
	else
		cout << "not equal" << endl;

       	// short circuit evaluation
	if (x == 2 && y++ == 2)  // 왼쪽이 false면 오른쪽 계산안하고 넘어감
		cout << "success" << endl; // 출력됐음

	cout << y << endl;      // 3

	// De Morgans's Law
	!(x && y);  // 반대로 됨
	!x && !y;

        // XOR - 하나만 true 면 true
        if (x != y)  // 단, x&y boolean 형 이어야 함!!! (아니면 casting)

	return 0;

}
```
```c++
#include <iostream>

int main()
{
	using namespace std;
	int x = 2;
	int y = 2;

	if (!(x == y))  // 그냥 != 단순하게 표현하는  추천
		cout << (!(x == y)) << endl;
	else
		cout << "equal" << endl;

	return 0;

}
```
```c++
```