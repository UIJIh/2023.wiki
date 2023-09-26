# ✏️인프런 홍정모의 따라하며 배우는 C++
## Array_1

```c++
int my_array[] = { 1, 2, }
int my_array[5] = { 1, 2, 3, 4, 5 } 
int my_array[] { 1, 2, 3, 4, } 

my_array[enum's];  // enum과 함께 쓸 수 있
```

```c++
#include <iostream>

using namespace std;

struct Rectangle
{
	int length; 
	int width;
};

int main() {
	cout << sizeof(Rectangle) << endl;

	Rectangle rect_arr[10];  // sizeof(Rectangle) * 10

	cout << sizeof(rect_arr) << endl;

	return 0;
}
```

**- cin 으로 받은 변수(runtime)를 '정적할당된 배열' 에 할당할 수 없음!! static은 compile때 모두 완료되어야 함! (메모리)**
- 그래서 나온게 매크로로 매우 큰 값 할당 -> 함수 내에서 상수 초기화 **const** 필수!!!

<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/d9f68ded-482f-42af-8e69-097e1cdc253d">

## Array_2

- array를 함수의 parameter로 넣어줄 수 있음<br>
**- 이 때, 배열이 아니라 pointer로 받게돼서 변수 주소는 다름!!**

```c++
#include <iostream>
#define NUM_STUDENTS 100000

using namespace std;

void doSomething(int students_scores[20])
				// 배열의 첫번째 주소값 복사
{
	cout << (int)&students_scores << endl;
	         // 배열의 첫번째 주소값을 넘겨받은 "포인터" 변수임
		     // 첫번째 주소값을 저장하는 "또다른 주소"

	// 포인터 변수에 저장되어 있는 값, 즉 원래 배열 주소와 일치
	cout << (int)&students_scores[0] << endl;
	cout << (int)&students_scores[1] << endl;
	
	cout << students_scores[0] << endl;
	cout << students_scores[1] << endl;
	cout << students_scores[2] << endl;
	cout << "Size in doSomething : " << sizeof(students_scores) << endl;
					    // 포인터 사이즈 == 8
					    // 32bit 컴파일하면, 4

}

int main()
{
	const int num_students = 20;
	
	int students_scores[num_students] = { 1, 2, 3, 4, 5, 6, };
		// identifier 자체!가 주소!로 사용
	    // 따라서 & 주소 연산자 안붙여도 주소 얻을 수 있음

	cout << (int)students_scores << endl;
	cout << (int)&students_scores[0] << endl;
	cout << (int)&students_scores[1] << endl;
	cout << students_scores[0] << endl;
	cout << students_scores[1] << endl;
	cout << students_scores[2] << endl;
	cout << "Size in array : " << sizeof(students_scores) << endl;
				    // 80(4byte*20)

	doSomething(students_scores); // array
		     // 배열의 '첫번째 주소값' 을 복사
	

	return 0;

}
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