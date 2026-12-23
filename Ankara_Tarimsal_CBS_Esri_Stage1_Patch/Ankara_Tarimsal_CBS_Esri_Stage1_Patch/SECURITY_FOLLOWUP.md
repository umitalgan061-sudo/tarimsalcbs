# Güvenlik Takibi – İlk Paket Dışında Bırakılan Konular

Bu dosyalar çalışır uygulama proxy'leri olduğu için kimlik bilgisi yönetimi tamamlanmadan değiştirilmemiştir.

## Sentinel Hub / Copernicus

Yüklenen RAR içindeki şu üç dosyada OAuth `CLIENT_ID` ve `CLIENT_SECRET` kaynak koda sabit yazılmıştır:

- `sentinelhub-proxy.ashx`
- `en/sentinelhub-proxy.ashx`
- `tr/sentinelhub-proxy.ashx`

Üç yerel kopya birbirinin aynısıdır. Bunlar istemci HTML'i içinde bulunmasa da kaynak kod deposunda/ZIP arşivinde yer almamalıdır.

GitHub `main` dalındaki kök `sentinelhub-proxy.ashx` sürümü şu sunucu ortam değişkenlerini okuyacak biçimde düzenlenmiştir:

- `TARIMSAL_SENTINEL_CLIENT_ID`
- `TARIMSAL_SENTINEL_CLIENT_SECRET`

İzlenecek güvenli yol:

1. IIS uygulama havuzunda bu iki değeri sunucu tarafında tanımlayın.
2. Proxy kodunu ortam değişkenlerinden okuyacak sürüme taşıyın.
3. Üç kopyanın hangi dizinlerde gerçekten kullanıldığını doğrulayın; mümkünse tek ortak sunucu uç noktasına indirin.
4. Uygulama havuzunu yeniden başlatın.
5. EN ve TR proxy uç noktalarını kimlik bilgisi göstermeyen testlerle doğrulayın.
6. Bu arşiv güvenilmeyen kişilere gönderildiyse veya public depoya çıktıysa mevcut OAuth secret'ını yenileyin.

Gerçek secret değerlerini HTML, JavaScript, README, commit, e-posta veya test çıktısına yazmayın.

## HGM WMS anahtarı

HGM WMS anahtarı HTML içinde `apikey` parametresi olarak bulunuyor; bu nedenle tarayıcıdan görülebilir. Bu anahtar gerçek bir gizli saklama mekanizması olarak kabul edilmemelidir.

HGM tarafında alan adı/IP kısıtlaması, kullanım kotası ve anahtar yenileme seçeneklerini doğrulayın. Bu ilk pakette anahtar değiştirilmedi; çalışan HGM bağlantısını kırmamak için mevcut konfigürasyon korundu.

## Canlıya alma

Bu paket yalnızca `en/index.html` ve `tr/index.html` dosyalarını değiştirir. Proxy ve IIS yapılandırması değişikliği içermez. Canlıya almadan önce test IIS ortamında harita ve atıf kontrolleri yapılmalıdır.
