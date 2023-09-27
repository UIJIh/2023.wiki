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
### array가 구조체나 class "안"에 들어있으면? (정적배열 유지)
: pointer로 강제 변환도 안되고, 함수 파라미터로 (myStruct *name) 으로 불러와도 그냥 배열 자체로

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/da7b0b80-2c3c-4c9b-9799-70fb5e1617e1">
<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/07aa5868-cd77-4ee2-9fe9-56045e78b431">
  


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