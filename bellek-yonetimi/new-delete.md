# C++ ile Dinamik Dizi: new[] ve delete[]

## Nerede karşılaştım?
Programlamaya Giriş dersindeki kendi string sınıfımızı (Metin) yazma ödevinde karşılaştım. Karakter sayısını başta bilmediğim için `char*` ile dinamik dizi açarken hem boyut hem de belleği silme kısmında hata aldım.

## Ne öğrendim?
`new char[uzunluk + 1]` kullanırken sonundaki `'\0'` karakteri için fazladan 1 yer ayırmak gerektiğini öğrendim, yoksa `strcpy` sınırı taşıyor. Bir de dizi olarak ayrılan belleği `delete veri;` ile değil `delete[] veri;` ile silmek lazımmış. Tekli `delete` yazınca dizi tam temizlenmiyor ve tanımsız davranış (hata) çıkabiliyor. Kısaca köşeli parantezle açılan her şey köşeli parantezle kapanmalı.

## Örnek
```cpp
#include <iostream>
#include <cstring>
using namespace std;

int main() {
    const char* metin = "Sakarya";
    int uzunluk = (int)strlen(metin);

    // '\0' icin +1 yer ayiriyoruz
    char* kopya = new char[uzunluk + 1];
    strcpy(kopya, metin);

    cout << kopya << endl;

    // Dizi oldugu icin delete[] kullanilmali
    delete[] kopya;
    return 0;
}
```

## Kaynak
[cppreference - delete expression](https://en.cppreference.com/w/cpp/language/delete)
