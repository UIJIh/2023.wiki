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
- casting 해야 주소 출력 : uintptr_t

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
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/ebf8ca4f-3903-4dc5-9ac2-70665b614d2d"> <img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/fdb7fdf4-73aa-448c-bec8-d1c9b0f1d9c7">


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
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/d40f73d7-0496-4cd0-83e5-3cf9033d1c8e"> <img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/60babf60-e08b-47b7-a234-9149ca6d81d9">

## 동적 할당 배열

### 배열은 원래 정적 할당 
- int array[length], 여기서 length는 **정적할당, compile time** 으로 꽉 잡아줘야 
- resize 안

```c++
#include <iostream>

using namespace std;

int main()
{
	const int length = 5;

	int array[length];

	return 0;
}
```

### 동적 할당 배열(cin, pointer)
- new int[length] 크기 무조건 넣어야함!
- resize 간접적으로 가능 (원래 배열은 정적이라 안됨)

```c++
#include <iostream>

using namespace std;

int main()
{
	int length;

	cin >> length;

	int* array = new int[length](); // assingment 안해주면 0 자동부여

	for (int i = 0; i < length; ++i)
	{
		//array[i] = i;
		cout << array[i] << endl;

	}

	delete [] array;

	return 0; // delete 안써도 됨
}
```


## Pointer & Const
- const int *ptr : pointer가 가리키고 있는 주소의 "값"을 변경 x
- 즉, 주소값은 변경할 수 있는 것

```c++
#include <iostream>

using namespace std;

int main()
{
	int value1 = 5;
	const int *ptr1 = &value1;

	int value2 = 6;
	ptr1 = &value2;
// *ptr 은 변경 안됨

	int value3 = 5;
	int *const ptr2 = &value3; // pointer 자체가 상수니까, const 초기화 해줘야함
	*ptr2 = 6;
//  ptr은 상수니까 변경 안됨

	const int *const ptr3 = &value; // 값도 바꾸지말고, 주소값도 바꾸지 말것 (함수 param으로 쓰임)

	return 0;
}
```

## Reference Variable 참조 변수
- dereferecing 할때 일일이 * 붙이기 귀찮음
- &reference는 그냥 **복제된 변수의 별명** 같은 것
- 따라서 literal은 안되고 **변수**로만 초기화, **초기화**는 반드시!!
- const 변수 넣을거면 reference도 const로 초기화 
- nullptr은 주소가 텅빈 값

<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/9a6e96f4-c3b8-49c0-9b95-e10adc8fb469">
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/cf2b5749-10d0-4a9f-a688-47f7e608bdde">
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/33bab0f6-a372-4377-81ff-77cc43d1d617">    

```c++
#include <iostream>

using namespace std;

int main()
{
	int value = 5;
	
	int* ptr = nullptr; // 주소값 0으로 할당
	ptr = &value;

	int &ref = value; 

	cout << ref << endl;

	ref = 10; // == *ptr = 10 
                  // 다른 변수로 교체도 가능

	cout << value << " " << ref << endl; // 둘 다 바뀜

	return 0;
}
```

### pointer & variable & reference
<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/399306f3-bc8f-40f5-925a-154461e16a85">

```c++
void doSomething(int& n) // 주소자체도 복사가 되어서 pointer 보다 효율이 좋음
              // const int &n 이면 안에서 값 변경 안됨
{
	n = 10; // 값 변경 가능
	cout << "in doSomething : " << n << ", add : " << &n << endl;
}
```

### Array & Reference
- **배열의 길이 명시** : int (&arr)[#length]
<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/560109de-06b5-4c0b-829e-69277294ede6">

### Structure & Reference
- 효율과 속도

<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/a3522531-654c-4f77-949a-b83dbcef8bf7"> <img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/c7fc5a15-134b-45a2-b7f4-dc558fd11352">


## Const & Reference
- const int 변수를 reference로 받을 수는 없음
- 대신 reference만 const이거나 둘 다 const로 초기화
- const를 쓰면 **변수말고 연산이나 숫자로 초기화 **가능
- 함수 인자에서도, nameFunction(3) 이런식으로 숫자로 바로 넣기 가능

<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/fb740dba-576c-46c5-a7ed-80e17ee356ed"> <img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/8af7472d-64d8-4936-a46f-dddb35094888">

```c++
#include <iostream>

using namespace std;

int main()
{
    const int x = 5;
	const int &ref_x = 3 + 7;		

	cout << ref_x << endl;
	cout << &ref_x << endl;

	return 0;

}
```
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/a1d7a54c-b6e4-456a-b306-64ee80a106aa">


## Member Selection Operators 멤버 선택 연산자
- Structure나 class에서

```c++
#include <iostream>

struct Person
{
	int age;
	double weight;
};

int main()
{
	Person person;
	person.age = 5;

	Person &ref = person;
	ref.age = 15;

	Person *ptr = &person;
	ptr->age = 30;
	(*ptr).age = 30;  // 잘 안쓰임

	Person& ref2 = *ptr;
	ref2.age = 45;

	std::cout << &person << std::endl;
	std::cout << &ref2 << std::endl;  // 같음
}
```


## For-each 반복문 [(reference)](https://ansohxxn.github.io/cpp/chapter6-16/)

### for (auto i : 배열이름)
- auto : 반복자 i(지역변수)의 데이터 타입, **배열**의 타입에 따라 자료형이 결정
- auto i에 배열의 원소들이 순서대로 대입되어 들어옴

<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/aaa9a6a3-badc-4f2b-904e-5712e9444ff6"> <img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/4caf1150-7dc8-440f-b07c-df55fd4c0249">

```c++
int main()
{
	int fibonacci[] = { 0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89 };

	for (const auto & number : fibonacci)  // const 참조 반복 : 변경x
		cout << number << endl;
	cout << endl;

	return 0;
}
```

```c++
#include<iostream>
#include <limits>
#include <algorithm> // max

using namespace std;

int main()
{
	int fibonacci[] = {0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89};

	int max_number = std::numeric_limits<int>::lowest(); // -2147483648

	for (const auto& n : fibonacci)
		max_number = std::max(max_number, n); // 둘 중 뭐가 max인지
	cout << max_number << endl;

	return 0;
}
```

### std::vector
- array를 동적할당(new)하면, for-each 사용불가해서 vector 사용
<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/cc6eacbe-012f-4971-907f-6828b3b83b0a">


## void Pointer (generic pointer)
- 모든 데이터 타입을 generic 포괄적으로
- pointer 연산 안됨 : 대체 어떤 자료형인지 알수가 없으니
- ** dereferencing도 안됨!!!** : casting 해야함!!!
- ***static_cast<float*>(ptr)**
- 다행히 최근에는 이렇게까지 안해도 됨 (문법 있음)

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/a58ff056-1936-4fa5-90a2-33700985270d">
<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/a15c55a8-ac3d-4781-8fef-fe1240b1ad27">


## 이중 포인터와 동적 다차원 배열
- 삼중/사중 포인터도 가능 
- **2차원 행렬** 구현에서 쓰임
- **ptrptr == *(*ptrptr) == *ptr == value

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/890cc714-9fbb-46a7-80f9-b4e02b05b6c1">

### 2차원 배열

```c++
#include<iostream>

using namespace std;

int main()
{
	const int row = 3;
	const int col = 5;

	const int s2da[][5] =
	{
		{1, 2, 3, 4, 5},
		{6 ,7, 8, 9, 10},
		{11, 12, 13, 14, 15}
	};

	int* r1 = new int[col] {1, 2, 3, 4, 5};
	int* r2 = new int[col] {6, 7, 8, 9, 10};
	int* r3 = new int[col] {11, 12, 13, 14, 15};

	int** matrix = new int* [row] {r1, r2, r3}; // r1,2,3 값들에 접근

	for (int r = 0; r < row; ++r)
	{
		for (int c = 0; c < col; ++c)
			cout << matrix[r][c] << "\t";
		cout << endl;
	}
	
	delete[] r1;
	delete[] r2;
	delete[] r3;
	delete[] rows;

	return 0;
}
```


#### delete, for 문으로 처리

```c++
#include<iostream>

using namespace std;

int main()
{
	const int s2da[][5] =
	{
		{1, 2, 3, 4, 5},
		{6 ,7, 8, 9, 10},
		{11, 12, 13, 14, 15}
	};

	const int row = 3;
	const int col = 5;

	int** matrix = new int* [row];  // length는 3인 pointer array를 생성
					// 얘 delete 하기

	for (int r = 0; r < row; ++r)  // 3번 iterable
		matrix[r] = new int[col];  // 2차원 만들기 : 3개의 row가 있는데, 각 row는 5개의 length, col을 가짐
					// 얘 먼저 delete 하고, 위

	for (int r = 0; r < row; ++r)      // 3번 row만큼
	{
		for (int c = 0; c < col; ++c)  // 5번 col만큼
			matrix[r][c] = s2da[r][c]; // 각 row에서 칼럼채워주는데, 이를 원래 정의한 matrix에서 정보 가지고옴
	}


	// print all matrix
	for (int r = 0; r < row; ++r)
	{
		for (int c = 0; c < col; ++c)
			cout << matrix[r][c] << "\t";
		cout << endl;
	}
	
	// delete through for
	for (int r = 0; r < row; ++r)
		delete[] matrix[r];
			    // 변수명

	delete matrix;

	//delete[] r1;
	//delete[] r2;
	//delete[] r3;
	//delete[] matrix;

	return 0;
}
```



### 이중포인터를 사용하지 않고, 1차원 배열로 2차원 배열 표현하기
- matrix[c + col * r] : 첫번째 row, row 인덱스0 -> matrix 인덱스 0~c 값 채우기
- matrix[c + col * r] : 두번째 row, row 인덱스1 -> matrix 인덱스 앞에 5번 반복한 것(col*1) + 0~c 
...                       


```c++
#include<iostream>

using namespace std;

int main()
{
	const int s2da[][5] =
	{
		{1, 2, 3, 4, 5},
		{6 ,7, 8, 9, 10},
		{11, 12, 13, 14, 15}
	};

	const int row = 3;
	const int col = 5;

	int* matrix = new int[row * col]; // 1차원이 2차원인 것처럼
	for (int r = 0; r < row; ++r)
	{
		for (int c = 0; c < col; ++c)
			matrix[c + col * r] = s2da[r][c];
	}

	for (int r = 0; r < row; ++r)
	{
		for (int c = 0; c < col; ++c)
			cout << matrix[c + col * r] << "\t";
		cout << endl;
	}

	delete matrix;
```

## std::array : 정적 array 대체

- #include <array>
- **정적 메모리** 할당 -> **배열의 크기** 반드시 명시
- 변수 불가, 상수나 literal
- **수정 가능!!**
- 요소 접근시, **at()** 함수 : **my_arr.at(0)**  ->  index 넘어가면 예외처리, 그래서 속도는 조금 느림!

```cpp
std::array <int, 5> my_arr = {1, 2, 3, 4, 5};
int array [5] = {1, 2, 3, 4, 5};

array = {2, 3, 4, 5, 6};  // 수정 불가능
my_arr = {2, 3, 4, 5, 6}; // 수정 가능
```

### 함수파라미터로 std::array를 보낼 때 원래 성질이 그대로 복사
- 배열이 크면 복사하는 **시간이 오래걸릴수도**

```cpp
#include<iostream>
#include <array>

using namespace std;

// void printLength(array<int, 5> my_arr)  // 시간 오래걸릴수도!! 
void printLength(const array<int, 5>& my_arr)  
{
	cout << my_arr.size() << endl; // 원소의 개수
}

int main()
{
	array<int, 5> my_arr = { 1, 2, 3, 4, 5 };

	printLength(my_arr);

	return 0;
}
```

### 오름차순/내림차순
- #include <algorithm>
- std::sort(my_arr.시작, my_arr.끝)

```cpp
#include<iostream>
#include <array>
#include <algorithm>

int main()
{
	array<int, 5> my_arr = { 4, 2, 1, 8, 5 };

	std::sort(my_arr.begin(), my_arr.end());   // 오름차순
	std::sort(my_arr.rbegin(), my_arr.rend()); // 내림차순

     // 정렬을 시작할 인덱스의 iterator
     // auto start = my_arr.begin() + 1; // 인덱스 1부터 시작 (0부터 시작하는 인덱스 체계)
   

	// 하나씩 print
	for (auto& element : my_arr)
		cout << element << " ";
	cout << endl;

```


## std::vector : 동적 array 대체
- size 명시 안해도 됨 <-> std::array
- size 증감 가능
- .at() 함수 & .size() 동일
- 동적할당이지만 **delete 안해도 됨**
```cpp
#include<iostream>
#include <vector>

using namespace std;

int main()
{
	int* my_arr = new int[5];

//  std::array<int, 5> array 사이즈 명시해야했음
	std::vector<int> array; // size 명시안해도 됨

	std::vector<int> array2{ 1, 2, 3, 4, }; // 마지막 쉼표는 무시, 4개 요소임

	for (auto& itr : array2)
		cout << itr << " ";
	cout << array2.at(0) << endl; // 이건 std::array와 동일
	cout << array2.size() << endl; // 원소 개수, 이것도 동일
	
	// resize 증감
	array2.resize(10);

	// int *my_arr = new int[5]; 동적 배열
	delete[] my_arr;
	// 위와 달리 delete 할 필요 없음 
	
	return 0;
}
```