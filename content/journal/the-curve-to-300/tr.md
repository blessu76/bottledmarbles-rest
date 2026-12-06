---
title: 300. bölüme kadar zorluk eğrisi
summary: İlk 150 düzeni koruduk, sonraki 150 düzeni en kısa çözümün hamle sayısına göre ayarladık.
copy_review: iris 2026-11-27
date: 2026-12-06
time: 13:22
---
Listeyi 300 bölüme çıkarırken 1–150 arasındaki düzenleri koruduk. Sonraki 150 bölüm için her düzene bir hamle hedefi koyduk. Renk arttıkça takip edilecek şeyler de artıyor. En kısa çözümün hamle sayısı, aynı sayıda renk kullanan düzenleri de karşılaştırmamızı sağlıyor.

Bir aday düzeni ayarlamak için farklı şişelerdeki iki misketin yerini değiştirip çözücüyü yeniden çalıştırıyoruz. Yeni düzen hedefe en az eskisi kadar yakınsa değişikliği koruyoruz. İkinci yarı sekiz renkle başlıyor, ardından renk sayısı dokuza ve ona çıkıyor.

Ortalamaları onar bölümlük gruplar hâlinde inceliyoruz. En kısa çözümler 151–160. bölümlerde ortalama 26,3, 291–300. bölümlerde ise 35,7 hamle sürüyor. Bölümler tek tek farklılık gösterse de gruplara bakınca genel artış görülebiliyor.
