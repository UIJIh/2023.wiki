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

	cout << (int)students_scores << endl; // 이건 첫번째 요소의 주소와 같은 뜻
										  // == (int)&students_scores[0]


	// 포인터 변수에 저장되어 있는 값, 즉 원래 배열 주소와 일치
	cout << (int)&students_scores[0] << endl;  // 원래 정적배열은,
											   // == (int)& students_scores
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
	cout << (int)&students_scores[0] << endl; // 주소
	cout << (int)&students_scores[1] << endl; // 주소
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

## Aarray & For

```c++
#include <iostream>

using namespace std;

int main()
{
	int scores[] = { 84, 92, 76, 100, 56 };
	
	const int num_students = sizeof(scores) / sizeof(int);

	int total_score = 0;
	int max_score = 0;

	for (int i = 0; i < num_students; ++i) // 증감식은 루프 반복 끝나고! 실행
	{
		total_score += scores[i];

		max_score = (max_score < scores[i]) ? scores[i] : max_score;
		//if (max_score < scores[i]) max_score = scores[i];
		//else 없으면 그냥 넘어감
			
	}

	double avg_score = static_cast<double>(total_score) / num_students;
					  // 나누기 전에 total_score 을 캐스팅

	return 0;

}
```

## Array & Selection Sort 선택 정렬

<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/b410737f-b66b-47cc-adaa-d7ad68979fe6"><img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/a0400fd3-ab63-4a78-9394-3462c250bda7">


```c++
#include <iostream>

using namespace std;

void printArray(const int array[], const int length)
{
	for (int index = 0; index < length; ++index)
	{
		cout << array[index] << " ";
	}
	cout << endl; 
}

int main()
{
	const int length = 5;

	int array[length] = { 7, 5, 3, 1, 4};

	printArray(array, length);

	// std::swap
	// 선택정렬

	for (int i = 0; i < length - 1; ++i)
	{
		int smallestIndex = i;

		for (int currentIndex = i + 1; currentIndex < length; ++currentIndex)
		{
			if (array[smallestIndex] > array[currentIndex]) // 기준보다 더 작은 값 발견하면
			{
				smallestIndex = currentIndex; // swap
			}
		}

		{
			int temp = array[smallestIndex]; // 기준보다 더 작은 값을 temp에
			array[smallestIndex] = array[i]; // array swap
			array[i] = temp; // 첫번째 자리 - 아까 찾은 더 작은값으로 변경
		}
		printArray(array, length);
	}

}
```
## Multi-Dimensional Array 정적 다차원 배열

```c++
#include <iostream>

using namespace std;

int main()
{
	const int num_rows = 3;
	const int num_columns = 5;

	int array[num_rows][num_columns] =
		    // 삭제가능   columns은 써줘야돼
	{
		{1, 2, 3, 4, 5}, // row 0
		{1, 2, 3, },
		{1, 2, 3, 4, }

	};

	for (int row = 0; row < num_rows; ++row)
	{
		for (int col = 0; col < num_columns; ++col)
		{
			//cout << array[row][col] << '\t';
			cout << (int)&array[row][col] << '\t'; // 메모리주소 1차원!!!(4byte씩 차이)

		}
		cout << endl;
	}

	int array[5][4][3]; // 3차원


	return 0;

}
```

## char Name[] 배열 문자열

- 마지막 [] 은 NULL -> 널캐릭터는 출력x
- 단어 중간 빈칸도 아스키코드 출력

```c++
#include <iostream>

using namespace std;

int main()
{
	char myString[55];

/*	cin >> myString;*/   // 빈칸 있으면 버퍼니까
	cin.getline(myString, 255);
	myString[4] = '\0'; // NULL -> 마지막이란 뜻이라서 이 전까지만 출력함
	cout << myString << endl;


	cin.getline(myString, 255);

	int ix = 0;
	while (true)
	{
		if (myString[ix] == '\0') break;  // 널캐릭터는 출력x

		cout << myString[ix] << " " << (int)myString[ix] << endl;
		++ix;  // 안해주면 무한루프
	}
	return 0;
}	
```

### strcpy_s(카피할곳, 사이즈, 원본)

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/b5ead486-6eb9-4c72-a3b6-4774b42f66cf">


### strcat : 뒤에 한번 더 붙여줌

```c++
strcat(dest, source); // 뒤에 붙여줌
cout << "source : " << source << endl;
cout << "dest : " << dest << endl;  // copy this!copy this!
```
### strcmp : 같으면 0, 같지 않으면 1 or -1

- str1(dest) < str2(source) 인 경우에는 음수 반환

- str1 > str2 인 경우에는 양수 반환

- str1 == str2 인 경우에는 0을 반환 합니다.


```c++
cout << strcmp(dest, source) << endl;
```