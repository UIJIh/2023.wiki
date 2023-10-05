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