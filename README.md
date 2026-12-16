# Merhaba, ben Mert Ali 👋

İstanbul Topkapı Üniversitesi'nde Yazılım Mühendisliği 4. sınıf öğrencisiyim (mezuniyet: Haziran 2027).
React ve TypeScript ile arayüz, Node.js ile backend geliştiriyorum. Projelerimi test, CI ve canlı yayın
adımlarıyla bitirmeye önem veriyorum. Makine öğrenmesi tarafında da çalışıyorum; bitirme projem
fotoğraflardan yol hasarı tespiti.

🎯 **2027 için frontend / full-stack staj arıyorum.**

---

## Öne çıkan projeler

### 🎮 [Canlı Quiz](https://github.com/Mertokzlky/canli-quiz) · [canlı demo](https://canli-quiz.vercel.app)
Gerçek zamanlı, çok oyunculu quiz platformu. Oyuncular telefonlarından 6 haneli PIN ile katılır.
- Ücretsiz sunucuda **500 oyunculu yük testi** yaptım. Bulduğum darboğazı toplu gönderimle çözdüm;
  en kötü cevap onay süresi 2,7 sn'den **0,97 sn'ye** indi.
- Zamanlama ve puanlama sunucuda yapılıyor. Doğru cevap, açıklanana kadar istemciye hiç gönderilmiyor.
- Paylaşılan kod, backend ve frontend için testler; CI her push'ta hepsini çalıştırıyor.

`React` `TypeScript` `Socket.io` `Express` `PostgreSQL` `Prisma` `Vitest`

### 💸 [Harcama Paneli](https://github.com/Mertokzlky/harcama-paneli) · [canlı demo](https://harcama-paneli-cg6f.vercel.app)
Kişisel bütçe ve harcama takip paneli: kategori grafikleri, aylık bütçe limitleri, CSV içe/dışa aktarma.
- Kullanıcı verisi Firestore güvenlik kurallarıyla sunucu tarafında korunuyor; kurallar emülatörde test ediliyor.
- CSV içe aktarmada daha önce kaydedilmiş satırları yakalayan kopya tespiti.
- Playwright ile uçtan uca testler CI'da çalışıyor.

`React 19` `TypeScript` `Firebase` `Recharts` `Tailwind CSS` `Playwright`

### ☕ [Kafe Keyif](https://github.com/Mertokzlky/cafe-keyif) · [canlı demo](https://cafe-keyif.onrender.com)
Menü, sepet ve sipariş yönetimi yapan full-stack kafe uygulaması.
- Sipariş fiyatı istemciden değil, sunucudaki veritabanından hesaplanıyor.
- bcrypt ile şifre hash'leme, parametreli SQL sorguları, süreli token ile korunan yönetici uçları.
- Jest + Supertest testleri GitHub Actions'ta çalışıyor.

`Node.js` `Express` `SQLite` `Bootstrap` `Jest`

### 🦴 [Ortopedik Anomali Tespit](https://github.com/Mertokzlky/ortopedik-anomali-tespit) · [canlı demo](https://ortopedik-anomali-tespit.streamlit.app)
Omurga ölçümlerinden 2 sınıflı ve 3 sınıflı tahmin yapan karar destek sistemi.
- Random Forest, SVM ve KNN karşılaştırması, 5 katlı çapraz doğrulama.
- Permutation Importance ile hangi ölçümün tahmini ne kadar etkilediğini gösteren açıklanabilirlik grafiği.
- CSV ile toplu tahmin; pytest testleri CI'da.

`Python` `scikit-learn` `Streamlit` `pytest`

### 🎭 [DevEmotion: duygu tanıma](https://github.com/Mertokzlky/devemotion-model-deneyleri) (5 kişilik ekip projesi, bireysel katkım)
ResNeXt-50 ve VGG19 ile transfer learning deneyleri; en iyi model %69,1 test doğruluğu.

`PyTorch` `Transfer Learning` `Jupyter`

### 🚧 Bitirme projesi: Yol hasarı tespit ve bakım önceliklendirme (devam ediyor)
Vatandaşın yüklediği fotoğraflardan çukur ve çatlakları tespit edip haritaya işleyen, bakım önceliğini
sıralayan karar destek platformu.
- RDD2022 verisiyle YOLOv8 baseline; ülke bazlı veri sızıntısı analizi ve sızıntısız veri ayrımı.
- Planlanan: FastAPI + PostgreSQL/PostGIS backend, React + Leaflet harita paneli.

---

## Teknolojiler

| Alan | Kullandıklarım |
|---|---|
| Frontend | React, TypeScript, JavaScript, Tailwind CSS, Vite, Bootstrap |
| Backend | Node.js, Express, Socket.io, REST API, Zod |
| Veritabanı | PostgreSQL, Prisma, SQLite, Firebase (Auth, Firestore) |
| Test ve DevOps | Vitest, Jest, Supertest, Playwright, pytest, GitHub Actions, Vercel, Render |
| ML | Python, scikit-learn, PyTorch, Ultralytics YOLO, Streamlit |
| Mobil | Flutter, Dart |

## İletişim

[LinkedIn](https://www.linkedin.com/in/mert-ali-k%C4%B1z%C4%B1lkaya-327152447) · mertkzlky4@gmail.com
