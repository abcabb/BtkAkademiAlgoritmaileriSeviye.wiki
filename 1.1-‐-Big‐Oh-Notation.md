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

Örnek 
![image](https://github.com/user-attachments/assets/949d6796-2a72-437d-997c-ac605a4730bf)

n^2, O(n) fonksiyonunu aşacağı için n^2 O(n) ile "Sınırlandırılamaz". Yani n^2 ifadesi O(n) olamaz.
![image](https://github.com/user-attachments/assets/d022e04a-fc6f-49b6-830f-fac5c3ba6f6e)

![image](https://github.com/user-attachments/assets/b24dddc6-4d2b-4f64-8368-497f14deb7a5)
Bu örnek de tabii ki basit ve doğru

Dolayısıyla şu çıkarımda bulunabiliriz 

![image](https://github.com/user-attachments/assets/b23f50d9-978c-487f-8931-449be2d0fb86)

### Örnek 
![image](https://github.com/user-attachments/assets/bba43efe-597d-4ac9-a1a1-afe3df4b91cf)

![image](https://github.com/user-attachments/assets/a56728a5-f829-4a6c-9968-b049124ff436)

n! fonksiyonu, n^n fonksiyonun altında kaldığı için, O(n^n), n! olabilir.

KANITI 

![image](https://github.com/user-attachments/assets/f4216c49-472c-4cec-89b9-caa15c8836c1)

![image](https://github.com/user-attachments/assets/6ac05581-d1de-4301-82e6-186edb86ad4d)

En iyi durum sabit zamanlı durumken en kötü durum faktöriyel diyebiliriz 

![image](https://github.com/user-attachments/assets/02659bfd-b8c1-4d4d-b54a-eea654ab70a3)
Sabit zaman, girdi boyutu ne kadar büyürse büyüsün hep sabit.
![image](https://github.com/user-attachments/assets/557f9046-c423-494f-bc68-f17a4281f08e)

### Teta Notasyonu (Average Case)

![image](https://github.com/user-attachments/assets/bc272486-e1e8-4cb6-88c8-55bd13589816)

### Omega Notasyonu (Best Case)

![image](https://github.com/user-attachments/assets/456c3503-51f2-4488-bfb8-a27437073d62)

Asimptotik Analiz Örnek

![image](https://github.com/user-attachments/assets/ba9e7e97-2b3c-4f42-adc8-f7ed8b6d22c8)

Bir örnek daha 

![image](https://github.com/user-attachments/assets/948f694d-7f38-4770-ab7c-8f30cf96e5ac)

Burada Big(O)'nun O(log(n)) olmasının sebebi, i sayısının her seferinde k'dan büyük veya eşit oluncaya kadar kendini ikiye katlaması. En sonunda 2^k tipinde bir ifade büyük veya eşit olur ve buradan da döngünün log2(n) kere döndüğünü görürüz. Buradan da Big(O), O(log(n)) olur.

![image](https://github.com/user-attachments/assets/be27ee3b-2149-4ddc-b61f-3f2c0d107fa1)

while döngüsünden normal şartlarda 'n' tane işlem tekrarı gelecekti çünkü i=1'den başlayıp n'e küçük eşit olana kadar gidiyordu.

Ancak i'nin tekil artmadığını görünce döngünün kaç kez döndüğünü bir daha hesaplamak zorunda kaldık. i, her seferinde 2 kat artıyor bu da i=2^k dememize yaradı ve işlemleri yapınca log içeren bir ifade bulduk ve döngünün içerisindeki ifadelerle birlikte while ifadesinin bir kere fazla olmakla beraber log2(n) kere döndüğünü gördük. En kapsayıcı ifade log2(n) olduğu için Big(O) Notasyonu O(log(n)) oldu.

Buradan da tekrardan, iki katlı veya bölümlü giden döngü sayıları gördük mü oradan logaritmik bir ifade çıkacağını hatırlamış olduk
 
![image](https://github.com/user-attachments/assets/90fdebd3-0a0f-4f62-a3bb-ded374dcb94d)

