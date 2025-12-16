# 🧬 Sunucu Performans Optimizasyonu - Genetik Algoritma Projesi

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Jupyter](https://img.shields.io/badge/Notebook-Colab-orange)
![License](https://img.shields.io/badge/License-MIT-green)

Bu proje, **Yapay Zeka** dersi vize ödevi kapsamında geliştirilmiştir. Genetik Algoritma (GA) kullanılarak, belirli kısıtlar altında bir sunucunun CPU ve RAM kaynaklarını optimize etmeyi ve maksimum performans skoruna ulaşmayı hedefler.

---

## 👨‍💻 Öğrenci Bilgileri

* **Adı Soyadı:** [Adın Soyadın]
* **Okul Numarası:** [Numaran]
* **Ders:** Yapay Zeka Sistemleri
* **Proje Konusu:** Genetik Algoritma ile Optimizasyon

---

## 📌 Proje Tanımı ve Senaryo

Bir yazılım şirketi, sunucu performansını maksimize etmek için en uygun donanım konfigürasyonunu (CPU çekirdek sayısı ve RAM miktarı) aramaktadır. Ancak bu donanımların fiziksel ve maliyet kısıtları bulunmaktadır.

Bu projede, evrimsel hesaplama yöntemlerinden biri olan **Genetik Algoritma** kullanılarak bu optimizasyon problemi çözülmüştür.

### 🧮 Matematiksel Model

**Amaç Fonksiyonu (Maximize):**
$$y = 5x_1 + 7x_2 - 0.1x_1^2 - 0.2x_2^2$$

**Değişkenler:**
* **$x_1$ (CPU):** 2 ile 12 çekirdek arasında.
* **$x_2$ (RAM):** 4 GB ile 64 GB arasında.

**Kısıtlar (Ceza Fonksiyonları):**
1.  **Donanım Sınırı:** $x_1 \times x_2 \le 512$
2.  **Minimum Gereksinim:** $x_1 \ge 4$

---

## 📂 Dosya Düzeni

Proje deposu aşağıdaki dosya yapısına sahiptir:

```text
📁 Proje_Dizini/
│
├── 📄 Sunucu_Performans_Optimizasyonu.ipynb  # Projenin kaynak kodları ve açıklamaları (Main Notebook)
├── 📄 README.md                              # Proje dokümantasyonu ve kurulum rehberi
└── 📊 results/                               # (Opsiyonel) Çıktı grafikleri ve görseller
