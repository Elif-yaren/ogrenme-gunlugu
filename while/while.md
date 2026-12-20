# C++'ta while Döngüsü

## Nerede karşılaştım?
C++ öğrenirken aynı işlemi birkaç kez yapmam gerektiğinde while döngüsünü öğrendim.

## Ne öğrendim?
while döngüsü, belirli bir koşul doğru olduğu sürece çalışır. Koşul yanlış olduğunda döngü biter. Her tekrarda değişkeni güncellemek gerekir.

## Örnek
```cpp
#include <iostream>

int main() {
    int i = 1;
    int toplam = 0;
    while (i <= 5) {
        toplam += i;
        i++;
    }
    std::cout << toplam << std::endl;
    return 0;
}
```

## Kaynak
[cppreference - while loop](https://en.cppreference.com/w/cpp/language/while)
