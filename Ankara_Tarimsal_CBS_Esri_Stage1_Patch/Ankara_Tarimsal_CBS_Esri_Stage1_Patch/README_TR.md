# Ankara Tarımsal CBS – Esri Entegrasyonu İlk Düzeltme Paketi

Bu paket yalnızca iki güncel dil dosyasını içerir:

- `en/index.html`
- `tr/index.html`

## Uygulanan değişiklikler

1. Esri Leaflet CDN sürümü 3.0.10'dan 3.0.19'a yükseltildi.
2. `maptiler-integration.js` yinelenen yüklemesi kaldırıldı. Bu dosyada üst düzey `let`/`const` tanımları bulunduğundan ikinci yükleme `Identifier has already been declared` hatası oluşturuyordu.
3. Leaflet'in yerel attribution kontrolünü gizleyen CSS kaldırıldı ve `attributionControl: true` açıkça belirtildi.
4. Her altlıkta yanlış/eksik olabilecek sabit HGM–ABB–OpenStreetMap satırı kaldırıldı. Atıf, etkin harita katmanlarının kendi sağlayıcı bilgisinden oluşturulacak.
5. Esri World Imagery, World Boundaries and Places, World Topographic Map ve World Light Gray Base katmanları uygun önbellekli ArcGIS MapServer servisleri için `L.esri.tiledMapLayer()` üzerinden tanımlandı. Esri Leaflet servis `copyrightText` bilgisini harita attribution alanına otomatik ekleyebilir.
6. İngilizce menüde `esri_sat` seçeneği bulunmasına rağmen `BASEMAPS` içinde karşılığı yoktu. İngilizce sürüme eksik katman tanımı eklendi.
7. Türkçe ve İngilizce sürümlerde HGM katman adı `Genel_Ortofoto` olarak korunmuştur.

## Uygulama

1. Yerel proje klasörünün yedeğini alın.
2. ZIP içindeki `en` ve `tr` klasörlerini `C:\Users\umit.algan\Desktop\tarimsalcbs` klasörüne çıkarın.
3. Mevcut `en/index.html` ve `tr/index.html` dosyalarının üzerine yazın.
4. Henüz IIS'e yüklemeyin. Önce yerel veya test IIS ortamında aşağıdaki kontrolleri yapın.

Bu paket `root/index.html`, proxy dosyaları, API kimlik bilgileri veya başka ortak dosyaları değiştirmez.

## Yapılan statik testler

- EN ve TR: inline JavaScript sözdizimi kontrolü başarılı.
- EN ve TR: klasördeki JavaScript dosyalarının Node.js sözdizimi kontrolü başarılı.
- EN ve TR: CSS parse kontrolünde hata yok.
- EN ve TR: 159 DOM ID bulundu; yinelenen ID yok.
- EN ve TR: 7 harici script referansında yinelenen kaynak yok.
- EN ve TR: 12 yerel `src`/`href` referansının tamamı mevcut.
- EN ve TR: tüm basemap menü anahtarlarının `BASEMAPS` tanımı mevcut.
- EN ve TR: DOM ID kümeleri ve harici script referans kümeleri eşit.

## Henüz yapılmayan testler

- Canlı tarayıcıda harita katmanlarının görsel testi.
- Her ArcGIS MapServer için gerçek zamanlı tile/metadata isteği testi.
- HGM WMS GetMap testi.
- Mobil, tablet ve masaüstü tarayıcı testi.
- Yavaş ağ, 403/429/5xx ve servis kesintisi testi.
- IIS üzerinde gerçek çalışma testi.

Statik kontroller başarılı olması, bu testlerin de başarılı olduğu anlamına gelmez.
