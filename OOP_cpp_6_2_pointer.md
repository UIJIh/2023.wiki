# ✏️인프런 홍정모의 따라하며 배우는 C++

## Pointer Tutorial
- de-reference operator (*) : 값에 접근 
- ***(&x)** : x 주소의 값

### 포인터 '변수' 
**- 포인터도 결국 주소를 가리키는 변수!**

**- 데이터 타입 가지고 있음**
- 각각 (*) ◀️ 다 붙여주기

- pointer형과 변수형이 같아야함(double 변수는 int pointer로 받지 못해)

- 주소값 4/8 byte 고정

```c++
int x = 5;

int *ptr_x = &x, *ptr_y = &x;  // pointer형과 변수형이 같아야함!! 
                               // double x는 int pointer로 받지 못해

cout << ptr_x << endl;  // 주소 출력
cout << *ptr_x << endl; // 주소로 가서 값에 도달 (de-referencing)
```
### typeid(ptr).name()
: 출력하면 => int *


## Null Pointer

```c++
#include <iostream>

using namespace std;

void doSomething(double *ptr)
               // 파라미터로 넘어온 값은 다른 메모리 씀
{
	if (ptr != NULL)
	{
	// do something usefull
	cout << *ptr << endl;
	}
	else { cout << "NULL Ptr!!" << endl; }

}

int main()
{
	double *ptr{ nullptr }; // 혹은 NULL or 0

	doSomething(ptr);
	doSomething(nullptr);

	return 0;
}
```
### std::nullptr_t
**: nullpointer 변수 밖에 못옴**

## Pointer & Static Array 정적배열

### Static 배열
- &(array[0]) == &array[0] == array : 주소
- *array : 첫번째 주소의 "값"

### 배열을 함수의 인자로 받으면?
**- 포인터!!** :  void printArray(int array[])  ==  void printArray(int *array) ➡️  정적배열x

**- 그래서 함수 안에서 값 바꾸면 밖에서도 바뀜!!!**

```c++
#include <iostream>

using namespace std;

void printArray(int array[])
//void printArray(int *array)
{
	cout << "sizeof(array) in fun: " << sizeof(array) << endl;
}


int main()
{
	int array[5] = { 1, 2, 3, 4, 5 };

	cout << "sizeof(array): " << sizeof(array) << endl; // 4*5 = 20
	printArray(array); // parameter로 받으면 pointer


	int *ptr = array;  // ptr 자체의 주소는 다름, 그러나 array의 첫번째 요소를 가리킴!

	cout << "*ptr: " << *ptr << endl;  // 값!!
	cout << "ptr: " << ptr << endl;  // 포인터가 가리키는 주소 == array 첫번째 요소 주소
	cout << "&ptr: " << &ptr << endl;  // ptr 자체의 주소 (array랑 다름)
	cout << "array: " << array << endl;

	cout << "sizeof(ptr): " << sizeof(ptr) << endl; // pointer 자체의 사이즈
	cout << "sizeof(&ptr): " << sizeof(&ptr) << endl; // 마찬가지

	return 0;

}
```

```python
Q. ptr을 출력했을때는 포인터가 가리키는 주소, 즉 array의 주소를 반환하면서,
왜 sizeof(ptr)에서는 &ptr을 하지 않았는데도 pointer 자체의 주소에 대한 size를 반환하나요?? 앞선 논리처럼 array 첫번째 요소,[0]에 대한 size를 반환해야하는 것 아닌가요?


A. sizeof() 연산자는 인자의 자료형 크기를 반환합니다.

질문해주신 코드에서 ptr 의 자료형은 int* 입니다.
따라서, sizeof(ptr) 은 int* 자료형의 크기를 반환합니다.
반면, sizeof(&ptr) 에서 &ptr 은 포인터 변수 ptr 의 주소이므로, &ptr 의 자료형인 int** 의 크기가 반환됩니다.

만약, sizeof(array[0]) 이나 sizeof(*ptr) 과 같이 사용해보시면, 기대하시는 것처럼 배열의 첫 번째 요소인 int 자료형의 크기 4 바이트 결과를 얻으실 수 있습니다.
```


### array가 구조체나 class "안"에 들어있으면? (정적배열 유지)
: pointer로 강제 변환도 안되고, 함수 파라미터로 (myStruct *name) 으로 불러와도 그냥 배열 자체로

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/da7b0b80-2c3c-4c9b-9799-70fb5e1617e1">
<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/07aa5868-cd77-4ee2-9fe9-56045e78b431">


## 포인터 연산과 배열 인덱싱
- pointer int casting -> uintptr_t()

**- 포인터 변수에 연산 취하면, 포인터가 가리키고 있는 주소에서 자료형 byte씩**

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/08aeebdf-8eab-4961-86d4-e702fc45055c">


```c++

	int array[] = { 1, 2, 3, 4, 5 }; // int(4byte)만큼 각 요소들 주소값 차이
	int *ptr = array;

	for (int i = 0; i < 5; ++i)
	{
		cout << uintptr_t(ptr+i) << " " << *(ptr+i) << endl;
	}

```

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/b128f49d-9408-4ac3-b60b-e5ec9cfe76bf">

### 연습문제

```c++
#include <iostream>
using namespace std;

int main()
{
    char name[] = "Jack jack";

    char* ptr = name;

    const int n_name = sizeof(name) / sizeof(char);

    while (*ptr != '\0')
    {
        cout << *(ptr) << '\t' << static_cast<int>(*ptr) << endl;
        ++ptr;
    }

    return 0;
}
```

## C 스타일의 문자열 Symbolic 상수
**- 문자열은 주소가 아니라, null 만날때까지 어레이 모두 출력함**
- 위험성이 있음
- 캐스팅해야 주소 출력 : uintptr_t

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/76fe0d01-03c1-423c-814e-93432e5905b3">

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/63be0075-69b7-45e4-9fc1-915224878a94">


```c++
#include <iostream>

using namespace std;

int main()
{
	//char *name = "Jack Jack";
	//		   // 리터럴x, 담길 주소가 필요한 것

	const char *name = "Jack Jack";
	const char *name2 = "Jack Jack";

	cout << (uintptr_t)name << endl;
	cout << (uintptr_t)name2 << endl;
	// 주소같음

	return 0;
}
```
## Dynamic Memory Allocation & new/delete
### 1. 정적 메모리 할당 Static & Compile Time
- **전역변수/스태틱변수**처럼 한번 만들면 프로그램 끝날때까지 계속 메모리 유지

**- STACK** : 용량 작음

### 2. 자동 메모리 할당 Auto
- **함수 매개 변수/지역 변수**를 선언하거나 정적배열을 선언했을때, 블럭 밖으로 나가면 다시 메모리가 os로 할당

### 3. 동적 메모리 할당 Dynamic & Run Time
- pointer

**- HEAP** : 메모리 크게 받을 수 있음

#### new & delete
- os에게 datatype만큼 메모리를 받아오고 다시 반환
- **모든 메모리가 다 쓰이고 있을때** : **std::nothrow** (다른 프로그램이 메모리 반환할때까지 기다렸다가 메모리 할당 받는 방법) OR  프로그램 죽이기
- delete : 반납 후에도 포인터 자체의 주소는 남아있음(ptr), 즉 포인터 변수는 유지, 그러나 값은 해제(*ptr)
- 그래서 반납 후에 ptr = nullptr/0/NULL; 


```c++
int *ptr = new (std::nothrow) int;  // integer 사이즈에 맞춰서 os에게 메모리를 받아
*ptr = 7;

int *ptr = new (std::nothrow) int{ 7 };

delete ptr;
ptr = nullptr;
```
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/ebf8ca4f-3903-4dc5-9ac2-70665b614d2d">
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/fdb7fdf4-73aa-448c-bec8-d1c9b0f1d9c7">


```c++
#include <iostream>

using namespace std;

int main()
{
	int *ptr = new (std::nothrow) int{ 7 };
	int *ptr2 = ptr;

	delete ptr;
	ptr = nullptr;
	ptr2 = nullptr; // 까먹고 안하는 경우, 최근엔 스마트포인터 사용

	return 0;
}
```

#### Memory Leak (delete)
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/d40f73d7-0496-4cd0-83e5-3cf9033d1c8e">
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/60babf60-e08b-47b7-a234-9149ca6d81d9">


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
```c++
```