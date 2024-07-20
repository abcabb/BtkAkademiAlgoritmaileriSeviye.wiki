Big-Oh Notation temelde, Algoritmaların hangisinin en verimli olduğu noktasında bir karşılaştırma yapmamıza yarar. Big(O) Notation ile Time ve Space Complexity karşılaştırılıp hesaplanabilir.


Bir süre sonra, g(n) fonksiyonu f(n) fonksiyonun üst sınırı haline gelir. Yani g(n) o  zaman Algoritmanın en kötü sonuncu verdiği andır. Yani bu sonuç Time veya Space Complexity açısından da olabilir.

![image](https://github.com/user-attachments/assets/fb29cb97-4e97-4d0d-abba-7a307920b4f1)

Hocanın verdiği Fonksiyonların Gösterimi:
![image](https://github.com/user-attachments/assets/d59ad3fa-f956-4462-99b9-864b9cd325f2)

Big-Oh 'da Çalışma Zamanı Analizi donanımlardan bağımsız ve girdiler sonsuza yakın olarak düşünülerek yapılır. 

Big-Oh 'da dikkat edilmesi gereken girdinin büyüdüğünde Çalışma Süresinin artmasının dikkate alınması gerekir. Ve bu analiz gerçekleşirken daha küçük değerleri dikkate almayınız. 

Yani yürütme zamanı analizi yapıldığında n^3, 5n, 3 gibi ifadelerden en büyük olanı yani n^3 dikkate alınarak O(n^3) olarak ifade edilir.

### Çalışma Zamanı Analizi

![image](https://github.com/user-attachments/assets/84ba92df-3e0d-4470-8b18-f6fb800fcd7e)


![image](https://github.com/user-attachments/assets/48026f58-4154-4404-b488-38e09937fa06)

Algoritmalar, analiz edilirken En Kötü Durum(Worst Case) bakılır. Bu Big(O) ile ifade edilir.

En İyi Durum(Best Case) bakılabilir. Omega ile ifade edilir.

Ortalama Durum(Avarage Case) bakılabilir. Teta ile ifade edilir.

![image](https://github.com/user-attachments/assets/a2f64f8c-30cf-4312-95db-fd793f32b898)

Big(O) Notasyonu'nu gösterirken genellikle en kötü duruma bakılır. Bunun için fonksiyon içerisindeki Katsayıları ve Sabit sayıları görmezden gelerek Big(O) Notasyonunu bulabiliriz.

## Big(O) Notation Kuralları

![image](https://github.com/user-attachments/assets/611558b8-edeb-4607-93a1-c0a8c90d854a)
Yani bu fonksiyonların büyümesinde baskın olan faktörün 'n' olduğunu söyleyebiliriz.

![image](https://github.com/user-attachments/assets/6e6622b7-48a9-4f21-a93c-e6f9ca4bed1a)

Böylece 1'in logaritmik fonksiyondan ; logaritmik fonksiyonun da doğrusal fonksiyondan daha küçük olduğunu öğrendik. Yani büyüdükçe verim düşer. Bu hem Space hem Time için olabilir.