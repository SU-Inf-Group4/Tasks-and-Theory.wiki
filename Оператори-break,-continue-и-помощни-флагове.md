### Оператор break (break statement)
Да предположим, че в редица от числа търсим числото 7. Например редицата:
​	
	1 29 3 5 7 11 56 96 4

Започваме да сравняваме последователно числата от редицата с нашето число-7. Както забелязваме, числото 7 се намира в средата на редицата. Е, намерихме го! Нужно ли е след като сме намерили 7 да продължаваме да търсим? - Не. Как се прекратява търсенето. В програмирането използваме оператора break. Вече го видяхме при оператора **switch**. Тук обаче, **break** се използва, когато искаме **принудително** да приключим цикъл. 

```c++
#include <iostream>
using namespace std;

int main()
{

	int currentNumber = 0;
	int sizeOfNumbers = 0;

	cin >> sizeOfNumbers;
	for (int i = 0; i < sizeOfNumbers; i++)
	{
		cin >> currentNumber;
		if (currentNumber == 7)
		{
			cout << "You're lucky! " << endl;
			break;
		}
	}

	return 0;
}
```


### Помощни флагове (flags)
Освен **break**, можем да използваме помощни флагове(flags) от тип **bool**. Такива променливи служат да маркират промяната на някакво условие, като сменят стойността си от 0 на 1 и обратното. 

```c++
#include <iostream>
using namespace std;

int main()
{

	int currentNumber = 0;
	int sizeOfNumbers = 0;
	bool isCurrentNumber7 = false; // свалили сме флага

	cin >> sizeOfNumbers;

	for (int i = 0; i < sizeOfNumbers && !isCurrentNumber7; i++)
	{
		cin >> currentNumber;
		if (currentNumber == 7)
		{
			cout << "You're lucky! " << endl;
			isCurrentNumber7 = true; // вдигаме флага, така ще прекратим цикъла
		}
	}

	if (isCurrentNumber7 == false) // уведомяваме потребителя, че не сме намерили 7
		cout << "Sorry! :( " << endl;

	return 0;
}
```

### Оператор continue (continue statement)
Докато операторът **break** предлага удобен и лесен начин за **прекратяване на целия цикъл**, то операторът **continue** предлага удобен начин за **прекратяване на текущата итерация**, т.е. прескача се частта от тялото на цикъла, която се намира след оператора continue. 
Пример: В редица от 10 числа искаме да преброим броя на числата, които са нечетни

```c++
#include <iostream>
using namespace std;

int main()
{

	int currentNumber = 0;
	int counter = 0;
	
	for (int i = 0; i < 10; i++)
	{
		cin >> currentNumber;
		if (currentNumber % 2 == 0)
			continue;
		counter++;
	}
	
	cout << "Odd numbers are: " << counter << endl;
	
	return 0;
}
```