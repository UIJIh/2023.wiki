# ✏️인프런 홍정모의 따라하며 배우는 C++
## Local Variable, Scope, Duration
- scope == '보다'

```c++
#include <iostream>
// main 외에 선언한 것은 global
namespace work1 
	//    work1::work11::work111
	//    namespace 안의 namespace 한번에 
{
	int a = 1;

	int doSomething()   // 같은 이름의 함수 쓰고 싶을 때 namespace로 나눠줌
	{	
		return a++; // 호출 후 첫 출력에서는 == 1
	}
}

namespace work2
{
	int a = 1;

	int doSomething()
	{
		return ++a; // == 2
	}
}


int main() 
{
	using namespace std;

	work1::a;
	work1::doSomething();  // 출력안돼
	cout << work1::doSomething() << endl;

	work2::a;
	cout << work2::doSomething() << endl;

	int apple = 5; // 선언은 딱 한번만

	{
		apple = 10;
	}

	cout << apple << endl; // 10

	{
		int  apple = 5; // 위와 다른 변수! {} 블럭안에서만
		                // 이름 같지 않게 주의 (혼돈)
	}

	cout << apple << endl; // 10

	return 0;
}
```

## Global Variable, Static Variable, Internal Linkage, External Linkage<br>
- **local**은 main 블럭 끝나면 끝
- **global** 변수를 main 내에서 동일 이름 local 변수로 덮을 수 있음

  -> 아니면 ::valuename으로 global 계속 

- **global**은 추천 x : 수정이 가능해서 어느 파일에서 수정했는지 찾기 힘듦

  -> g_a 처럼 global 변수임을 확실하게 나타내기 혹은 객체지향 class 사용!!!!

- **Linkage**에서 **local**은 고려하지 않아도 됨
- **static global variable** 은 다른 cpp 파일에서 불러오지 못함

### Extern(추천x)

- **extern** **함수** 불러올 때-> main 함수 바깥에서 "forward declaration"
  -> (extern) void Nameof();
- **extern** **변수** 불러올 때, **extern** 파일에서 변수 초기화 돼야함 (메모리 할당) + 다시 초기화 불가!!!!!!!

```c++
#include <iostream>

using namespace std;

//int a = 1; 을 하고 밑에 함수에서 ++a 만 해도  static int a = 1;  과 같은 결과 

void example()
{
	static int a = 1; // LOCAL 임!!!!!
//      int a = 1;  ->  이건 example 함수 블럭 끝나면 다시 메모리 반환하므로 함수 호출 때마다 다시 1로 초기화
//      static      -> 변수가 os로부터 받은 메모리! 다시 초기화안함. 초기화 문장 아예 없는셈 (디버깅할때 사용할 수 있음)

	++a;
	cout << a << endl;
}

int main()
{	
	example();
	example();
	example();

	return 0;
}
```
### 전역 상수
<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/76c2cd57-b56c-4264-86ca-fb288476a224">
<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/24a43737-feba-4584-9545-9f227a7e14fb">

**⬆️ cpp 파일들에 호출할때마다 주소가 다름!!! -> 메모리낭비**<br>
___**- 만약 헤더 파일에 extern 상수를 선언하고, 초기화까지 진행한다면, 이 헤더 파일이 여러 소스파일에서 포함될 때 링커는 해당 상수가 여러 번 정의되었다고 판단하게 되며, 다중 정의 오류가 발생**___ [🖱️참고](https://www.inflearn.com/questions/102747/42-20-%EC%BD%94%EB%94%A9%EC%97%90-%EB%AC%B8%EC%A0%9C%EA%B0%80-%EC%97%86%EC%96%B4-%EB%B3%B4%EC%9D%B4%EB%8A%94%EB%8D%B0-%EB%B9%8C%EB%93%9C%EA%B0%80-%EC%95%88%EB%90%A9%EB%8B%88%EB%8B%A4)

**⬇️ cpp 파일에서 전역상수 선언 후 헤더파일에서는 선언만 함 -> 같은 메모리**

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/4485872c-140b-4dda-a1e9-f6a23fb288c2">
<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/e5f3f6a7-f3fe-42fa-91fe-7dc47bb35802">



```c++
#include <iostream>

extern char x;  // 이미 extern 에서 초기화됐으면 다시 초기화 x
			  // 아직 초기화 안했으면 여기서 초기화 -> 그럼 다른 파일에서 초기화 안돼!!!!!!!!!!!!!!!!
extern void test();

int main()
{
	x = 'm';  // extern에서 초기화 됐어도 변경 가능!!!

	std::cout << ::x << "\n";
	std::cout << x << " " << static_cast<void*>(&x) << "\n";  // 변경 된 것 확인할 수 있음
	test();  // 여기서도 변경

	return 0;
}
```

```c++
extern char x = 'e';
```

```c++
#include <iostream>

extern char x;

void test()
{
	x = 't';
	
	std::cout << x << " " << static_cast<void*>(&x) << "\n";

}
```


```c++
#include <iostream>

extern void test();
extern char h = 'h';

int main()
{

	h = 'u';
	std::cout << ::h << " " << static_cast<void*>(&h) << "\n";
	test();

	return 0;
}
```

```c++
extern char h;
```


```c++
#include <iostream>

extern char h; 

void test()
{
	h = 'j';
	std::cout << ::h << " " << static_cast<void*>(&h) << "\n";

}
```
## Using문 Ambiguity
- 함수 이름이 같을 때 (overwriting) : 객체지향에서 많이 쓰임
- 전역으로 쓰일 때 주의!! 아예 각각 {} 안에 넣어서 불러오던

```c++
#include <iostream>

namespace q {
	int a;
}

namespace p {
	int a;
}

int main()
{
	//using namespace std;
	using std::cout;
	using std::endl;

	//cout << a::a << endl;
	using namespace p;

	{
		using namespace q;
		cout << q::a << endl;  // namespace p&q 전역이라 영향 미침
	}

		using namespace p;

		return 0;
}
```
## Auto Keword & Type Inference

- **auto a = 3;** 알아서 형추론 -> 당연히 초기화를 해야지 앎

```c++
#include <iostream>

using namespace std;

int add(int x, int y) 
//      여기는 auto 쓸 수 없어 (template 나중에 배울 것)
{
	return x + y; 
}

auto new_add(int x, int y) -> int   // 여러개의 함수 만들때 줄맞춤 + 보기에 깔끔
{
	return x + y;
}

int main()
{
	auto result = add(3,4);  
	auto new_result = new_add(6, 6);

	cout << result << endl;
	cout << new_result << endl;

	return 0;
}
```

## Implicit Type Conversion & Explicit- (casting) 형변환
### 암시적 형변환

- 두가지 방법

```c++
#include <iostream>
#include <typeinfo>  

using namespace std;

int main()
{
	cout << typeid(4.0f).name() << endl;  // literal이나 변수명

	int a = 123.0;  // integer로 강제 변환
	cout << typeid(a).name() << endl;

	// numeric promotion 더 큰 곳으로
	float b = 1.0f;
	double c = a;  

	cout << a << endl;
	// setprecision() 써보면 최대한 비슷하게하고 다른 값으로 채움

	// numeric conversion 작게 (반올림x, 버림함)
	int d = 30000;
	char e = d;

	cout << static_cast<int>(e) << endl;  // 48 엉뚱한 숫자
	
	cout << 5u - 10; // 형변환 우선순위!!! int보다 작은건 int로 변환
	//                 // int >> unsigned int >> long >> unsigned long >> 
	//				 // long long >> unsigned long long >> float >> double >> long doulbe

	return 0;
}
```
### 명시적 형변환

```c++
	// c++ int i = int(4.0);
	// c   int i = (int)4.0;
	int i = static_cast<int>(4.0);
	// 만일 4.0을 친게 의도된 것이라면!

	cout << i << endl;

```

## std::string 문자열
- char는 1
- string끼리 append 가능
- a.length() == char 개수 + null

```c++
#include <string>   // 사용자 정의 라이브러리

using namespace std; // std::string
```


### cin / std::getline(std::cin, name);
- cin은 엔터나 스페이스바를 치면 실행을 끝내고, 그 input들은 버퍼에 넣었다가 다음 cin때 처리함

<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/678ef59e-8f0d-461b-92ea-a83b61d057e6">
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/8cee5af5-9cf8-4338-ad85-1d63963bc03d">
<br>


- 버퍼를 날리는 법?

**- 방법1**

```c++
	string name;
	cin >> name;
	//std::getline(cin, name);

	std::cin.ignore(10000, '\n');   // 근데 magic number라 지양!!!
	//             10000번 무시해라
```


**- 방법2**

```c++
#include <limits>

std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
```

**- 방법3** : 위의 것 나만의 라이브러리로 만들어서 사용

## Enumerated Types 열거형

```c++
	cout << typeid(Color::COLOR_BLACK).name() << " " << sizeof(Color);
	                     // enum Color                   // 기본 4 Byte
```


```c++
#include <iostream>
#include <typeinfo>

using namespace std;
// 말그대로 열거
enum Color  // Enumerated Type - User Defiend Data Type
{
	COLOR_BLACK, // 전역처럼 쓰임 (다른 열거형에서 이름 같으면 안돼)
	// 초기화 따로 해줄 수 있음 -> 그러나 각 각 다른 값으로
	// 하나만 하면 순서대로~~
	COLOR_RED = 4,
	COLOR_BLUE,
	COLOR_GREEN, // 혹시 옵션 추가될지도 모르니 

};// 주의!!!!!!!!!!!!!

enum Feeling
{
	HAPPY,  // 얘도 0이라서 컴퓨터가 Feeling Happy == Color COLOR_BLACK으로 인식
	BLUE,
};

int main()
{
	Color paint = COLOR_BLACK; 
	Color house(COLOR_BLUE);   

	int col_id = COLOR_GREEN;  
	// 여기엔 가능

	Color fav_col = static_cast<Color>(6);    // 6은 green
	             // 바로 int 대입은 안돼

	cout << col_id;  // 6

	int in_number;
	cin >> in_number;

	if (in_number == 0) col_id = COLOR_BLACK;  // 우회해서 입력값 대입
	if (in_number == 4) col_id = COLOR_RED;
	// ...

	if (in_number == static_cast<Color>(0))
		col_id = static_cast<Color>(0);
	// ...

}
```
## Scoped Enum-(Enum Class) 영역 제한

```c++
#include <iostream>
#include <typeinfo>

using namespace std;

enum class Color  
{
	COLOR_BLACK, 
	COLOR_RED = 4,
};

enum class Feeling
{
	HAPPY, 
	BLUE,
};

int main()
{
	// class가 아닐때는 같은 정수끼리 == 고 컴퓨터가 인식
	Color black = Color::COLOR_BLACK;
	Feeling feeling(Feeling::HAPPY);
//	if (black == feeling) 다름

	Color color_1 = Color::COLOR_BLACK;
	Color color_2 = Color::COLOR_BLACK;

	if (color_1 == color_2)    // namespace로 묶어주는 것과 비슷
		cout << "SAME COLOR";	
}
```

## Type aliases 가명 붙여주기

```c++
#include <iostream>
#include <vector>

using namespace std;

int main()
{
	// 자료형의 이름!! (문맥상/긴것 짧게)
	typedef double distance_t;

	double my_distance;
	distance_t home2work; // => double

	using distance_t = double;  // assignment랑 완전 다른 것임, 그건 메모리 할당
	distance_t work2home;
	
	std::int8_t i(97);   // 고정너비정수
	std::int16_t i(97);

}
```
## Struct 구조

```c++
#include <iostream>
#include <string>

using namespace std;

struct Person
{
	double height;  // 멤버
	float  weight;
	int    age;
	string name;
};

void printPerson(Person ps)
{
	cout << ps.height << " " << ps.weight << " " << ps.age << ps.name;
	//     param. 을 붙여줘야함
}

struct Friends
{
	Person yoon, me, ok, ji;
};

int main()
{
	Person yoon{ 168.2, 84.5, 19, "윤뚱 19세"}; // 유니폼~ 방법

	Person me = yoon;  // 구조체 대입 연산 오류날 수도

	printPerson(yoon);

	cout << sizeof(Person) << endl;  // padding!! (자료구조) -> 최적화하는게 관건!
	// d-8, f-4, int-4, string-동적할당

	/*
	me.age = 20;
	... (옛날방식)
	*/
}
```

- 구조체 안에 함수 넣기

```c++
#include <iostream>
#include <string>

using namespace std;

struct Person
{
	double height;  // 멤버
	float  weight;   // 초기화 가능, 그러나 사용자가 main 함수에서 변환가능
	int    age;
	string name;

	void printPerson()  // 직접 접근 가능
	{
		cout << height << " " << weight << " " << age << " " << name << endl;

	}
};

struct Friends
{
	Person yoon, me, ok, ji;
};

int main()
{
	Person yoon{ 168.2, 84.5, 19, "윤뚱 19세"}; // 유니폼~ 방법

	Person me = yoon;  // 구조체 대입 연산 오류날 수도

	yoon.printPerson(); 
	me.printPerson();

	cout << sizeof(Person) << endl;  // padding!! (자료구조) -> 최적화하는게 관건!
}

```