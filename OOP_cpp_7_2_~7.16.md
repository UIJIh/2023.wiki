# ✏️인프런 홍정모의 따라하며 배우는 C++
[+ reference](https://ansohxxn.github.io/cpp/chapter7-3/)

***

## Function Pointers
- **함수도 포인터다!!** : 주소를 가지고 있단 뜻
- int(*fcnptr)() = func;
- fcnptr 포인터가 가리키는 것을 return()할건데 return 타입은 int형, 그런데 func 주소 대입 -> func의 리턴값() 출력
- 대입하려는 파라미터 리턴 타입과 함수 리턴 타입 일치해야 함!!
- 함수 포인터에 다른 함수를 대입을 하려면 **리턴타입, 매개변수타입, 매개변수의 개수**가 서로 일치해야 가능

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/a62e4694-3c9f-4ff5-a532-cf49331b1624">

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/bb43c442-a1e7-492a-90a9-0c3822b032be">

```cpp
int func(int x)
{
    return x;
}

int main()
{
    cout << func << endl; 
    int (*funcptr)(int) = func;  // (int) <- parameter (int x)니까
    cout << funcptr << endl; 

    cout << funcptr(5) << endl;  // func 함수의 주소를 가지고 있는 포인터 funcptr로 fun 함수를 사용
}
```

### 함수 포인터를 parameter로 넘기기 

#### - 함수 포인터 없이
```cpp
void printNumbers(const array<int, 10> &my_array, bool print_even)
{
    for (auto element : my_array)
    {
        if (print_even && element % 2 == 0) cout << element;
        if (!print_even && element % 2 == 1) cout << element;
    }
    cout << endl;
}
int main()
{
    std::array<int, 10> my_array{ 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };

    printNumbers(my_array, true); // 짝수인 원소만 출력
    printNumbers(my_array, false); // 홀수인 원소만 출력
}
```

#### - 함수 포인터 사용

```cpp
bool isEven(const int & number)
{
    if (number % 2 == 0) return true;
}

bool isOdd(const int & number)
{
    if (number % 2 != 1) return true;
}

void printNumbers(const array<int, 10> &my_array, bool(*check_fcn)(const int &))
{
    for (auto element : my_array)
    {
        if (check_fcn(element) == true) cout << element;
    }
    cout << endl;
}

int main()
{
    std::array<int, 10> my_array{ 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };

    printNumbers(my_array, isEven); // 짝수인 원소만 출력
    printNumbers(my_array, isOdd); // 홀수인 원소만 출력
}
```

#### - default parameter 사용

```cpp
#include <iostream>
#include <array>

using namespace std;

bool isEven(const int& number)
{
    if (number % 2 == 0) return true;
    else return false;
}

bool isOdd(const int& number)
{
    if (number % 2 != 1) return true;
    else return false;
}

void printNumbers(const array<int, 10>& my_array, 
                                                  bool (*check_fcn)(const int&) = isEven) // isEven 함수가 default
{
    for (auto element : my_array)
    {
        if (check_fcn(element) == true) cout << element;
    }
    cout << endl;
}

int main()
{
    std::array<int, 10> my_array{ 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };

    printNumbers(my_array); // default 해서
    printNumbers(my_array, isOdd);

}
```

### 함수 포인터 타입 줄여 쓰기

#### 1) typedef

```cpp
#include <iostream>
#include <array>

using namespace std;

bool isEven(const int& number)
{
    if (number % 2 == 0) return true;
    else return false;
}

bool isOdd(const int& number)
{
    if (number % 2 != 1) return true;
    else return false;
}

typedef bool (*check_fcn_t)(const int&);

void printNumbers(const array<int, 10>& my_array, check_fcn_t check_fcn = isEven) // 길어서 typedef로 
...
```

#### 2) using

```cpp
using check_fcn_t = bool(*)(const int &);

void printNumbers(const array<int, 10>& my_array, check_fcn_t check_fcn = isEven)
```

#### 3) std::function

- #include <functional>

```cpp
std::function<bool>(const int &) funcptr = isEven;
// bool 타입을 리턴, const int & 타입의 매개변수를 필요로 하는 함수의 주소를 담을 수 있는 변수 
```

```cpp
#include <iostream>
#include <array>
#include <functional>

using namespace std;

bool isEven(const int& number)
{
    if (number % 2 == 0) return true;
    else return false;
}

bool isOdd(const int& number)
{
    if (number % 2 != 0) return true;
    else return false;
}

void printNumbers(const array<int, 10>& my_array, std::function<bool(const int&)> fcnptr = isEven)
{for (auto element : my_array)
    {
        if (fcnptr(element) == true) cout << element;
    }
    cout << endl;
}

int main()
{
    std::array<int, 10> my_array{ 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };

    std::function<bool(const int&)> fcnptr = isEven;

    printNumbers(my_array, fcnptr);

    fcnptr = isOdd;

    printNumbers(my_array, fcnptr);

}
```
***

## the Stack and the Heap

<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/474a530b-b843-4c91-b383-10d8cbe03a18">


### Stack : 빠른 속도 & 작은 사이즈(Stack Overflow)
- 정적 메모리, 예측 가능
- 1. 전역변수 : 처음 생겼다가 마지막에 사라짐
- 2. Stack Frame : main 함수와 local variable
- 3. Stack Frame : 다른 함수와 그 안의 local

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/f0c16e5c-ab78-49d8-aacf-552eb4c40c44">

### Heap 
- 동적 메모리, 어디에 있는지 예측 불가
- 메모리 반납해도(delete) stack의 포인터변수는 주소를 가지고있음
- 그래서 nullptr;로 assignment

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/dea76864-4368-41ac-aed5-2bc59d5a17c6">

#### delete을 안할때
- 메모리 누수, 함수끝나고 변수 사라져서 찾을수도 없음

<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/ba6259a9-bcad-4d22-ad60-f3ed52907b0e"> <img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/8df6af08-ee85-4ac3-ab22-d93a189c8146">

***

## std::vector & Stack
- vector도 동적 할당 받아 힙 메모리를 쓰는 것이라서 포인터에 직접 new로 동적할당 받는 것과 비슷
- **capacity** : 실제로 메모리를 차지하는 원소 개수, 벡터가 실제로 차지하는 메모리 공간, 즉 벡터의 여유 메모리 공간
- 원소 추가시 new, delete 없이 capacity 내에서 공간을 땡겨옴
- **size** : capacity 중에서 실 사용 개수
- **resize** 시, size만 줄일뿐 capacity 같음 -> **delete을 안함!!** , 숨기는 것
- **v.data()** : 벡터가 사용하는 **힙 메모리의 주소**를 리턴하는 함수

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/500cc0af-e750-40d5-b9c0-c591d8669d2e">

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/edb6f0ca-825d-4927-a8cd-2620f823d541">

### size vs capacity 
- **.resize()** : **size** 늘리면 뒤에 0으로 채우지만,
- **.reserve()** : **capacity** 늘리면 0으로 채우진 않음
- 즉, 벡터에 원소 추가시 **new 없이** 바로 capacity 내의 여유 메모리에서 공간을 땡겨옴 ➡️ 훨씬 빠름!!!

```cpp
std::vector<int> v {1, 2, 3};
v.reserve(1024);  // reserve

for (auto &e : v)
   cout << e << " ";  // 1 2 3 
cout << endl;

cout << v.size() << " " << v.capacity() << endl;  // 3 1024 
```

### Vector를 Stack처럼 사용하기

- **push** : vecotr는 new 없이 미리 할당 받은 capacity 내에서 땡겨옴
- **pop** : capacity는 그대로 유지한 채 size만 줄어들고 pop한 원소를 배제
- **재귀**에서 stack overflow 날때 유용
- **reserve 해놓으면 push/pop 할 때 효율 좋음**
- **더 빠르다!!**
- 다만, reserve 너무 크게 하면, 용량 부족


```cpp
#include <iostream>
#include <vector>

using namespace std;

void printStack(const std::vector<int> &stack)
{
	for (auto& e : stack)
		cout << e << " ";
	cout << endl;
}

int main()
{	
	std::vector<int> stack;

	stack.push_back(3);
	printStack(stack);
	stack.push_back(5);
	printStack(stack);
	stack.push_back(10);
	printStack(stack);
	stack.pop_back();
	printStack(stack);
	//stack.pop_back(3); // 인자 들어갈 수 없음
	stack.pop_back();
	printStack(stack);

	return 0;
}
```

***

## Recursive Function Call 재귀적 함수 호출
- 프로그램 메모리에 저장, 함수 호출 시에 그 메모리의 주소를 가지고 호출
- **stack을 사용하기에 iteration 권장**
- **종료 조건**이 들어가야 함, ansonsten Stack-overflow

```cpp
#include <iostream>

using namespace std;

void countDown(int count)
{
	cout << count << endl;

	if(count > 0) // 종료 조건
		countDown(count - 1);
}

int main()
{
	countDown(5);

	return 0;
}
```

### Proccess & Stack 

```cpp
int sumTo(int sumnum)
{
	if (sumnum <= 0)
		return 0;
	else if (sumnum <= 1)
		return 1;
	else
		return sumTo(sumnum - 1) + sumnum;

}

int main()
{
	cout << sumTo(10) << endl;

	return 0;
}
```

#### 1. 10-9-8-7-6-5-4-3-2-1 재귀호출 -> stack에 쌓임

```cpp
sumTo(10) = sumTo(9) + 10
sumTo(9) = sumTo(8) + 9
...
sumTo(2) = sumTo(1) + 2
sumTo(1) = 1               // 재귀 호출 끝
```  


#### 2. 재귀 함수 호출이 종료 후에는, stack 원리에 따라 **거꾸로 되감아 계산**

```cpp
sumTo(10) = sumTo(9) + 10
sumTo(9) = sumTo(8) + 9
...
sumTo(2) = sumTo(1) + 2
sumTo(1) = 1               // 재귀 호출 끝
```  


<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/62b1ad8d-38f8-47be-b51a-48c031a4f825">
<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/d90db898-1d6f-4b15-90c4-d221b5a6bbbf">



#### - 연습문제_피보나치 [(🖱️ 알고리즘)](https://shoark7.github.io/programming/algorithm/%ED%94%BC%EB%B3%B4%EB%82%98%EC%B9%98-%EC%95%8C%EA%B3%A0%EB%A6%AC%EC%A6%98%EC%9D%84-%ED%95%B4%EA%B2%B0%ED%95%98%EB%8A%94-5%EA%B0%80%EC%A7%80-%EB%B0%A9%EB%B2%95)

***

## 방어적 프로그래밍의 개념


### Semantic Errors 논리 오류
- 문법적 오류는 없지만, 논리적 오류

```cpp
if (x >= 5)
    cout << "x is greater than 5" << endl; // 같다도 포함
```

### Violated Assumption 가정 위반
- 사용자가 개발자가 작성한 의도와 다르게 사용하는 경우

```cpp
string hello = "Hello, my name is Jack";

cout << hello.length() << endl; // "22" 

int ix;
cin >> ix;

cout << hello[ix] << endl; // 여기서 사용자가 1000를 입력해버리면 size 넘어가서 런타임 에러 발생
```


```cpp
// 해결방안
string hello = "Hello, my name is Jack";

while(true)
{
    int ix;
    cin >> ix;

    if (ix > = 0 && ix <= hello.size() - 1)
    {
        cout << hello[ix] << endl; 
        break;
    }
    
    else
        cout << "Please try again. 사이즈 명시해주는 등" << endl;
}
```

***

## Assert 단언하기
- **디버그 모드**에서 디버깅시 **뭐 때문에 에러**가 났는지를 알 수 있는 유용한 키워드(release mode에선 실행x)
- #include <cassert>

<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/86e3e9ff-94c1-4f7e-85f7-52f535e4c054"> <img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/308fed56-a669-4bf3-bb16-c47c22a2a8c1">

### static assert(조건, "에러문구')
- **조건식이 false 라면** 컴파일 에러가 나도록 -> 바로 빨간 줄
- **컴파일타임에 결정되는 조건만 가능!!!**  ➡️  **const 변수**에!!
<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/fbb1d004-1a98-47ea-8b3b-c4fcc540e1b7">


***

## Command Line Arguments 명령줄 인수
- [🖱️ 정리 잘돼있음!](https://ansohxxn.github.io/cpp/chapter7-13/)
- [🖱️ 문자열 배열](https://nybot-house.tistory.com/7)
- **std::stoi** : 문자열을 정수

<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/c409c009-e580-42e6-96cf-98c85645b2ae">


<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/7904530c-23df-4151-a075-60d86c472ff1">
<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/6322d210-6757-43dc-9ef0-98b2600b6aea">

***


## 생략부호 Ellipsis
- [reference](https://ansohxxn.github.io/cpp/chapter7-14/)
- **매개변수의 개수가 정해져 있지 않으면** 좋겠을 때
- **몇개?** , **어떤타입으로?** 인지는 미리 정해야함
- #include <cstdarg>

<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/6514d083-cb5f-4aab-886c-e5a8f2478519">

```cpp
#include <iostream>
#include <cstdarg> //for ellipsis

using namespace std;

double findAverage(int count, ...) 
                 // 몇개의 arg 가지고 올건지
{
	double sum = 0;

	va_list list;  // 문자열로 받음

	va_start(list, count); 
		for (int arg = 0; arg < count; ++arg)
		    sum += va_arg(list, int); // 어떤 타입?? integer 변환
	va_end(list); 
	
	return sum / count; // 평균
}
```

### size와 개수 맞지 않을 때

```cpp
int main()
{
	cout << findAverage(1, 1, 2, 3, "Hello", 'c') << endl;
	cout << findAverage(3, 1, 2, 3) << endl;
	cout << findAverage(10, 1, 2, 3, 4, 5) << endl; // 쓰레기 값
	return 0;
}
```

<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/3aa4ca91-007f-47da-909c-33c4c1ad113d">