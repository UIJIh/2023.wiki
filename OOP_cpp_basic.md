# ✏️인프런 홍정모의 따라하며 배우는 C++
## Orientation
### Programming Language
1. 기계어 언어
2. 어셈블리 언어 : 저수준    -> 하드웨어 제어에 유리
3. 고수준 언어 : C, C++ etc  ->  사람에게 가까움
<br>
<br>
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/cc98d391-61f4-4e17-bdcc-1562dc57823b">
<br>
<br>
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/9334fae9-4f53-4b26-867d-f5655ff4f36b">
<br>
<br>
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/3f5c36cd-a295-411e-bd45-a270aea3d7f0">
<br>
<br>
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/c64c5c70-ad8a-4eeb-9da8-5d95e9d96e91">
 
### Object File
앞서 컴파일 단계에서 컴파일러가 고급언어를 저수준 언어로 번역을 해줬습니다. 그러면 이 저수준 언어(어셈블리어)를 최종적으로 기계어로 번역을 해주어야겠죠? 이 어셈블리어를 기계어로 번역해주는 프로그램을 어셈블러(Assembler)라고 합니다.

이렇게 CPU가 이해할 수 있는 언어로 번역된 파일을 보통 Object File 이라고도 하는데, 직역하면 '객체 파일'이라고 하지만, 대부분은 객체라 하지 않고 '목적 파일'이라고 합니다.<br>
(reference : https://st-lab.tistory.com/176)

## Hello World!
```c++
#include <iostream>  // 화면 출력

int main()
{
	std::cout << "Hello, World!" << std::endl;
	

	return 0;
}

// 결과창 ~.exe 실행되었다는 뜻
// 비쥬얼스튜디오 프로그램 열지 않고 콘솔로 실행 가능(exe파일 불러오기)
// build에서 결과 지우면 debug 폴더 비워짐
// debug 모드 느림!!!! release 모델로 제출
// 보통 x64 사용
```

### 솔루션(sln) & 프로젝트(언어통일x)
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/8f188779-0546-4db5-9d9e-a66990fd90f7">
<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/78f835b2-62c7-4da8-8183-449ddc6b2264">
<br>

### object 객체 : 메모리에 저장된 의미있는 정보들<br>
### variable 변수 : 사람이 인식할 수 있는 이름(주소의 다른 이름)

```c++
#include <iostream> /*
input output stream 출력 가능케 함 (standard library에 포함)
include 전처리기 " preprocessor directive " */

int main(void)
{
	int x = 2;  // initialization 변수 선언 (메모리 할당->객체임!)  " literal "
				// garbage 값 생기지 않도록 변수 초기화 미리하기
//==int x(5);

	x = 5; // assingment

	int y = x + 3;
	// l-value : memory 주소 가지고 있음
	      // x는 값 (r-value)
	std::cout << y << std::endl;
	// cout 함수 정의       endline
	// std(namespace/standard library) 안에:: cout

	std::cout << &y << std::endl;  // 주소 ampersand

	return 0;
}
```

## Tutorial
### cin, cout, \t, \a, \n

```c++
#include <iostream>  // cout, cin, endl, ...
#include <cstdio>	// printf

int main()
{
	std::cout << "Hello\n"; // << std::endl;  
                               // 같진 않음
	std::cout << "abc" << "\t" << "hi" << "        " << "응";   // 직접 빈공간 출력해도 됨
	
	using namespace std;
	cout << "\a\n"; // audio 출력

	int x;
	cin >> x;
	cout << "Your input is " << x << endl;
	return 0;
}
```
### Function<br>
```c++
#include <iostream>

using namespace std;

// 다른 함수 내에서 함수 호출가능
// 그러나 함수 내에서 새로운 함수 선언은 x (class 내 class는 가능)

int addTwoNumbers(int num_a, int num_b) // 함수 이름 짓기, 가급적 구체적(동사+ start with kapital_명사 등)
{
	int sum = num_a + num_b; // 함수 자료형 맞춰주기
	// 초기화 안해서 우선 쓰레기값
	return sum;
}

int newadd(int new_a, int new_b)
{
	return new_a + new_b;
}


// 리턴할게 없으면 함수 앞에 void
void printThree(void) // 빈괄호도 가능
{
	cout << "3" << endl;

	return; // 선택사항 (리턴값 없을시)

	cout << "3!!" << endl; // return 만나면 끝나서 출력x 
}

int main()
{
	cout << addTwoNumbers(1, 2) << endl;
		  // initialization
	int sum = newadd(1, 2);
	printThree();

	return 0;
}
```
### 지역 범위<br>
```c++
#include <iostream>

using namespace std;

void doSomething(int x)
{
	x = 123;
	cout << x << endl; 

}

int main()
{
	int x = 0;
	cout << x << endl;
	doSomething(x);
	cout << x << endl;
	{
		int x = 1;// 괄호 안에 또다른 괄호에서 선언된 변수는 별개의 메모리!!
			  // 지역변수는 영역을 벗어나면 사용할 수 없음. 지역변수가 차지하고 있던 메모리는 그 지역변수가 영역을 벗어날때 '스택' 메모리로 반납!!
	    //  x =1; 은 변수선언이 아니어서 메모리 동일!!

	        cout << x << endl;

	}

	return 0;
}
```

### Operator 연산
: literal, operand, unary, binary, ternary

```c++
#include <iostream>

using namespace std;

int main()
{
	int x = 2; // x - variable, 2 - literal
	// 대입연산자 assingment operator

	cout << x + 2 << endl;
	// operand 피연산자 + - * / : unary, binary, ternary

	// Conditional Operator 은 cpp 언어의 유일한 삼항 연산자!(ternary)
	int y = (x > 0) ? 1 : 2;
	// ( ) 조건이 참이면 왼쪽 실행, 거짓이면 오른쪽 실행

	cout << y << endl;

	return 0;
}
```
### Indenting 빈칸
  * Space 4 혹은 Tab 통일 
  * 줄바꿈 할 때 operator 끝에 남겨놓기
  * 변수 선언 시, = 기준으로 맞추기 (ex. int my_v      = 4;)

### Declaration and Definition 선언과 정의의 분리
```c++
#include <iostream>

using namespace std;

int add(int a, int b); // forward declaration(go to declaration / quick definition 등 기능 사용 가능)(프로토타입)
int multiply(int a, int b);
int subtract(int a, int b);


int main()
{
	cout << add(2, 3) << endl;
	return 0;
}

// forward declaration 없다면, 순서대로 읽으니까 함수 먼저 선언한 후(definition)에 main 함수
// definition

int add(int a, int b) 
{
	return a + b;
}

int multiply(int a, int b)
{
	return a * b;
}

int subtract(int a, int b)
{
	return a - b;
}
```

### Header File 만들기; 코드 쪼개기

#### 첫번째 : adding header file(declaration) 
-> _header file에서 다른 header file 불러올 수 있지만 main 코드에서 중복되지 않게 조심!_<br>
-> _이 때 헤더파일에서 헤더가드 사용_ : #ifndef MY_ADD & #define MY_ADD 혹은 #pragma once<br>

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/aa7d8b03-b05c-4607-8ddb-b5b116f3bbfd">

#### 두번째 : adding cpp file(definition)
<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/80efc152-20c2-4d62-8d20-fc832e2f133c">

#### 세번째 : start!(include)
-> using namespace std; 와 같은건 중괄호 안에 넣는 것 추천(헤더파일x)<br>

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/49e2aa58-ecf3-4e3a-a5ea-85de44779802">

#### * [🖱️Linking Error?](https://oojjrs.tistory.com/14)
: 쉽게 말해 cpp 파일이 sources files 에 없을 때 (header/cpp/main을 다 나눠놓으니까)

### Name Space
: class 사용법 동일, 생각보다 많이 쓰
```c++
#include <iostream>

// 같은 함수명을 쓰고 싶은 경우

namespace MySpace1
{
	int doSomething(int a, int b)
	{
		return a + b;
	}
}

namespace MySpace2
{
	int doSomething(int a, int b)
	{
		return a * b;
	}
}
//3. namespace 안에 + 또 다른 네임스페이스 + 그안에 함수
namespace MySpace3
{
	namespace InnerSpace
	{
		int my_function()
		{
			return 0;
		}
	}
}

using namespace std;

//1. 
int main()
{
	cout << MySpace1::doSomething(3, 4) << endl;
	cout << MySpace2::doSomething(3, 5) << endl;

	return 0; // 'main'은 return 값 auf jeden Fall 존재해야
}

// c# 은 하나의 main 함수만 가질 수 있음 : Error	C2084	function 'int main(void)' already has a body (밑에 코드 주석처리해야함)

//2.
int main()
{
	using namespace MySpace1;

	doSomething(3, 4);

	return 0;
}

//3-1. 

int main()
{
	using namespace MySpace3::InnerSpace;
	
	my_function();

	return 0; 
}

//3-2.
int main()
{
	using namespace MySpace3;

	InnerSpace::my_function();
	MySpace3::InnerSpace::my_function();

	return 0;
}
```

```c++
#include <iostream>;
using namespace std;

#define MY_NUMBER 333
// '매크로' : 거의 대문자로 씀!! 
// 코드에서 이것을 만나면 바꿔버리는 것

#define MAX(a,b) (((a)>(b)) ? (a):(b)) // 많이 안씀 (속도)

#include <algorithm>  // max

#define LIKE_APPLE hi
// 이 cpp 파일에서만 영향 미침 (헤더파일, cpp파일 나눠서 쓸 때 주의)

int main()
{
	cout << MY_NUMBER << endl;
	cout << MAX(1 + 3, 2) << endl;
	cout << std::max(1 + 9, 2 + 3) << endl;

// '전처리기' : 전처리기 안에서는 '대체(hi)'를 안함 (매크로 형식 참고)
#ifdef LIKE_APPLE  // if it is defined,(선언)
	cout << "apple" << endl;
#endif

#ifndef LIKE_APPLE // not
	cout << "NOT AN apple" << endl;
#endif 
// endif & ifndef = #else
	return 0;
}
```

## Fundamental Data Type 기본 자료형
- int 4 bite, char 1 bite
- 요즘 string 많이 씀. 기본 자료형 아니고 standard library
- signed : negative + postive + 0 
- signed & int 생략 가능
- 실수 표현의 '정밀도' 측면에서 float를 single-precision, double을 double precision이라고도 
- 원래는 함수를 먼저 앞에서 선 했는데, 이제는 실행 전에 선언하는 트렌드로 가고 있음
**- deep learning(python) -> float(원래는 double)**
**- sizeof(name) : 메모리 공간 차지 알려줌**
<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/03bf38ff-b5cf-4a09-8973-3234a5a84102">
<br>
<br>

```c++
int a(123);   // direct initialization
int b{ 123 }; // uniform initialization (oop에서 item 직접 만들어 사용할 때)
int h = 0, l(456), d{ 123 };

// casting
int i = int(3.1415); // 인위적 혹은 자동으로 int로 바꿈
int i((int)3.14);    // 즉, 형 변화!!
``` 
## Integer
- 나누기 할 때, **float(22) / 4 = 5.5** 처럼 둘 중 하나가 float이면 float임

```c++
#include <iostream>
#include <cmath>
#include <limits>  

int main()
{
	using namespace std;

	short s = 1; // 2 bytes = 2 * 8 bits = 16 bytes
				 // 즉, 2^16 까지 표현 가능
				// 근데 signed 면 앞에 한 bit는 "부호표현"에 쓰임!!!!
			 
	cout << "signed_short size : " << std::pow(2, sizeof(short) * 8 - 1) - 1 << endl;
							 // 0 제외

	cout << "unsigned_short size: " << std::pow(2, sizeof(unsigned short) * 8) -1 << endl; // sizeof() == 2 byte => 2 byte * 8  = 16 bits
			      // 0~ 2^16 -1 까지의 값 가능 

	cout << "unsigned short : " << std::numeric_limits<unsigned short>::max() << endl; // 음수를 표현 못하는 대신 signed가 표현할 수 있는 개수의 2배까지 나타냄
	cout << "signed short : " << std::numeric_limits<short>::max() << endl;
	cout << std::numeric_limits<short>::min() << endl;
	cout << std::numeric_limits<short>::lowest() << endl;  // 부동소수점에서 min과 다름

	s = 32767;
	s = s + 1; // 32768 을 기대
    //  s += 1, ++s, s++

	cout << "32768? " << s << endl; // overflow (unsigned에 -1 초기화해도)

	return 0;
}
```

## Fixed-width Integers 고정 너비 정수
- int 2/4 byte 경우에 따라 다름 -> 항상 같은 값을 갖도록

```c++
//#include <iostream> -> <cstint>포함
#include <cstdint>

int main()
{
	using namespace std;


	// 마우스 가져가면 정보임
	std::int16_t i(5);       // short
	std::int8_t myint = 65;  // char
	
	std::int_fast8_t fi(5);  // 8bit 중 가장 빠른거 : char
	std::int_least64_t fl(5); // 적어도 8byte 갖는 데이터 타입 : long long

	return 0;
}
```
## Void Type 무치형
- 메모리 값을 갖지 않음
- 포인터 : 데이터 타입이 달라도, '주소'의 데이터 타입은 동일 
- name = (void*)&float; name = (void*)&integer;

## Floating Point Numbers 부동소수점 수
<img width="500 " alt="image" src="https://github.com/UIJIh/2023/assets/116754983/be69a494-b715-4141-9f95-1ce23f75b49f"><br>
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/d2fba536-14c1-42d5-a9c4-3d0739621a39">

- 부호(sign) 1bit, 지수(exp) 8bit, 가수(mantissa)
```c++
#include <iostream>
#include <iomanip>  // 몇째 짜리까지 출력할 것인가 조절 가능

int main()
{
	using namespace std;

	float f(123456789.0f);  // 10 significant digits

	cout << 3.14 << endl;
	cout << .314e1 << endl;   // * (10^n)
	cout << 31.4e-1 << endl;  // * (0.1^n)

	cout << std::setprecision(16);
	cout << 1.0 / 3.0 << endl;


	cout << std::setprecision(9);
	cout << f << endl;     // 123456792 : (9) 2진수로 변환 -> 누적시 큰 오류, 정밀도 문제

	return 0;
}
```
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/9e36ecd2-aa59-4e59-b988-7491ba83a3d1">
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/87c5c469-c9ff-48b3-8699-41b1e7e4508e"><br>

- setprecision 없이는 1.0으로 같은 값<br>
<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/06736731-75f1-4b04-ac0d-4452917f9fc7">

## Boolean & If

```c++
#include <iostream>

bool isEqual(int a, int b)
{
	bool result = (a == b);

	return result;
}

int main()
{
	using namespace std;

	bool b1 = true;     // copy initialization
	bool b2 = (false);  // direct ~ 
	bool b3{ true };   // uniform ~
	b3 = false;

	cout << b1 << endl;
	cout << b2 << endl;
	cout << b3 << endl;

	cout << std::boolalpha;
	cout << b3 << endl;

	cout << std::noboolalpha;
	cout << !true << endl;   // false
	cout << !false << endl;   // false


	// and,or operator
	cout << std::boolalpha;
	cout << (true && true) << endl;  
	cout << (true && false) << endl;
	cout << (false && false) << endl;

	cout << std::boolalpha;
	cout << (true || true) << endl;
	cout << (true || false) << endl;
	cout << (false || false) << endl;


	if (false)
		cout << "This is true" << endl;
	else
		cout << "Leider false" << endl;

	if (4) // 0 아니면 모두 true!!
		cout << "This is true" << endl;
	else
		cout << "Leider false" << endl;


	// 부울 함수
	cout << isEqual(3, 4) << endl;


	bool b;
	cin >> b;   // boolean 값 입력 할 때는 "숫자"로 입력!!!!!
				// 0이 아니면 다 true라서 true를 입력해도 true라고 나오긴하는데 false를 쳐도 마찬가지로 true라고 나옴

	cout << std::boolalpha;
	cout << "Your Input : " << b << endl;

	return 0;
}
```
### 연습문제 -> 홀짝?
```c++
#include <iostream>

void isEqual(int a)  // return 값 필요없음
{
	bool result = (a % 2 == 0);

	if(result) // 0(false) 아니면 모두 true
		std::cout << "짝수" << std::endl;
	else
		std::cout << "홀수" << std::endl;
}

int main()
{
	using namespace std;

	int b;
	cout << "숫자 입력 : ";
	cin >> b;

	// 부울 함수
	cout << "홀수인지 짝수인지?? : ";
	isEqual(b);

	return 0;
}
```
```c++
#include <iostream>

bool solution(int num) {
    return !(num % 2);    // 나누어 떨어지면 !0 = true, 다른 모든 값은 !false
}

int main() {
    using namespace std;

    int b;
    cin >> b;

    int result = solution(b);

    cout << result;

    return 0;
}
```

#### 남의 코드
```c++
int main()
{
  int num;
  cin >> num;

  if (num == ((num / 2) * 2))   // 어차피 int형이라 소수점 이하 절삭
    cout << "짝수입니다." << endl;
  else
    cout << "홀수입니다." << endl;

  return 0;
}
```

## Char Type
```c++
#include <iostream>
#include <limits>

int main()
{
	using namespace std;

	// c-style casting
	cout << (char)65 << endl;

	// cpp style 
	cout << char(65) << endl;

	// 덜 direct
	cout << static_cast<char>(65) << endl;

	char c1;  // 2글자 이상 입력하면 하나빼고 다른건 버퍼에 저장 (1byte)
			 // 숫자 입력하면 숫자 그 자체를 문자열로 인식함 (숫자->문자열 변환x)
	cin >> c1;

	// 쌍따옴표 등을 출력하고 싶으면 \? \a(audio) \"  
	cout << "\"char\": " << c1 << "\t" << "int 변환\?: " << static_cast<int>(c1) << endl;  

	/*
	int c1;
	cin >> c1; 
	char(c1) 으로 하면 아스키코드 문자 출력
	*/

	cin >> c1; // 위에 input에서 2번째 낱말 자동으로 입력됐음 (버퍼)
	cout << c1;

	cout << (int)std::numeric_limits<char>::max() << endl;   // 아스키코드 다 출력 안돼서 int로 변환해서 출력하기
										// 인자 받지 않음
	return 0;
}

// endl 은 cout 버퍼에 있는 모든 것을 출력하고 줄바꿔라
// \n 은 단순 줄바꿈 (escape)
// std::flush 는 줄바꿈 없이 버퍼에 있는 것 모두 출력해라
```
## Literal Constants<br>
- [🖱️Constant?](http://www.tcpschool.com/cpp/cpp_datatype_constant)
- Decimal 10진수 : 0 1 2 ... 10
- Octal 8진수 : 0 ... 7 10 11 12 13       -> 앞에 0을 붙이면
- Hexa 16진수 : 0 1 ... 9 A B C D E F 10 - > 앞에 x붙임
- binary 2진수
- 2진수보다 16진수가 짧아서 자주 쓰임
- magic number 사용 금지, 다 정의해서 알려주기 (예를 들어 10을 어떤 값에 곱하려하는데 바로 10을 쓰는 것보단, const int price_per_item = 10; 처럼 상수명 알려주기)
- 혹은 매크로사용(#define PRICE_PER_ITEM 30) -> 그러나 추천X (디버깅 이슈 등)

```c++
int x = 012;
cout << x << endl; // 8진수라 10진수에서는 10 (출력은 10진수)

x = 0xF; // 15

x = 0b1'010; // 2^0 + 2^1*1 + 2^2 + 2^3*1  => 10
// 읽기 편하도록 따옴표 삽입 가능 
// 컴파일러 인식x
```

## Symbolic Constants<br>
- 선언과 동시에 반드시 초기화
- 선언 이후 강제로 바꾸기 x -> 고정 값!
- const 위치 : 자료형 앞 뒤 둘 다 가능 (double const~)
- 보통 함수 파라미터에 const를 붙이는 경우가 많음 : void fun(const int num)
- header file 만들어서 const 정리
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/d4343484-bfa2-44ac-b215-a552f1d1abfc">
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/d9bbce2e-e99a-4589-81ff-6d1834463ee7">

```c++
const int my_const(123);  // 컴파일할때 이미 고정
constexpr int my_const(123); // 컴파일 타입

int number;
cin >> number;

const int special_number(number);  // number가 결정이 안돼서 실행을 해야 앎 : run time 
                                   // constexpr 사용x
```