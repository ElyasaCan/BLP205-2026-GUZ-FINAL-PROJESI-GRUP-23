# BLP 205 - Veri Yapıları Final Projesi Görev Dağılımı

**Proje Adı:** Doğuş Üniversitesi Kampüs Kütüphanesi ve Öğrenci Hizmetleri Otomasyonu  
**Ders:** BLP 205 - Veri Yapıları  
**Programlama Dili:** C++ (C++11 ve üzeri)  
**Grup Yapısı:** 3 Kişilik Proje Grubu  

---

## 1. Grup Üyeleri ve Sorumluluk Tablosu

| No | Ad-Soyad | Öğrenci Numarası | Ana Sorumluluk / Modül | Yazılan Dosyalar ve Fonksiyonlar | Test Edilen Bölümler | Ortak Çalışmalar |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Elyasa Can Yaşa** | **202407012080** | **Modül 1:** Bağlı Listeler ve Dosya İşlemleri (Çift Yönlü Doğrusal Bağlı Liste, Tek Yönlü Dairesel Bağlı Liste, Dosya Okuma/Yazma) | **Dosya:** `modul1.cpp` (veya `modul1.h`)<br>**Yapılar:** `KitapNode`, `DuyuruNode`, `Modul1Sistem`<br>**Fonksiyonlar:** `kitapBasaEkle`, `kitapSonaEkle`, `kitapArayaEkleOncesine`, `kitapSilById`, `kitaplariBastanSonaListele`, `kitaplariSondanBasaListele`, `katalogIstatistikAnalizi`, `duyuruEkle`, `duyurulariTamTurYazdir`, `kataloguDosyayaYaz`, `kataloguDosyadanOkuVeGoster`, `modul1BellekTemizle`, `modul1MenuCalistir` | Boş kitap listesi kontrolleri; başa, sona ve hedef ID öncesine ekleme; ilk, orta ve son düğüm silme; ileri (`next`) ve geri (`prev`) listeleme; istatistik ve sayfa eşiği analizi; dairesel duyuru listesinde tek tam tur gezinme; `ofstream`/`ifstream` ile dosya yazma-okuma ve dinamik bellek temizliği (`delete`). | Ana menü (`main.cpp`) entegrasyonu, Modül 3 için kitap listesinin diziye aktarımı ve genel test kontrolleri. |
| **2** | *[2. Ekip Arkadaşının Adı-Soyadı]* | *[Öğrenci No]* | **Modül 2:** Bağlı Liste Tabanlı Yığın (Stack) ve Kuyruk (Queue) | *[Yazılan dosya ve fonksiyon isimleri]* | *[Boş yığın/kuyruk, Push/Pop/Peek, Enqueue/Dequeue/FIFO testleri]* | *[Ana menü entegrasyonu ve ortak testler]* |
| **3** | *[3. Ekip Arkadaşının Adı-Soyadı]* | *[Öğrenci No]* | **Modül 3 / Modül 4:** Sıralama-Arama Algoritmaları ve/veya Graf İşlemleri | *[Yazılan dosya ve fonksiyon isimleri]* | *[Bubble, Insertion, Quick Sort, Binary Search ve/veya Graf testleri]* | *[Ana menü entegrasyonu, README ve sunum hazırlığı]* |

---

## 2. Modül Bazlı Detaylı Görev Açıklamaları

### Modül 1 - Elyasa Can Yaşa (202407012080)
* **Çift Yönlü Doğrusal Bağlı Liste (Kitap Kataloğu):** Kitap ID, kitap adı, yazar adı ve sayfa sayısı bilgilerini tutan düğüm yapısı tasarlandı. Başa, sona ve hedef ID öncesine ekleme ile ID'ye göre (baş, orta, son düğüm durumlarını kapsayan) silme fonksiyonları geliştirildi.
* **İleri/Geri Gezinme ve Katalog Analizi:** `next` işaretçisi ile baştan sona, `prev` işaretçisi ile sondan başa listeleme yapıldı. Toplam kitap/sayfa sayısı, ortalama sayfa sayısı, en az/en çok sayfalı kitap ve sayfa eşiği filtreleme algoritmaları kodlandı.
* **Tek Yönlü Dairesel Bağlı Liste (Duyuru Panosu):** Duyuru ekleme ve başlangıç düğümüne geri dönene kadar sonsuz döngüye girmeden 1 tam tur listeleme işlemi gerçekleştirildi.
* **Dosya İşlemleri ve Bellek Yönetimi:** Katalog verilerinin `|` ayıracı ile metin dosyasına yazılması (`ofstream`) ve dosyadan satır satır okunup ayrıştırılması (`ifstream`) sağlandı. Çıkışta tüm `new` ile ayrılan düğümlerin `delete` ile serbest bırakılması sağlandı.

### Modül 2 - [2. Ekip Arkadaşının Adı-Soyadı]
* *[Geliştirilen modülün kısa özeti buraya eklenecektir.]*

### Modül 3 / 4 - [3. Ekip Arkadaşının Adı-Soyadı]
* *[Geliştirilen modülün kısa özeti buraya eklenecektir.]*