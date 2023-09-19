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

## Binary Numbers 이진수 십진수
- (아이패드에 필기)<br>

## Bitwise Operator 비트단위 연산자
- 빠름
- cout/cin 에서 '<<', '>>' 랑 다른것
- bitwise XOR 은 있음!!!!!
- left shift : 2^n 곱하고 싶을 때 편함
- ~a = !a(논리연산자)<br>
```c++
#include <iostream>
#include <bitset>

int main()
{
	using namespace std;

	unsigned int a = 2;
	cout << std::bitset<4>(a) << endl;  // 0010

	// left shift 왼쪽으로 밀고 빈 값 0
	// 원래 값에 2^n 곱할 때!!
	unsigned int b = a << 2;
	cout << std::bitset<4>(b) << " " << b << endl;  // 1000 8

	cout << std::bitset<4>(b >> 2) << " " << (b >> 2) << endl;  // 원래대로 a값 0010 2

	return 0;
}
```

### not<br>
```c++

	unsigned int c = 0b1100; // 2진수 변환
	cout << std::bitset<4>(~c) << " " << (~c) << endl;
```

### and, or, xor <br>
```c++
	unsigned int a = 0b1100;
	unsigned int b = 0b0110;
	//한자리식 비교
	cout << std::bitset<4>(a & b) << endl;
	cout << std::bitset<4>(a | b) << endl;
	cout << std::bitset<4>(a ^ b) << endl;

	a = a & b;  // and
	a &= b;
```
### 연습문제<br>
```c++
#include <iostream>
#include <bitset>

int main()
{
	using namespace std;

	int a = 0b0110;

	cout << std::bitset<4>(a = a >> 2) << " " << a << endl;

	cout << (5 | 12) << endl; // 13
	   // 0101 | 1100 -> 1101 (13)

	return 0;
}
```

## Bit Flags<br>
```c++
#include <iostream>
#include <bitset>

int main()
{
	using namespace std;

	const unsigned char opt0 = 1 << 0;
	const unsigned char opt1 = 1 << 1;
	const unsigned char opt2 = 1 << 2;
	const unsigned char opt3 = 1 << 3;

	cout << bitset<8>(opt0) << endl;
	cout << bitset<8>(opt1) << endl;
	cout << bitset<8>(opt2) << endl; 
	cout << bitset<8>(opt3) << endl;

	// item을 갖게될때
	unsigned char items_flag = 0;
	cout << "get Item " << bitset<8>(items_flag) << endl;

	// item0 on
	items_flag |= opt0;
	cout << "get Item " << bitset<8>(items_flag) << endl;

	// item3 on
	items_flag |= opt3;
	cout << "get Item " << bitset<8>(items_flag) << endl;

	// item3 lost
	items_flag &= ~opt3;
	cout << "lost Item " << bitset<8>(items_flag) << endl;

	// has item1?
	if (opt0 & items_flag) { cout << "Item0 exists" << endl;}
	else { cout << "no Item0" << endl; }

	// item2 , 3
	items_flag = 0;
	items_flag |= (opt2 | opt3);
	cout << "Item2,3 obtained " << bitset<8>(items_flag) << endl; // 00001100

	items_flag = 0;
	if ((items_flag & opt2) && !(items_flag & opt1))
		// 0000     0100          0000         0010
		// 0000                      1111 
		// false가 존재해서 실행되지 않아!!!!!!

	{
		items_flag ^= opt2, items_flag ^= opt1;
		//           0100                0110

	}
	cout << bitset<8>(items_flag) << endl;
	// 0000 0110

	return 0;
}
```

## Bit Masks<br>
- RGB Color Codes : 16진수 6개 (두개)1Byte * 3<br>
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/bc191212-16f3-4317-b5e4-6f879205fb3f"><br>

```c++
#include <iostream>
#include <bitset>

using namespace std;

int main()
{
	const unsigned int coral_mask = 0xF08080; // LIGHT CORAL
							// 0x 16진수 표기법

	           // int 4 * 8 = 32
	cout << std::bitset<32>(coral_mask) << endl; // 1로 되어있는 부분이 mask 색깔 값


	unsigned int pixel_color = 0xDAA520;
	cout << std::bitset<32>(pixel_color) << endl;


	unsigned int coral = pixel_color & coral_mask;
	cout << std::bitset<32>(coral) << endl;

	unsigned char char_coral = pixel_color & coral_mask;
	cout << std::bitset<8>(char_coral) << endl;  // char : 1 Byte
	//00000000110100001000000000000000 이 중 가장 오른쪽 기준 8bits만 가져옴
	

	//shift로 미루기
	unsigned char ch_sh_coral = (pixel_color & coral_mask) >> 19;  // 아직 char되기 전에 오른쪽으로 먼저 미뤄주고 출력해야함
                                // 괄호!!!!!!! '>>연산자' 보다 '& 연산자' 가 우선순위 높음
	cout << std::bitset<8>(ch_sh_coral) << endl;

	return 0;
}
```

- 결과
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/3c580082-9d61-4413-86b4-b5d96e4b5732">

### 연습문제
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/cc2332dc-d902-405c-9df8-5feddeaecf62">
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/a6ec9946-8a72-435d-b3a6-5bd7c1c450ba"><br>

- 내 답<br>

```c++
#include <iostream>
#include <bitset>

int main()
{
	using namespace std;

	unsigned char viewed = 0x01;
	unsigned char edited = 0x02;
	unsigned char liked = 0x04;
	unsigned char shared = 0x08;
	unsigned char deleted = 0x80;

	unsigned char article_flags = 0;

	//cout << viewed << endl;  // 아스키코드로 출력
	//cout << edited << endl;
	//cout << liked << endl; ... weiter

	cout << bitset<8>(viewed) << endl;  // 00000001
	cout << bitset<8>(edited) << endl;  
	cout << bitset<8>(liked) << endl;   // 00000100
	cout << bitset<8>(shared) << endl;
	cout << bitset<8>(deleted) << endl;
	cout << bitset<8>(article_flags) << endl; // 0x80 == 10000000

	// 봄
	article_flags |= viewed;
	cout << "viewed " << bitset<8>(article_flags) << endl; //00000001

	// 좋아요
	article_flags |= liked;
	cout << "liked " << bitset<8>(article_flags) << endl; // 00000101

	// 다시 좋아요 -> 즉,원래대로
	article_flags ^= liked;
	cout << "wieder gefallen " << bitset<8>(article_flags) << endl;  // 00000001

	if (article_flags & viewed) {
		article_flags |= deleted;
		cout<<bitset<8>(article_flags) << endl;  // 10000001
	}

	//// 본 기사 삭제
	//article_flags |= deleted;
	//cout << "deleted " << bitset<8>(article_flags) << endl;  // 10000001

	return 0;
}
```