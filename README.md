# 🎁 İşÇek — Çekiliş Uygulaması

Katılımcı listenizi oluşturun, çekilişi başlatın ve kazananları animasyonlu bir çekiliş ekranında belirleyin.

**Canlı uygulama:** https://erenoden.github.io/iscek/  
**GitHub deposu:** https://github.com/erenoden/iscek

## ✨ Özellikler

- 👥 Katılımcıları toplu metin olarak listeye ekleme
- 🧹 Katılımcı listesini temizleme ve isimleri tek tek çıkarma
- 🔁 Tekrarlanan isimleri liste yükleme sırasında ayıklama
- 🎲 Sıradaki talihliyi tek tek belirleme
- ⚡ Birden fazla talihliyi otomatik sırayla belirleme
- 🏆 Birinci, ikinci ve üçüncü talihlileri ayrı ayrı gösterme
- 🔐 Rastgele indeks seçiminde tarayıcının `crypto.getRandomValues()` API'sini kullanma
- 🔊 Açılıp kapatılabilen ses efektleri
- 🎉 Konfeti animasyonu ve çekiliş görsel efektleri
- 📋 Çekiliş sonuçlarını panoya kopyalama
- 🔄 Çekilişi sıfırlayarak yeniden başlatma
- 📱 Mobil uyumlu arayüz ve PWA desteği

## 🚀 Kullanım

1. Uygulamayı açın.
2. Katılımcı isimlerini metin alanına, her satıra bir isim gelecek şekilde yapıştırın.
3. **Listeyi Uygula** seçeneğiyle katılımcıları yükleyin.
4. Tek bir talihli belirlemek için sıradaki çekiliş düğmesini, tüm talihlileri sırayla belirlemek için otomatik çekiliş düğmesini kullanın.
5. Sonuçları ekranda görüntüleyin ve panoya kopyalayın.

Uygulama örnek bir katılımcı listesiyle de denenebilir.

## 🔐 Rastgele seçim hakkında

Kazanan belirlenirken rastgele indeks üretimi için tarayıcının Web Crypto API'sindeki `crypto.getRandomValues()` fonksiyonu kullanılır.

Bu teknik, sıradan `Math.random()` kullanımına kıyasla kriptografik rastgelelik kaynağı sağlar. Bununla birlikte uygulama tek başına bağımsız denetim, noter gözetimi veya hukuki geçerlilik belgesi sunmaz. Resmî ya da yüksek önem taşıyan çekilişlerde ilgili mevzuat ve doğrulama gereklilikleri ayrıca değerlendirilmelidir.

## 💾 Veri saklama

Mevcut sürümde katılımcı listesi ve çekiliş sonuçları kalıcı bir veritabanına kaydedilmez. Sayfa yenilendiğinde uygulama başlangıç durumuna döner. Sonuçları kaybetmemek için çekiliş tamamlandığında panoya kopyalayın.

## 🛠️ Teknik altyapı

- HTML5
- CSS3
- Vanilla JavaScript
- Web Crypto API (`crypto.getRandomValues`)
- Canvas tabanlı kar ve konfeti animasyonları
- Web Audio API ile ses efektleri
- PWA manifest ve Service Worker

## 📱 Mobil kullanım

Uygulama masaüstü ve mobil tarayıcılarda kullanılabilecek duyarlı bir arayüze sahiptir. Destekleyen tarayıcılarda ana ekrana eklenebilir.

## 🔒 Gizlilik

Mevcut sürümde katılımcı listesi bir sunucuya gönderilmez ve kalıcı bir bulut veritabanına kaydedilmez. Katılımcı isimlerini kullanırken gerekli izinleri ve kişisel verilerin korunmasına ilişkin yükümlülükleri gözetin.

## 📄 Lisans

Bu depoda belirtilen lisans koşulları geçerlidir. Lisans dosyasını inceleyin.

Bu proje kişisel kullanım için geliştirilmiştir.
