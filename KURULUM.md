# Gazi BESYO Teşkilatı — Kurulum

Klasördeki dosyalar: `index.html` (uygulama), `manifest.webmanifest` + `sw.js` + `icons/` (telefona yükleme), `firestore.rules` (sunucu güvenlik kuralları).

## 1. Firebase projesi (ücretsiz, ~5 dk)
1. https://console.firebase.google.com → **Proje ekle** → ad: `gazi-besyo` → Google Analytics kapalı → Oluştur.
2. Sol menü **Authentication** → Başlayın → **Sign-in method** → **E-posta/Şifre** → Etkinleştir → Kaydet.
3. Sol menü **Firestore Database** → Veritabanı oluştur → konum **eur3 (Europe)** → **Üretim modu**.
4. Firestore'da **Kurallar** sekmesi → içini sil, `firestore.rules` dosyasının tamamını yapıştır → **Yayınla**.
5. Dişli simgesi → **Proje ayarları** → aşağıda **Uygulamalarınız** → web simgesi `</>` → takma ad yaz → Kaydet.
6. Çıkan `firebaseConfig = { ... }` bloğunu kopyala. Ya bana gönder, ya da `index.html` içinde
   `const FIREBASE_CONFIG = null;` satırındaki `null` yerine `{ ... }` kısmını yapıştır.

## 2. Yayınlama (HTTPS adres gerekli)
- En kolayı: https://app.netlify.com/drop → bu klasörü sürükle bırak. Çıkan adres uygulamanın adresi.
- Alternatif: Firebase Hosting (aynı proje).

## 3. Telefona yükleme
- Android (Chrome): adresi aç → uygulama içindeki **Yükle** tuşu ya da menü → *Uygulamayı yükle*.
- iPhone (Safari): adresi aç → Paylaş → **Ana Ekrana Ekle**.

## 4. İlk açılış
- İlk açan kişi **başkan hesabını** oluşturur (sadece bir kez).
- Başkan: Yönetim → Hesaplar → Yeni hesap → görev (Başkan / Bölüm başkanı / Sınıf başkanı), bölüm ve sınıf seçer; kullanıcı adı ve şifreyi kişiye iletir.
- Kurallar güncellendiyse `firestore.rules` dosyasını Firebase → Firestore → Kurallar kısmına yeniden yapıştırıp Yayınla.
- Yerel moddaki verileri taşımak için: eski cihazda Yönetim → Ayarlar → Yedeği kopyala, yeni sistemde Yedeği yükle.

## Bilinmesi gerekenler
- Kimse kendi şifresini uygulamadan değiştiremez, sadece çıkış yapabilir. Şifresini unutan için hesabı Pasif yapıp yeni kullanıcı adıyla hesap aç.
- Bildirimler uygulama açıkken (ya da arka planda açık kalmışken) gelir. Uygulama tamamen kapalıyken telefon bildirimi için ek sunucu kurulumu (Cloud Functions, ücretli plan) gerekir.
