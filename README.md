# Store Sales Analysis

## Proje Amacı
Bu proje, bir mağazadaki müşteri, ürün ve satış verilerini kullanarak **veri analizi ve görselleştirme** yapmayı amaçlamaktadır. 
SQLite veritabanından veriler alınmış, Pandas ile analiz edilmiş ve Matplotlib / Seaborn ile görselleştirilmiştir.

---

## Kullanılan Veriler
Projede üç ana tablo kullanılmıştır:

1. **Customers** – Müşteri bilgileri  
   - CustomerName: Müşteri adı  
   - City: Müşteri şehri

2. **Products** – Ürün bilgileri  
   - ProductName: Ürün adı  
   - Price: Ürün fiyatı

3. **Sales** – Satış bilgileri  
   - SaleID: Satış ID  
   - CustomerName: Müşteri adı  
   - ProductName: Ürün adı  
   - Quantity: Alınan ürün adedi  
   - TotalAmount: Toplam tutar  
   - SaleDate: Satış tarihi  

---

## Yapılan Analizler

### 1. Müşteri Bazlı Analizler
- Kaç farklı satış yaptıkları (purchase count)  
- Toplam harcama  
- En çok tercih edilen ürünler  

### 2. Ürün Bazlı Analizler
- Sipariş bazlı en çok satılan ürünler  
- Adet bazlı en çok satılan ürünler  
- Ürün başına toplam gelir  

### 3. Zaman Bazlı Analizler
- Günlük toplam satış geliri  
- Aylık satış trendleri  

### 4. Çapraz Analizler
- Ülke × ürün bazında toplam satış miktarı (heatmap)  
- Müşteri × ürün bazında toplam gelir (pivot tablo)  

---

## Görselleştirmeler
Örnek grafikler:

**1. En çok alışveriş yapan müşteriler (Bar Chart)**  
![Top Customers](images/top_customers.png)

**2. En çok satılan ürünler (Bar Chart)**  
![Top Products](images/top_products.png)

**3. Ülke bazlı satış dağılımı (Pie Chart)**  
![Sales by Country](images/sales_by_country.png)

**4. Zaman içindeki toplam gelir (Line Chart)**  
![Revenue Over Time](images/revenue_over_time.png)

**4. Zaman içindeki toplam gelir (Boş günleri 0 sayarsak) (Line Chart)**  
![Revenue Over Time](images/revenue_over_time2.png)


**6 Ülke × ürün satış dağılımı (Heatmap)**  
![Country x Product Heatmap](images/country_product_heatmap.png)

---

## Kullanım
1. SQLite veritabanı `store.db` dosyasını projeye ekleyin.  
2. `analysis.ipynb` Jupyter Notebook dosyasını açın.  
3. Kodları çalıştırarak tüm analizleri ve görselleştirmeleri görüntüleyin.  

---

## Gereksinimler
- Python 3.x  
- Pandas  
- Matplotlib  
- Seaborn  
- SQLite3  

