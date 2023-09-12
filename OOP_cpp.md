# ✏️인프런 홍정모의 따라하며 배우는 C++
## Orientation
### prgramming language
1. 기계어 언어
2. 어셈블리 언어 : 저수준    -> 하드웨어 제어에 유리
3. 고수준 언어 : C, C++ etc  ->  사람에게 가까움
<br>
<br>
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/cc98d391-61f4-4e17-bdcc-1562dc57823b">
<br>
<br>
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/9334fae9-4f53-4b26-867d-f5655ff4f36b">
<br>
<br>
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/3f5c36cd-a295-411e-bd45-a270aea3d7f0">
<br>
<br>
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/c64c5c70-ad8a-4eeb-9da8-5d95e9d96e91">
 
### object file
앞서 컴파일 단계에서 컴파일러가 고급언어를 저수준 언어로 번역을 해줬습니다. 그러면 이 저수준 언어(어셈블리어)를 최종적으로 기계어로 번역을 해주어야겠죠? 이 어셈블리어를 기계어로 번역해주는 프로그램을 어셈블러(Assembler)라고 합니다.

이렇게 CPU가 이해할 수 있는 언어로 번역된 파일을 보통 Object File 이라고도 하는데, 직역하면 '객체 파일'이라고 하지만, 대부분은 객체라 하지 않고 '목적 파일'이라고 합니다.<br>
(reference : https://st-lab.tistory.com/176)

## Hello World!
```c++
#include <iostream>  // 화면 출력

int main()
{
	std::cout << "Hello, World!" << std::endl;
	

	return 0;
}

// 결과창 ~.exe 실행되었다는 뜻
// 비쥬얼스튜디오 프로그램 열지 않고 콘솔로 실행 가능(exe파일 불러오기)
// build에서 결과 지우면 debug 폴더 비워짐
// debug 모드 느림!!!! release 모델로 제출
// 보통 x64 사용
```

### 솔루션(sln) & 프로젝트(언어통일x)
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/8f188779-0546-4db5-9d9e-a66990fd90f7">
<img width="500" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/78f835b2-62c7-4da8-8183-449ddc6b2264">
<br>

### 객체 objecht : 메모리에 저장된 의미있는 정보들<br>
### 변수 variable : 사람이 인식할 수 있는 이름(주소의 다른 이름)

```c++
#include <iostream> /*
input output stream 출력 가능케 함 (standard library에 포함)
include 전처리기 " preprocessor directive " */

int main(void)
{
	int x = 2;  // initialization 변수 선언 (메모리 할당->객체임!)  " literal "
				// garbage 값 생기지 않도록 변수 초기화 미리하기
//==int x(5);

	x = 5; // assingment

	int y = x + 3;
	// l-value : memory 주소 가지고 있음
	      // x는 값 (r-value)
	std::cout << y << std::endl;
	// cout 함수 정의       endline
	// std(namespace/standard library) 안에:: cout

	std::cout << &y << std::endl;  // 주소 ampersand

	return 0;
}
```

## tutorial
### cin, cout, \t, \a, \n

```c++
#include <iostream>  // cout, cin, endl, ...
#include <cstdio>	// printf

int main()
{
	std::cout << "Hello\n"; // << std::endl;  
                               // 같진 않음
	std::cout << "abc" << "\t" << "hi" << "        " << "응";   // 직접 빈공간 출력해도 됨
	
	using namespace std;
	cout << "\a\n"; // audio 출력

	int x;
	cin >> x;
	cout << "Your input is " << x << endl;
	return 0;
}
```
### function<br>
```c++
#include <iostream>

using namespace std;

// 다른 함수 내에서 함수 호출가능
// 그러나 함수 내에서 새로운 함수 선언은 x (class 내 class는 가능)

int addTwoNumbers(int num_a, int num_b) // 함수 이름 짓기, 가급적 구체적(동사+ start with kapital_명사 등)
{
	int sum = num_a + num_b; // 함수 자료형 맞춰주기
	// 초기화 안해서 우선 쓰레기값
	return sum;
}

int newadd(int new_a, int new_b)
{
	return new_a + new_b;
}


// 리턴할게 없으면 함수 앞에 void
void printThree(void) // 빈괄호도 가능
{
	cout << "3" << endl;

	return; // 선택사항 (리턴값 없을시)

	cout << "3!!" << endl; // return 만나면 끝나서 출력x 
}

int main()
{
	cout << addTwoNumbers(1, 2) << endl;
		  // initialization
	int sum = newadd(1, 2);
	printThree();

	return 0;
}
```
### 지역 범위<br>
```c++
#include <iostream>

using namespace std;

void doSomething(int x)
{
	x = 123;
	cout << x << endl; 

}

int main()
{
	int x = 0;
	cout << x << endl;
	doSomething(x);
	cout << x << endl;
	{
		int x = 1;// 괄호 안에 또다른 괄호에서 선언된 변수는 별개의 메모리!!
			  // 지역변수는 영역을 벗어나면 사용할 수 없음. 지역변수가 차지하고 있던 메모리는 그 지역변수가 영역을 벗어날때 '스택' 메모리로 반납!!
	    //  x =1; 은 변수선언이 아니어서 메모리 동일!!

	        cout << x << endl;

	}

	return 0;
}
```

### operator
: literal, operand, unary, binary, ternary
