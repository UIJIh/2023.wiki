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

- **Extern**(다른 cpp 파일 함수 불러올 때) -> main 함수 바깥에서 "forward declaration"
  -> (extern) void Nameof();
- **extern** 파일 변수 불러올 때, **extern** 파일에서 변수 초기화 돼야함 (메모리 할당) + 본 파일에서 다시 define 불가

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


```c++
```c++
```c++
```c++
```c++
```c++
```c++
```c++
```c++
```c++
```c++
```c++
```c++
```c++
```c++
```c++
```c++
```c++
```c++
```c++
```c++
```c++
```c++
```c++
```c++
```c++
```c++
```c++