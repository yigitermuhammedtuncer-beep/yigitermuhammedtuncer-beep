# GitHub ana sayfa (Overview) kurulumu

Overview sayfasını değiştiren şey, kullanıcı adınla AYNI isimli özel repo ve içindeki README.md.

## 1. Repoyu aç
1. github.com → sağ üst **+** → **New repository**
2. Repository name: `yigitermuhammedtuncer-beep` (tam olarak kullanıcı adın). GitHub "special repository" uyarısı gösterir, doğru yerdesin.
3. **Public** seç. "Add a README file" kutusunu İŞARETLEME.
4. **Create repository**

## 2. README ve animasyonu yükle
1. Açılan sayfada **uploading an existing file** linkine tıkla.
2. `README.md` ve `terminal.svg` dosyalarını sürükle (ikisi de bu klasörde / zip'te).
3. Aşağıda **Commit changes**.
4. Profil sayfanı aç: üstte terminal animasyonu açılır, altında projeler.

## 3. Yılan (contribution snake) — opsiyonel
1. Repoda **Add file → Create new file**.
2. Dosya adı kutusuna aynen yaz: `.github/workflows/snake.yml` (eğik çizgileri yazınca klasörler kendiliğinden oluşur).
3. `snake.yml` dosyasının içeriğini kopyalayıp yapıştır → **Commit changes**.
4. **Actions** sekmesi → "generate snake" → yeşil tik bekle (1–2 dk). Sonra her gün 03:00 UTC'de kendini yeniler.
5. Kırmızı çarpı çıkarsa: Settings → Actions → General → Workflow permissions → **Read and write permissions** → Save, sonra Actions'ta **Re-run jobs**.

Not: Katkı grafiğin seyrekse yılan az şey yer. Grafiği dolduran şey düzenli commit; bunu yeni projelerle büyüteceğiz. Yılanı istemezsen README'deki "Contributions" bölümünü silmen yeterli.

## 4. Pinler
Profil sayfasında **Customize your pins** → `yigitermuhammedtuncer-beep.github.io` ve `Matlab-ML-Project-Logistics-Parcel-Singulation` repolarını seç.
