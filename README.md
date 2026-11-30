# Reychi Legal — GitHub Pages

Reychi Discord Bot için statik yasal belge sitesi. Harici derleme, Node.js veya paket kurulumu gerektirmez.

## Dosya yapısı

```text
reychi-legal/
├── index.html
├── terms.html
├── privacy.html
├── README.md
└── assets/
    ├── favicon.svg
    └── style.css
```

## GitHub'a yükleme

1. GitHub'da `reychi-legal` adında **Public** bir repository oluştur.
2. Bu klasördeki tüm dosya ve klasörleri repository'nin kök dizinine yükle. `assets` klasörünü de aynı adla yükle.
3. Repository → **Settings** → **Pages** bölümüne gir.
4. **Build and deployment** altında Source olarak **Deploy from a branch** seç.
5. Branch: `main`, Folder: `/(root)` seçip **Save** butonuna bas.
6. GitHub Pages dağıtımı tamamlandığında sayfaları açıp bağlantıları test et.

## Discord Developer Portal bağlantıları

Repository adı `reychi-legal`, GitHub kullanıcı adı `semihgungur` ise beklenen adresler:

- Ana sayfa: `https://semihgungur.github.io/reychi-legal/`
- Terms of Service URL: `https://semihgungur.github.io/reychi-legal/terms.html`
- Privacy Policy URL: `https://semihgungur.github.io/reychi-legal/privacy.html`

Kullanıcı adı veya depo adını değiştirirsen bağlantıları da buna göre güncelle.

## Yayına almadan önce önemli kontrol

Bu paket, Reychi'nin paylaşılan özellikleri esas alınarak hazırlanmış bir başlangıç metnidir; hukuki danışmanlık değildir. Özellikle **Gizlilik Politikası'nı botun gerçek koduyla karşılaştırmadan yayımlama**. Aşağıdakileri doğrula ve gerekiyorsa `privacy.html` dosyasını düzelt:

- Bot gerçekte hangi verileri kaydediyor? Örneğin kullanıcı/sunucu/kanal/mesaj kimlikleri, mesaj içeriği, moderasyon kayıtları, komut seçenekleri ve hata kayıtları.
- Veriler nerede ve hangi biçimde saklanıyor? Örneğin JSON dosyaları, veritabanı veya üçüncü taraf servisler.
- Her veri türü ne kadar süre saklanıyor? Sunucu sahibi verileri sıfırlayabiliyor veya sildirebiliyor mu?
- Gerçek bir destek sunucusu veya veri talepleri için çalışan bir iletişim kanalı var mı? Metindeki “resmî destek kanalları” ifadesi gerçek ve erişilebilir bir kanala karşılık gelmeli.
- Verileri işleyen barındırma veya diğer hizmet sağlayıcıları varsa metni buna göre güncelle.

Politikada yalnızca gerçekte uyguladığın veri işleme ve güvenlik uygulamalarını taahhüt et. Özellikle mesaj içeriği tarama, saklama ve silme davranışlarını kod üzerinden kontrol et.

## Güncelleme

Yasal belgeleri değiştirdiğinde ilgili HTML dosyasını düzenleyip GitHub'a yeniden yükle. Sayfadaki “Son güncelleme” tarihini de değiştir.
