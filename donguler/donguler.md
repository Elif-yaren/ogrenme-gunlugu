# C++'ta Döngüler

## Nerede karşılaştım?
Sakarya Üniversitesi Bilgisayar Mühendisliği kapsamında C++ ile tekrarlayan işlemleri yazarken karşılaştım.

## Ne öğrendim?
`for` döngüsü tekrar sayısı belliyken, `while` koşul sağlandıkça, `do-while` ise koşul yanlış olsa bile en az bir kez çalışır.

## Örnek
```cpp
#include <iostream>

int main() {
    int toplam = 0;
    for (int i = 1; i <= 5; i++) {
        toplam += i;
    }
    std::cout << toplam << std::endl;
    return 0;
}
```

## Kaynak
[cppreference - for loop](https://en.cppreference.com/w/cpp/language/for)
