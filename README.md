> **Arşiv: bu ilk prototipin yerine Hatırla geliştirildi** → [github.com/sudekazan/hatirla](https://github.com/sudekazan/hatirla)

# 🧠 Demans & Alzheimer Erken Teşhis ve Bilişsel Takip Sistemi

> **Bitirme Projesi (Graduation Project)**  
> **Geliştirici:** Sude Kazan  
> **Repository:** [sudekazan/demans_on_teshis](https://github.com/sudekazan/demans_on_teshis.git)

---

## Neden bırakıldı?

Bu prototip, bitirme projesinin araştırma tasarımına uymadığı için bırakıldı:

- **Okuma ve rakam gerektiriyordu.** Stroop ve sayı dizisi testleri okuma ya da rakam bilgisine dayanır. Hatırla'da görevlerin okuma bilmeyen katılımcılarca da yapılabilmesi hedeflendi.
- **Üçüncü taraf yapay zekâ kullanıyordu.** Öneriler için test özetleri Google Gemini'ye gönderiliyordu. Hatırla'da verinin üçüncü taraflara gitmemesi ve Türkiye'deki bir sunucuda kalması istendi.
- **Katılımcıya performansı hakkında uyarı gösterecek şekilde tasarlanmıştı.** Hatırla'da katılımcı sonuç görmez. Ölçümler, yorum ve tanı etiketi olmadan doktora ya da araştırmacıya sunulur.

Bu gereksinimler hem görevleri hem sunucu mimarisini değiştirdiği için prototipi dönüştürmek yerine Hatırla baştan geliştirildi.

---

## 🎯 Projenin Amacı ve Kapsamı

Bu projenin temel amacı; Demans ve Alzheimer riski taşıyan bireylerin bilişsel becerilerini (hafıza, dikkat, tepki süresi) düzenli dijital testler ve mini oyunlar aracılığıyla ölçmek, zaman içindeki performans düşüş trendlerini (**cognitive decline rate**) yapay zeka ile erken aşamada tespit etmek, kişiselleştirilmiş egzersizler ve risk takibi sunmaktır.

---

## ⭐ Projenin Özgün Yanları

1. **Trend Odaklı Anomali Tespiti:** Anlık tek bir test skoru yerine zaman serisi analizi (*time-series analysis*) ile bireyin kendi geçmiş performansına kıyasla bilişsel düşüş trendini yapay zeka (ML) ile tespit eder.
2. **Kişiselleştirilmiş ve Adaptif Egzersiz:** Bireyin anlık başarımına ve yorgunluğuna göre zorluk seviyesini otomatik ayarlayan algoritmik yapı.
3. **KVKK / Veri Gizliliği Uyumu:** Yüz fotoğrafı veya biyometrik veri kullanmak yerine, anonimleştirilmiş UUID takibi ve nesne hatırlama testleri kullanmayı hedefler.
4. **Birey İçi Değişkenlik (IIV) Metriği:** Tepki sürelerinin standart sapmasını ölçerek nörolojik tutarsızlıkları ve erken evre dikkat dağınıklığını analiz eder.
5. **Yapay Zeka + LLM Öneri Motoru:** Anomali tespit modeli çıktısını Google Gemini API ile işleyerek kullanıcıya özel, motive edici ve anlaşılır sağlık tavsiyeleri sunar.

---

## 🛠️ Teknoloji Mimarisi

```
demans_on_teshis/
├── mobile/          # Flutter Cross-Platform Proje İskeleti (uygulama kodu, mobile/lib, repoda yok)
├── backend/         # Node.js / Express.js REST API & MongoDB (Anonim Veri & Skor Takibi)
├── ai_service/      # Python (FastAPI / Scikit-Learn / XGBoost & Gemini API Entegrasyonu)
└── docs/            # Sistem Mimarisi, Şemalar ve Dokümantasyon
```

> **Not:** Mobil uygulamanın Dart kodu (`mobile/lib`) bu repoda yok. Kök `.gitignore` dosyasındaki `lib/` kuralı bu klasörü dışarıda bıraktığı için kod hiç commit edilmedi. Aşağıdaki mobil özellikler bu yüzden repodan doğrulanamaz.

- **Mobil Uygulama:** Flutter (Dart) — Yüksek kontrastlı erişilebilir UI, `Stopwatch` ile tepki süresi ölçümü, `fl_chart` performans grafikleri.
- **Backend Servisi:** Node.js, Express.js, MongoDB — Anonim skor takibi, kullanıcı oturum yönetimi, güvenli veri senkronizasyonu.
- **Yapay Zeka Servisi:** Python (FastAPI, Scikit-Learn, XGBoost, Pandas) — Zaman serisi trend ve anomali tespiti + Google Gemini API ile kişiselleştirilmiş öneri üretimi.

---

## 🧪 Bilişsel Test Metodolojileri

1. **Stroop Testi:** Dikkat, seçici odaklanma ve ketleme (inhibition) yeteneğini ölçer.
2. **Görsel Hafıza (Visual Memory):** Desen ve nesne hatırlama becerilerini test eder.
3. **Sayı Dizisi (Digit Span Test):** Çalışma belleği (working memory) ve kısa süreli hafıza kapasitesini ölçer.

---

## 📊 Hedefler

Bunlar prototipin başındaki hedeflerdir. Repoda bunlara ulaşıldığını gösteren bir ölçüm yoktur.

- **Mini oyunlar:** Tepki süresini ölçen bilişsel oyunlar.
- **Trend analizi:** Performans düşüşlerinin zaman serisi üzerinden algılanması.
- **Görsel anlaşılırlık:** Haftalık/aylık gelişimin çizgi grafikleriyle gösterilmesi.
- **Veri gizliliği:** Anonimleştirilmiş veri kaydı.

---

## 🚀 Kurulum ve Çalıştırma

### Mobil (Flutter)
`mobile/lib` repoda olmadığı için mobil uygulama bu repodan çalıştırılamaz.

### Backend (Node.js)
```bash
cd backend
npm install
npm run dev
```

### Yapay Zeka Servisi (Python)
```bash
cd ai_service
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python main.py
```

---

## 📄 Lisans
Bu proje bitirme çalışması kapsamında geliştirilmiştir. Tüm hakları saklıdır.
