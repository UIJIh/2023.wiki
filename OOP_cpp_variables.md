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
- **extern** **변수** 불러올 때, **extern** 파일에서 변수 초기화 돼야함 (메모리 할당) + 다시 초기 불가!!!!!!!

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