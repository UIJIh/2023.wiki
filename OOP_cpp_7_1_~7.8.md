# ✏️인프런 홍정모의 따라하며 배우는 C++
[+ reference](https://ansohxxn.github.io/cpp/chapter7-3/)

***

## Parameter & Argument 구분
- arguments == actual parameters

```cpp
#include <iostream>

using namespace std;

int foo(int x, int y);

int foo(int x, int y)
{
	return x + y;
}

int main()
{
	int x = 1, y = 2;
	
	foo(6, 7); // 6, 7 : arguments, actual parameters
	foo(x, y + 1); // 1, 3 : arguments

}
```

***
## 1) Passing Arguments by Value (Call by Value)
- **값만 복사** !!!
- 주소/변수 x

```cpp
	int x = 1, y = 2;
	foo(x, y + 1); // 1, 3 : (arguments)value 만 전달됨. 
                       // 변수, 주소 전달x
```
***
## 2) Passing Arguments by Reference (Call by Reference)
- 가장 좋다
- 변수 자체를 넘김
- **주소 같음**
- **복사 안됨**
- 리턴값은 한개뿐, 그러나 **함수가 리턴값 여러개 줘야할 때** 쓰임
- **const** 지역변수, 안바뀌는 값엔 모두 사용 권장!!!!!!
- void Function(const int degrees, double &sin_out, double &cos_out) 순서대로 **(const니까 input, output, output)**
- void Function(**const int &x**) -> 이러면 arguments 숫자 가능 


```cpp
void func(int & x) 
{
    x = 20; 
}
int main()
{
    int a = 0;
    func(a); 
    cout << a << endl; // 20 출력
}
```
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/7e0d30d1-f5e2-4004-a7fe-82e329cca715"><img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/29d0c390-4f14-45de-ab53-fd73ea6c17cc">
 
### 포인터를 참조로 받기(passing pointer by reference)

```cpp
void func(int*& ptr)  // (int *) & ptr이나 마찬가지, 같은 주소
                      // passing pointer by reference 포인터를 참조로 받기

{
    cout << ptr << endl;
}
int main()
{
    int x = 5;
    int * ptr_x = &x;
                      // typedef int* point; 하나 정의해서 헷갈리지 않게 사용할 수 있음
                      // pint ptr_x = &x;

    func(ptr_x);  // 포인터를 참조로
}
```

### array를 전달

#### 정적
```cpp
void func(int (&arr)[4]) // 크기 일치 지정(정적할당)
{
    for (auto & elements : arr)
      cout << elements << endl;
}
int main()
{
    int array[4] = {1, 2, 3, 4};

    func(array); // 배열이름으로 넘김
}
```

#### 동적

```cpp
void func(const vector<int>& arr)
{
    for (auto & elements : arr)
      cout << elements << endl;
}
```
***


## 3) Passing Arguments by Address (Call by Address) 
- [🖱️ 헷갈릴때](https://woo-dev.tistory.com/43)
- address == pointer
- void Function(**const int &x**) 에서는 literal 넘겨받을 수 있었지만, *x 가 되면 **주소만 넘겨받을 수 있음!** 
- argement 자체, 포인트 자체의 주소는 원래 변수의 주소랑 다름
- 즉, 해당 **value의 주소값을 복사** 받은 것 뿐!!! (**call by value**)

```cpp
void func(int * ptr)
{
    *ptr = 100;
}
int main()
{
    int value = 5;
    int *ptr_value = &value;

    func(ptr_value); // 가능
    func(&value); // 가능
    func(5); // 불가!!!!
}
```

<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/11622bf9-1f1e-46f5-b18a-25e3471f38e0">
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/1c277225-f7ce-4a6d-a3a1-c4059ff62da1">

***

## 다양한 리턴

### 1) Return by Value
```cpp
int getValue(int x)
{
    int value = x * 2;
    return value;
}

int main()
{
    int value = getValue(3);

    return 0;
}
```

### 2) Return by Address (권장하지 않음)

```cpp
#include <iostream>

using namespace std;

int* getValue(int x)
{
	int value = x * 2;
	return &value;
}

int main()
{
	// 1. 변수 이미 사라졌는데 주소만? 위험
	// 2. 함수 끝나면 사라질 변수들에 dereferencing 하면 위험
	int *value = getValue(3);
	int value = *getValue(3);

	return 0;
}
```

- **delete 함수 밖에서**

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/d2879b57-b791-426d-ad2a-675e08a11655">


### 3) Return by Reference
#### reference를 받는 reference return (권장x)
- 임시로 한번만 잡아두고 그리고 사라짐(쓰레기값)

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/815cac7d-a739-4219-9b65-ed8521fbd144">

#### 배열에 접근해서 요소 수정
- my_array[30] = 10; == get(my_array, 30) = 10;
- 수학적으로 접근할 때 유용 ex. get(my_array, 30) *= 10;

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/0d8c870c-828a-4cad-8b48-ec9199679a68">


### 4) Return by Structure
- 구조체를 리턴받아 값을 받을 경우 한번에 여러개의 값을 받을 수 있음
- 함수를 하나 만들 때마다 구조체 또한 또 만들어야 하는게 단점

```cpp
using namespace std;

struct S
{
  int a, b, c, d;
};

S getStruct()   // 구조체 S를 return
{
    S my_s{1, 2, 3, 4};
    return my_s;       
};

int main()
{
    S my_s = getStruct(); // my_s라는 변수는 getStruct() 함수에서 반환한 구조체를 가짐
    cout << my_s.b << endl;

    return 0;
}
```
### 4) Return by Tuple
- 사용자 정의 자료형처럼, **2개 이상의 값을 받을 수 있음**
- structure가 들어갈 수도 있음
- []
- #include <tuple>
- **std::tuple<int, double>** FunctionName(){...}
- **std::make_tuple**
- 값 가지고 올 때, **std::get<index>(nameofvar)**

#### 방법1

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/b9ae915b-ef36-40c9-908b-82031adea28b">

#### 방법2

<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/cf5809ed-d810-470c-86c4-e29dc02e9014"><img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/f9629a60-a2b7-4c8c-a197-23aaf0bc32fe">

***

## Inline 함수
- 최적화, 그러나 권장x
- 함수 왔다갔다 하는것 시간 아까움
- **함수 정의 가장 앞**에 inline 써줌
- 함수가 아닌 것처럼 작동
- 밑에처럼 작동
<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/236d1510-7b9a-4abd-9e28-085230e4dbd7">


## Function Overloading
- 함수 이름 재사용
- 이름이 같아도 **parameter, 매개변수가 다르면** 다른 함수처럼 정의함
- 자료형에 알아서 찾아감 -> 그러나 **compile 때 결정**!!!

```cpp
void getRandom(int & x) { }
// 굳이 int getRandom(int x) 하는 것보다는
void getRandom(double & x) { }

int main()
{
    int x;
    getRandom(x); // x는 int이므로 void getRandom(int & x) 함수가 오버로딩되어 호출된다.
    
}
```

### 함수 중복 선언 불가 (typedef 쓰더라도)
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/dac6bc7a-a774-4c54-b180-37bdbbed8809">

### 자료형 맞지 않을때 or 중복일
#### 1) 맞지 않을 때 - const로 맞춰주기

```cpp
void print(const char * value){}
void print(int value){}

int main()
{
    print(0);    
    print('a');   
    // string
    print("a");  // void print(const char * value) 에 매칭
                 // void print(char * value) 라면 불가

    return 0;
}
```

#### 2) ambiguous 중복 - casting

<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/44759e9e-3a8b-41e6-8b35-e12777a9d956"> <img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/994cbba5-d8f2-4028-9fa6-046babe47e69">

***

## Default Parameters 매개변수의 기본값
- 맨 오른쪽 default 되어있어야 왼쪽 default도 가능

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/00283c5f-8143-42f3-8008-d039c32b6339">

### declaration dafault(헤더파일,프로토타입) - definition(바디)에 default 불가
<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/4b8b1da2-5f5f-4451-be68-c115398721cc">


### definition에 dafault - declaration에 default 불가 
- 잘 안쓰임, header(프로토타입)에 다 정의하는게 나음


### string default

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/d611a95b-67da-4983-8494-8fb161fc33bc">


### overloading - ambiguous 문제
- 에러! 두 함수 다 매칭 가능하니까 애매

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/cc7845a3-7635-42a5-9eb2-b651c97bcc7c">