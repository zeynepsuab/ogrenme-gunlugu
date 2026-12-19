## C++ Veri Tipleri

## Nerede karşılaştım?

C++ ile Porgramlamaya Gİriş dersinde kullanıcıdan alınan sayı,harf ve mantıksal değerleri bellekte saklamak gerektiğinde karşılaştım.

## Ne Öğrendim?

Tam sayılar için "int", ondalıklı sayılar için "double" ve "float" , tek bir karakter için "char" ve doğru/yanlış değerleri için "bool" veri tipinin kullanıldığını; "sizeof()" opetatörü ile bu tiplerin bellekte kaç byte yer kapladığını öğrendim.

## Örnek

```cpp

#include <iostream>
using namespace std;

int main()
{
	string isim = "zeynep su";
	
	int DogumYili = 2008;
	float sayisalNotOrtalamasi = 2.564;
	double pi = 3.1415922678;
	bool sinifiGectiMi = false;

	cout << "merhaba sayin" << isim << endl;
	cout << "dogum yili:" << DogumYili << endl;
	cout << "sinifi gectiniz mi:" << sinifiGectiMi << endl;



	return 0;

}
```
[Ders Kodları- Github](https://github.com/sinanilyas/cpp/tree/master/Windows/02%20veri%20tipleri) 
