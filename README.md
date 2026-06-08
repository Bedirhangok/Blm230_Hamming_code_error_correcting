# Hamming ECC Simülatörü

Bu proje, veriler bellekte saklanırken veya iletilirken oluşabilecek tek bitlik hataları tespit edip düzeltebilen **Hamming Code (Error-Correcting Code)** algoritmasının etkileşimli ve web tabanlı bir simülatörüdür. BLM230 Bilgisayar Mimarisi dersi kapsamında geliştirilmiştir.

## 🚀 Özellikler

* **Dinamik Kodlama:** Girilen veriye uygun sayıda parite bitini (2<sup>r</sup> &ge; m + r + 1 formülü ile) otomatik olarak hesaplar ve veri bitlerinin arasına yerleştirir.
* **Sanal Bellek:** Kodlanan Hamming kelimelerini, orijinal halleri ve adresleriyle birlikte sanal bir bellek tablosunda saklar.
* **Hata Enjeksiyonu:** Kullanıcının bellek tablosundaki herhangi bir bite tıklayarak manuel olarak "bit dönmesi" (bit flip) hatası oluşturmasına olanak tanır.
* **Sendrom Analizi ve Otomatik Düzeltme:** XOR mantık kapısı kurallarını kullanarak sendrom bitlerini hesaplar, hatanın pozisyonunu tespit eder ve hatalı biti tersine çevirerek veriyi kurtarır.
* **Çoklu Hata Tespiti:** Sistem, kapasitesini aşan çoklu bit hatalarını tespit ettiğinde kullanıcıyı uyarır.

## 🛠️ Kullanılan Teknolojiler

Proje herhangi bir dış kütüphane veya framework (dependency) içermez. Tamamen temel web teknolojileri kullanılarak geliştirilmiştir:
* **HTML5** * **CSS3** (Kullanıcı dostu, aydınlık ve sade arayüz tasarımı)
* **JavaScript (Vanilla)** (Hamming algoritmasının hesaplanması ve DOM manipülasyonu)

## 💻 Kurulum ve Kullanım

Proje herhangi bir sunucu veya kurulum adımı gerektirmez. 

1. Bu depoyu yerel bilgisayarınıza klonlayın veya `.zip` olarak indirin.
2. Klasör içindeki `.html` uzantılı dosyayı çift tıklayarak favori web tarayıcınızda (Chrome, Firefox, Edge vb.) açın.
3. Arayüz üzerinden bit uzunluğunu seçin, rastgele veri üretin ve simülasyonu başlatın!

## 👨‍💻 Geliştirici

* **Bedirhan Gök** * **Öğrenci No:** 23360859046
* **Ders:** BLM230 - Bilgisayar Mimarisi

---
*Not: Bu proje akademik eğitim amaçlı olarak, bilgisayar mimarilerindeki hata tespit ve düzeltme donanımlarının yazılımsal olarak görselleştirilmesi için tasarlanmıştır.*
