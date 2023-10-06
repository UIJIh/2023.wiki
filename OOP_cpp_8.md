# ✏️인프런 홍정모의 따라하며 배우는 C++
[+ reference](https://ansohxxn.github.io/cpp/chapter7-3/)
***

## Class & Object
```c++
#include <iostream>
#include <string>
#include <vector>

using namespace std;

//void print(const string& name, const string& address,
//	const int& age, const double& height, const double& weight)
//{
//	cout << name << " " << address << " " << age << " " << height << " "
//		<< weight << endl;
//}
//
//int main()
//{
//	print("Rachel", "Seoul", 2, 30, 10);  
//	return 0;
//}

class Friend
{
public:
	string m_name;     // 근본
	string m_address;
	int _age;           // 권장
	double _height;
	double weight_;

	void print()
	{
		cout << m_name << " " << m_address << " " << _age << " " << _height << " "
			<< weight_ << endl;
	}
};

int main()
{
	vector<Friend> my_friends;
	my_friends.resize(2);  // 0으로 채워짐

	for (auto& ele : my_friends)
		ele.print();
}
```
***

## Encapsualation - Access Function

```c++
#include <iostream>

using namespace std;

class Date
{
	int m_month;
	int m_day;
	int m_year ;
public:
    void setDate(const int& month_input, const int& day_input, const int& year_input)
	{
		m_month = month_input;
		m_day = day_input;
		m_year = year_input;
	}

    const int & getMonth()
    {
        return m_month;
    }

    const int & getDay()
    {
        return m_day;
    }

    const int & getYear()
    {
        return m_year;
    }
        // 같은 class니까 안에서는 접근가능
	void copyFrom(const Date& original) // copy members
	{
		m_month = original.m_month;  
		m_day = original.m_day;
		m_year = original.m_year;
	}
};

int main()
{
	Date today;     // today 객체
    Date tomorrow;  // tomorrow 객체 (메모리 주소도 다름)

    today.setDate( 8, 4, 2025 );
    tomorrow.copyFrom(today);
    // tommorow.setDate(today.getMonth(), today.getDay(). today.getYear())

	return 0;
}
```
***

## Constructors

```cpp
#include <iostream>

using namespace std;

class Fraction
{
private:  
	int m_numerator; 
	int m_denominator; 

public:
	Fraction(const int & num_in, const int & den_in = 5)  // 생성자, default 가능 -> 둘다면 기본생성자로 ()빼고 main에서 호출
	{
		m_numerator = num_in;  
		m_denominator = den_in;
        cout << "Fraction() constructors, frac" << endl;
	}

	void print()
	{
		cout << m_numerator << " / " << m_denominator << endl;
	}
};
int main()
{
	Fraction frac; // 에러!!! 파라미터 넣어줘야
	
	return 0;
}
```

### 기본 생성자
```cpp
#include <iostream>

using namespace std;

class Fraction
{
private:
	int m_numerator;
	int m_denominator;

public:

	//Fraction()   // 기본 생성자 (알아서 생성됨)
	//{}

	//Fraction(const int& num_in, const int& den_in = 5)  
	//{
	//	m_numerator = num_in;
	//	m_denominator = den_in;
	//	cout << "Fraction() constructors, frac" << endl;
	//}

	void print()
	{
		cout << m_numerator << " / " << m_denominator << endl;
	}
};
int main()
{
	Fraction frac; // 기본 생성자 호출  
	frac.print();

	return 0;
}
```

***

## 위임 생성자

```cpp
class Student
{
private:
    int m_id;
    string m_name;

public:
    Student(const string& name_in)
        : Student(0, name_in)   // 위임 생성자 
    {}

    Student(const int & id_in, const string& name_in)
        : m_id(id_in), m_name(name_in)
    {}
};
```

### 초기화 함수 만들어주기
```cpp
class Student
{
private:
    int m_id;
    string m_name;

public:
    Student(const string& name_in)  
        // : Student(0, name_in)
    {
        init(0, name_in);  
    }

    Student(const int & id_in, const string& name_in)
        // : m_id(id_in), m_name(name_in)
    {
        init(id_in, name_in);
    }

    void init((const int & id_in, const string& name_in))
    {
        m_id = id_in;
        m_name = name_in;
    }
};
```
***

## Destructor

### 동적할당
- 직접 해제하는 것에 확신없으면 , **vector** 쓰기 (알아서 해제되고 더 빠름!!)

```cpp
#include <iostream>

using namespace std;

class IntArray
{
private:
	int *m_arr = nullptr;
	int m_length = 0;
	
public:
	IntArray(const int& length_in)
	{
		m_length = length_in;
		m_arr = new int[m_length];  // new 동적할당은 delete

		cout << "constructor" << endl;
	}

    ~IntArray()
    {
        if(m_arr != nullptr) 
                delete [] m_arr;  // 해제 (nullptr 지울때 문제생길수도)
    }

	int getLength() {return m_length;}
	
};

int main()
{
	while (true) 
	{
		IntArray my_int_arr(10000);
	}

	return 0;
}
```
***

## this 포인터 & Chaining Member Functions 연쇄 호출


