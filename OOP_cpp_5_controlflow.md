# ✏️인프런 홍정모의 따라하며 배우는 C++

## Control Flow 제어 흐름
- flow chart 순서도
<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/76037fd9-b8e2-4b60-a3c6-05ffcd18c58f"><br>
- **exit(0)** : 긴급하게 끝내거나 디버깅할 때

## If문
- 두 줄 이상 블럭으로 묶기 (원래 블럭으로 다 묶인 것 local)
- **else if** 문에서 **return 0** 이나 **exit(0)** 으로 중간에 if 문 중단할 수 있음
- **if (1);** (if문 옆 세미콜론) 그러면 if문과 상관없이 그 다음 {} 실행문 항상 실행
- **if (x = 0)** ->  x = 0 **초기화** 후, if(x) ➡️ if (0)

```c++
#include <iostream>

using namespace std;

int main()
{
	int x;
	cin >> x;

	if (1) // while(true)
  //{
		int x = 5;
  //}   따라서 이 블럭 벗어나면 x=5 값 없어짐!!!!!

	else
	{ // 안에 다시 if/else 문 계속 넣을 수 있지만 권장 x => else if
		int x = 6;
	}

	cout << x << endl;


	if (x > y)     return y;  // 한줄에 가능
	// 혹은 return (x > y) ? y : x ;

	return 0;

}
```
## switch-case
- break 를 넣어야 밑에 실행 x
- 일부러 break 넣는 경우도 있음 (주석)
- 변수 선언/초기화 주의하기

```c++
#include <iostream>

using namespace std;

enum class Colors
{
	BLACK,
	WHITE,
	RED,
	BLUE,
};

void PrintColorName(Colors color)
{
	//if (color == Colors::BLACK)
	//	cout << "Black" << endl;
	// ... 너무 노가다

	switch (static_cast<int>(color))
		// color를 int 형으로 변환

		// 함수/변수선언 가능
		// 그러나 초기화 x -> case문에서 대입

	{
	case 0: // Colors::BLACK 
		cout << "Black";

		// case 문에서 변수 초기화한건 여기서만 해당
		// 그러나 변수 "선언"은 switch문 내에서 global처럼 (다른 case에서도 쓸 수 있음)

		break;
	case 1:
	{ 
		cout << "White";
		break;
	}
	case 2:
	{
		cout << "Red";
		break;
	}

	default: // 정의된 case 외의 것
		cout << "undefined";
		break;

		cout << endl;   // 한번에
	}

}

int main()
{
	PrintColorName(Colors::BLUE);

	return 0;
}
```
## goto
- cpu가 goto를 만나면 지정된 곳으로 

```c++
#include <iostream>
#include <cmath>   // sqrt()

using namespace std;

int main()
{
	double x;

tryAgain : // label 책갈피처럼
	cout << "non-neg num. \n";
	cin >> x;

	if (x < 0.0) // 음수 방지
		goto tryAgain;  // label로 가기

	cout << sqrt(x) << endl;

}
```

```c++
	goto skip;

	int x = 5; // 그럼 얘는 건너뛰게 되는 것임

skip: 
	x += 3;  // x는 없는것
```

## While
- 무한루프 의도적일 때 좋
- count (while & goto)
- **unsigned**를 음수로 count하면 **"overflow"** 문제!!
- 그래도 최적화 때는 unsigned 좋음
- **if(count % 5 == 0) cout << "hii" << count << endl;**  -> 5번에 한번씩 출력

```c++
#include <iostream>

using namespace std;

int main()
{
	while (count < 10) // ()안이 true일때 
	{
		static int count = 0; 
		cout << ++count << endl;
		//혹은 따로 밑에 줄 ++count

		if (count == 10) break;  // 루프 탈출
	}

// while문 -> goto
	int count = 0;

count:
	cout << count << endl;
	++count;

	if (count < 0)
		goto count;

}
```

```c++
#include <iostream>

using namespace std;

int main()
{
	int outer_count = 1;

	while (outer_count <= 5)  // 1~5
	{
		int inner_count = 1;
		while (inner_count <= outer_count)
		{
			cout << inner_count++ << " ";
		}

		cout << endl;
		++outer_count;

	}
}
```

### 연습문제 (54321...1)

```c++
#include <iostream>

using namespace std;

int main()

{
	int outer = 1;
	while (outer <= 5)
	{
		int inner = 5;

		while (outer <= inner)
		{
			cout << inner << " ";
			--inner;
		}
		cout << endl;
		++outer;
	}

	return 0;

}
```

## do-while문
- do 실행 후, 조건문 false일 때 빠져나옴
- **do** ➕ **while** ➕ **;** !!!!

```c++
#include <iostream>

using namespace std;

int main()
{
	int selection;
	do // 우선 실행
	{
		cout << "1.add" << endl;
		cin >> selection;
	} while (selection <= 0 || selection >= 5);  // 조건식 true면 다시 실행

	cout << "You selected " << selection << endl;

	return 0;
}
```

## for문
- for( 초기화; 조건문; 증감) -> **iteration** 반복
- 변수 2개 가능(**,** 이용)
- for(; 조건문; 중감)
- for (;; 증감) -> true 무한루프  🆚  while() -> 컴파일에러
- **<=** 보단 **<** 선호
- 이중루프

### 연습문제 (구구단)

```c++
#include <iostream>

using namespace std;

int main()
{

	for (int num_1 = 1; !(num_1 > 9); num_1++)
	{
		cout << num_1 << "단 시작!" << endl;

		for (int num_2 = 1; !(num_2 > 9); num_2++)
		{
			cout << num_1 << " x " << num_2 << " = " << num_1 * num_2 << endl;

		}
	}
}
```

## break/continue
- return은 아예 함수밖으로 나감 
- break는 루프 탈출
- continue는 조건 만족시킬시, 루프 내 밑 코드 실행하지 않고 다시 증감 

```c++
do
{
	if (count == 5)
            continue;

	cout << count << endl;  // 5일 때 출력을 안함

}while (++count < 10);  // continue 때문에
```

<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/c1902f06-26f1-4bab-a0ed-ee8ee089ac04">
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/80678265-04ec-4b5e-ab5f-bf0ced9c535e">

## Random Number 난수
- 다시 사용되기 위해 **static** 변수
- **srand(), rand()** : seed 설정, 실행
- seed number 원래는 고정돼있음(디버깅땐 꼭 고정) -> **time** 이용하면 randomly (혹은 밑에 사진 첨부 - distribution)

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/afbda147-0297-4b77-8ffc-96c27be3cb18">

<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/368a44b0-9d35-4218-b1d6-69e900988533">
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/d54f412d-b914-47e1-8b13-d15af5172def">

## std::cin
- 의도치 않은 input에 대해 & 버퍼

  ### std::cin.ignore(32767, '\n');
  ### while(true) ... if(제대로 입력) return;
  ### inf(std::cin.fail()) { std::cin.clear() / ignore / ... } else {ignore / return;}