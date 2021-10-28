**Условният оператор** проверява **дали дадено условие е изпълнено и спрямо този резултат изпълнява зададено следствие**. Той има две основни конструкции(форми): **кратка и пълна.**

## Кратка форма на if
Синтаксис:
```c++
if (<булев_израз>)
{
	// ...
	// блок от операции, които ще бъдат изпълнени
	// ...
}
```

Семантика: Проверява се резултатът от <булев_израз>, ако върнатата стойност е true тогава се изпълнява блокът от операции, ако върнатият резултат е false блокът се пропуска, т.е. няма да се изпълни нищо. 

```c++
#include <iostream>

int main()
{
	const int ALLOW_AGE = 18;
	int age = 16;
	
	if (age < ALLOW_AGE) 
		std::cout << "Drink denied" << std::endl;

	return 0;
}
```

## Пълна форма на if
Синтаксис:
```c++
if (<булев_израз>)
{
	// ...
	// блок от операции, които ще бъдат изпълнени
	// ...
}
else
{
	// ...
	// блок от операции, които ще бъдат изпълнени 
}
```

Семантика: Проверява се резултатът от <булев_израз>, ако върнатата стойност е true тогава се изпълнява първият блок от операции, ако върнатият резултат е false - вторият блок. 

```c++
#include<iostream>

int main()
{
	const int ALLOW_AGE = 18;
	int age = 16;
	
	if (age < ALLOW_AGE)
	{ 
		std::cout << "Drink denied" << std::endl;
	}	
	else
	{
		std::cout << "Drink permitted" << std::endl;
	} 

	return 0;
}
```
### **!!!NB**

```c++
#include<iostream>

int main()
{
	const int ALLOW_AGE = 18;
	int age = 16;
	
	if (age < ALLOW_AGE)
	{ 
		std::cout << "Drink denied" << std::endl;
	}	
	return 0;
}
```

### Вложена форма(Nested form)
```c++
#include<iostream>

int main()
{
	int number = 15;
	
	if (number % 3 == 0)
	{
		if (!(number % 5))
			std::cout << "Divided by 3 and 5" << std::endl;
		else
			std::cout << "Divided by 3 but not by 5" << std::endl;
	}
	
	return 0;
}
```
### Други форми - if-else-if
Синтаксис и семантика:
```c++
if ( <булев_израз> ) 
{
	// ...
  	// Ако <булев_израз> е оценен с true, ще се изпълни този блок с операции
  	// ...
}
else if ( <друг_булев_израз> ) 
{
  	// ...
  	// Ако <друг_булев_израз> е оценен с true И <булев_израз> е оценен с false, 
  	// тогава ще се изпълни този блок с операции
  	// ...
}
else // тази клауза не е задължителна
{
  	// ...
  	// ще се изпълни този блок, ако <булев_израз> И <друг_булев_израз> са оценени с false
  	// ...
}
```

```c++
#include<iostream>

int main()
{
	int a = 19;
	if (a % 2 == 0)
	{
	    std::cout << "divided by 2" << std::endl;
	}
	else if (a % 3 == 0)
	{
		std::cout << "divided by 3" << std::endl;
	}
	else
	{
	      std::cout << "Not divided by 2 and 3" << std::endl;
	}

	return 0;
}
```