# 🧬 Wisconsin Breast Cancer Veri Seti ile Kümeleme Uygulaması

Bu proje, makine öğrenmesi ve veri madenciliği teknikleri kullanılarak, meme kanseri teşhisi üzerine geliştirilmiş bir **denetimsiz öğrenme (unsupervised learning)** uygulamasıdır. 

Çalışmanın temel amacı, etiketli verileri (kötü/iyi huylu) gizleyerek, algoritmaların sadece tümör özelliklerine bakarak doğru kümeleri kendi başlarına bulup bulamayacağını analiz etmektir.

## 📊 Veri Seti Hakkında
Projelerimizde kullanılan **Wisconsin Breast Cancer Dataset**, her bir hücre çekirdeği için hesaplanmış 30 farklı sayısal özellik (yarıçap, doku, çevre, alan, pürüzsüzlük vb.) içermektedir.
* **Sınıflar:** Malignant (Kötü Huylu) ve Benign (İyi Huylu)
* *Not:* Modelin denetimsiz öğrenme başarısını ölçmek için sınıf etiketleri eğitim aşamasında veri setinden çıkarılmış, sadece test/değerlendirme aşamasında karşılaştırma için kullanılmıştır.

## 🚀 Proje Adımları ve Kullanılan Yöntemler

### 1. Veri Hazırlığı ve Ön İşleme
* Veri setindeki hedef değişken (sınıf etiketleri) modelden ayrıldı.
* Farklı ölçeklerdeki 30 sayısal özellik, algoritmaların (özellikle uzaklık temelli algoritmaların) doğru çalışabilmesi için standartlaştırıldı/normalize edildi.

### 2. Kümeleme (Clustering) Algoritmaları
* **K-Means:** Veri setini önceden belirlenmiş "k" adet kümeye ayırmak için kullanıldı.
* **DBSCAN:** Yoğunluk temelli bir yaklaşım izlenerek, aykırı değerlere (outlier) karşı daha dirençli kümeler oluşturuldu.

### 3. Optimum Küme Sayısının Belirlenmesi
K-Means algoritması için en uygun küme sayısını (k) bulmak adına şu metrikler kullanıldı:
* **Elbow Yöntemi (Dirsek Metodu):** WCSS (Within-Cluster Sum of Square) değerlerinin grafiğe dökülmesi.
* **Silhouette Skoru:** Kümeler arası mesafenin ve kümeler içi benzerliğin ölçülmesi.

### 4. Model Değerlendirmesi
* Oluşturulan küme etiketleri, orijinal veri setindeki gerçek teşhis sınıfları (Malignant/Benign) ile karşılaştırılarak algoritmaların kanserli hücreleri ne kadar doğru gruplayabildiği analiz edildi.

### 5. Veri Görselleştirme
* Özelliklerin istatistiksel dağılımı grafikleri.
* Çok boyutlu verinin temel bileşenlerine (PCA vb.) indirgenerek, kümeleme sonuçlarının **2D Scatter Plot** (Dağılım Grafiği) üzerinde görselleştirilmesi.

## 📁 Proje Dosyaları
* `nb_odev1.ipynb`: Veri ön işleme, model kurulumu, analiz ve tüm Python kodlarını içeren interaktif çalışma dosyası.
* `Rapor.pdf`: Yöntemlerin teorik açıklamaları ve sonuçların detaylı değerlendirmelerini içeren proje raporu.