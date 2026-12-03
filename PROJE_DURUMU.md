# EMON FAST — Proje Durumu

> Son güncelleme: 2026-12-03 (son commit: `62d8a6f`)
> Bu dosya projenin yaşayan özetidir. **Her commit/güncellemeyle birlikte güncellenir**
> (bkz. `CLAUDE.md`): "Son Değişiklikler" bölümüne satır eklenir, gerekirse diğer bölümler düzeltilir.

## Genel Bakış

**EMON FAST**, bir **satın alma acentesi / teklif yönetim paneli**dir. Müşteri taleplerini
alır, tedarikçilerden fiyat toplar (RFQ), kar marjı + kargo/nakliye ekleyerek satış fiyatı ve
teklif (PDF/mail) üretir; sipariş, kargo/fatura, tahsilat ve mail order ödemesine kadar süreci izler.

- **Mimari:** Tek dosyalık web uygulaması — `satin_alma_acentesi.html` (~1,6 MB, ~26.700 satır).
  HTML + CSS + vanilla JS hepsi tek dosyada.
- **Sunucu:** Hetzner Cloud · `fast.emon.com.tr` · Node süreci pm2 (`emonfast`) · PostgreSQL.
  80/443 yalnızca WireGuard VPN (10.0.0.0/24) üzerinden erişilebilir.
- **Backend:** Repoda değil; sunucudaki `server.js`. Değişiklikler `deploy.yml` içindeki
  "Patch backend" adımlarıyla CI'da enjekte edilir (SSH'ten elle yapıştırma kullanılmıyor).
- **Başlıca API'ler:** `/api/giris`, `/api/veri` (ana blob, full-replace + merge),
  `/api/kullanicilar`, `/api/gorevler`, `/api/adaylar`, `/api/mailorder`, `/api/tahsilat`, talep-no sequence,
  oto-talep durumu, AI proxy (Claude, `.env CLAUDE_API_KEY`), sistem-durum (disk/DB).
- **Yerel depolama:** `localStorage` önbellek + sunucu senkronu (kayıt bazlı merge, tombstone,
  Lamport damgası). Kota dolunca yerel kopya kapalı talepleri düşürerek küçülür.

## Roller

| Rol | Açıklama |
|-----|----------|
| `admin` 👑 | Tam yetki — fiyat onayı, ayarlar, kullanıcılar, entegrasyonlar, arşivleme/silme |
| `satıcı` 🧑‍💼 | Yalnız kendine atanmış talepler ve teklifleri (`talepGorunur`; sahipsiz talepler admin'de); kendi müşterileri; müşteri/tedarikçi değişiklikleri admin onayına gider |
| `operasyon` | Görev/operasyon takibi (2026-06) |
| `müşteri` | (sınırlı görünüm / portal talebi) |

İzin/Vekil: tatildeki satıcının işleri vekile devredilebilir.

## Başlıca Modüller

- **Talepler:** Elle, Excel yapıştırma/`.xlsx`, ya da **gelen maillerden otomatik** (Outlook taraması,
  AI ile ürün çıkarma, FW iç iletmeler, Excel ekleri, revizyon eşleştirme). Talep no `TLP-00001`
  biçiminde, sunucu-taraflı atomik sequence. Örnek ürün görselleri RFQ'ya eklenebilir.
- **RFQ / Tedarikçi teklifleri:** Tedarikçiye mail, yanıtı aynı zincirde okuma, AI fiyat çıkarımı,
  alternatif ürünler, "Stok Yok", son revize (indirim) isteme, bedava kargo eşiği, HP sarf iskontosu.
- **Satış fiyatlama & Fiyat onayı:** Müşteri hedef marjı, satır bazlı kargo, admin onayı + e-posta
  bildirimleri (`#talep=NO` derin link), **Away modu** (hedef marjın altı ve revizyonlar otomatik onaylanmaz).
- **Teklifler:** PDF/mail (müşteri döviz kuru tipi, ödeme şartı, teslim süresi), müşteri yanıtı
  taraması, otomatik hatırlatma (tur/kapsam; istemeyen müşteri kapatılabilir), revizyon.
- **Sipariş:** Tedarikçi sipariş modülü (tek/toplu, manuel/telefon), kargo & fatura, tamamlama maili.
- **Arşiv:** Tamamlanan/Karşılanamadı/Arşivlendi talepler; tamamlanmış talep yeniden açılabilir.
- **CRM:** Etkileşim, pipeline, müşteri/talep istatistikleri, yeni müşteri kazanımı (demo müşteriler hariç).
- **Görevler:** Ekip içi görev atama (ayrı `gorevler` tablosu).
- **🔥 Sıcak Satış:** Yeni müşteri adayı bulma/takip (ayrı `adaylar` tablosu, `/api/adaylar`). Kaynaklar: elle,
  sistemdeki ipuçları (kartsız talep, gelen mail, sessiz müşteri, teklif alıp sipariş vermeyen), AI web
  araştırması (Opus 5.5 + web_search). Admin atar (satıcıya e-posta), satıcı kendi adaylarını görür/ekler;
  görüşme geçmişi, sonraki temas rozeti, "Müşteriye Dönüştür" → müşteri formu dolu açılır.
  Satıcılara Ayarlar'dan açılır (varsayılan kapalı, CRM gibi).
- **Finans:** Mail Order (sanal KK ile tedarikçi ödemesi, onay akışı, kaşe) + **Tahsilat Takip Merkezi**.
- **Yönetim:** Sürüm bandı/otomatik yenileme (CalVer), hard reset, sunucu deposu kartı, tema.

## AI Satın Alma Akışı (uçtan uca)

1. **Gelen mail taraması → talep** (`otoTalepTara`): Outlook gelen kutusu (Graph) zaman pencereli +
   sayfalı okunur; periyodik çalışır. Claude (backend proxy, Haiku-first; PDF ayrıştırılamazsa Sonnet'e
   düşer — `_claudeAiCagirAkilli`) maili sınıflar: yeni talep / müşteri onayı / revizyon. Müşteri
   gönderen domainden eşleşir; kendi domainimiz asla müşteri sayılmaz, FW iç iletmelerde asıl talep
   sahibi gövdeden bulunur. Ürünler gövde + PDF + Excel eklerinden çıkarılır. Sonuç **taslak** olur,
   kullanıcı "Yeni Talep / Revizyon olarak al" ile onaylar. mailId tekilliği mükerrer talebi önler;
   AI yanıtı null ise mail işaretlenmez (sessiz yutulma düzeltmesi), tarama raporu görünür.
2. **Tedarikçi eşleştirme / RFQ** (`rfqEslesmeSkoruHesapla`, `rfqMailGonder`): Tedarikçi kartındaki
   ürün/marka metnine göre skor (kelime +2, marka +6) → öneri listesi; manuel ekleme, "Stok Yok",
   referans görseller. Talep no sunucuda kesinleştirildikten sonra RFQ maili gider (çakışma önlemi).
3. **Teklif ayrıştırma** (`maildenFiyatlariCikar`, `outlookTeklifleriKontrolEt`): Tedarikçi yanıtları
   yalnız ilgili talep no'lu mail zincirinden okunur (tam token eşleşmesi); yeni kişi kurumsal
   domainle tedarikçiye bağlanır. Claude birim fiyat + para birimi + alternatif ürün önerisi çıkarır
   (TR/EN sayı formatı kuralları, fiyat yoksa 0). Revize (indirim) yanıtları da içeri alınır.
4. **Fiyat karşılaştırma** (`teklifleriKarsilastir`): Fiyatlı teklif satırları ürün bazında yan yana;
   fiyatsız tedarikçi/satırlar katlanır, alternatifler ayrı satır. Seçilen maliyet → Satış Fiyatlama
   (müşteri hedef marjı, kargo, kur) → fiyat onayı → teklif PDF/mail (oto-talep zincirinde yanıt).
5. **Müşteri yanıtı** (`teklifYanitlariTara`): onay/revizyon mailleri taranır; onayla sipariş,
   tedarikçi siparişi, kargo/fatura ve tamamlama maili akışı devam eder.

## Yönetici Uzakta (Away) Modu

- Ayarlar'da `AYARLAR.awayMode` (global, sunucuda). Açıkken satıcının "onaya gönder"i admin
  beklemeden **otomatik onaylanır** (`🌙 Otomatik onay` notu, `otomatikOnay: true`, Lamport
  `fiyatOnaySira` damgası) ve admine bilgi maili gider (`otoOnayBildirimGonder`).
- **Marj kapısı:** Herhangi bir kalem müşteri hedef marjının altındaysa ya da marj hesaplanamıyorsa
  (fail-safe) otomatik onay **yapılmaz**, talep normal admin onayına düşer; satıcıya ve admin mailine
  sebep yazılır. Kapı, ekrandaki kırmızı marj uyarısıyla aynı koşuldan beslenir.
- Teklife dahil edilmeyen (hariç) kalemler marj kapısını tetiklemez.
- **Revizyon kapısı:** Fiyat onay talebi bir revizyonsa (müşteri revize istedi / revizyon uygulandı,
  teklif müşteriye daha önce gitti, ya da önceki onay/red sonrası yeniden gönderildi —
  `fiyatOnayRevizyonSebebi`) otomatik onay **yapılmaz**. `fiyatOnayTalep.revizyon` = sebep metni.
- **Revizyonlar sayfası (admin + satıcı):** Menüde ayrı "✏️ Revizyonlar" (mor rozet) + panelde "Revizyon Talepleri"
  kartı. Satıcı yalnız kendi taleplerini görür (`talepBenim`), Onayla/Reddet yerine "✏️ Fiyatla"; satıcı rozeti
  yalnız fiyatını hazırlaması gerekenleri sayar. Operasyon rolüne kapalı. İki grup (`revizyonListeleri`): onay bekleyen revizyonlar (Onayla/Reddet) ve "Revize istendi —
  satıcı fiyat hazırlıyor" (`fiyatRevizyonHazirlaniyor`, son `REVIZYON_TAKIP_GUN`=30 gün). Fiyat Onayları
  ve onun rozeti artık yalnız ilk tur onayları gösterir.
- **E-posta:** Revize istendiği anda ("Revize İstendi" butonu ya da mailden revizyon uygulama) admin'e
  "[Revizyon Talebi]" (`revizyonIstendiBildirimGonder`; işaretleyen admin ise gitmez); revizyonu sorumlu
  satıcıdan başkası işaretlediyse satıcıya "[Revizyon] … fiyatı hazırlayın" (`revizyonSaticiBildirimGonder`);
  satıcı yeni fiyatı gönderince "[Fiyat Revizyonu Onayı]".

## Talep Yeniden Açma / Kalem Seçme (2026-09-24, `a4f8859`)

- **Tamamlanmış talebi yeniden aç** (`tamamlandiGeriAl`): Arşivde "Tamamlandı" satırında ↩ butonu.
  Sevk kaydı (kargo, sipariş tarihi, fatura) silinmez, yalnız statü geri alınır; `t.yenidenAcildi`
  iz bırakır, onay ekranındaki sipariş-sonrası uyarı korunur. Müşterinin sonradan istediği ek
  kalemler için yeni tur açılır.
- **Teklife girecek kalem seçimi:** Satış tablosunda satır başına "teklife dahil" kutucuğu; seçim
  talebin üzerinde `t.satisKalemHaric` olarak tutulur (cihazlar arası senkron). Hariç kalem toplama,
  müşteri tablosu/PDF/onay çıktısına girmez, marj kapısını tetiklemez; satır ve fiyatı ekranda kalır.
- Aynı turda: kapalı (sevk edilmiş/arşivdeki) talebe gelen fiyat onayı artık çıkmaza girmiyor
  (`3c43818`, TLP-00237).

## Dış Servisler / CDN'ler

- Claude API — backend proxy üzerinden (Haiku-first maliyet optimizasyonu)
- `api.frankfurter.app` — döviz kurları
- `graph.microsoft.com` + `login.microsoftonline.com` — Outlook mail, OneDrive yedek, MS 365 SSO
  (tenant'ta kullanıcı onayı kapalı: yeni Graph izni = önce Azure'da admin consent)
- `kargo.aras.com.tr` / Yurtiçi takip
- SheetJS, jsPDF + autotable, JSZip — CDN (defer)

## Deploy & Operasyon

- `.github/workflows/deploy.yml` — `main`'e push'ta: `index.html` yedeği → HTML yükleme →
  backend patch adımları (veri-guard, build-guard, görevler, mailorder, tahsilat, talep görselleri,
  veri-delta, veri-etag, …) → rename + `pm2 restart` → nginx gzip.
- `.github/workflows/sertifika-kontrol.yml` — günlük SSL sertifika süresi kontrolü + alarm.
- `KURULUM-ACIL-DURUM.md` — acil durum / sıfırdan kurulum runbook'u.
- `tools/` — yedek doğrulama (`yedek-dogrula.sh`, cron), backend patch, regresyon testleri
  (`*-test.js`: senkron, delta, ETag, onay tüketimi, marj kapısı, hayalet satır, …).

## ⚠️ Bilinen Durumlar / Dikkat

- **`YENI_SENKRON_YOLU = false` (kill-switch, 2026-09-03):** Delta talep yazımı + ETag/304 kodu
  repoda ve backend'de var ama istemcide **kapalı**; tam gövde yolu kullanılıyor. Açmadan önce
  kimlikli yazım testi yapılmalı.
- Backend veri-guard küçülen tabloları reddeder; toplu silme/temizlik "kasten" bayraklarıyla ve
  partiler halinde yapılmalı.
- **Sunucu yazımı tek kuyruk:** `_veriPush` yalnız `_veriPushSirali` üzerinden çağrılmalı (tam gövde
  full-replace olduğundan paralel iki yazımda yavaş olan yenisini ezer; `tools/push-sira-test.js`).
- **Sıcak Satış / Görevler sunucuda rol filtresi YOK:** `/api/adaylar` tüm adayları her girişli kullanıcıya
  döner, "satıcı yalnız kendininkini görür" kuralı istemcide. Hassas veri konmamalı / gerekirse backend'e filtre.
- **Anthropic kredisi:** tüm AI (gelen mail taraması, fiyat okuma, Sıcak Satış) sunucudaki tek `CLAUDE_API_KEY` hesabından düşer. Kredi biterse tarama durur (mail kaybı yok); kredi yüklenince kesinti dönemindeki mailler için Ayarlar → "♻️ İşaretleri Temizle" + "Şimdi Tara". Otomatik yükleme (auto-reload) önerilir.
- **AI aday araması 1-3 dk sürer:** nginx `proxy_read_timeout 200s` (deploy.yml). Bir `location` bloğu kendi
  timeout'unu tanımlıyorsa o geçerli kalır → 504 görülürse oraya bakılmalı.
- macOS güncellemesi WireGuard tünelini düşürebilir (config kaybolmaz, yeniden içe aktar).

## Son Değişiklikler

Yeni kayıtlar en üste eklenir.

### 2026-12

- RFQ hitabı seçilen kişiye: RFQ maili ve hatırlatmada "Sayın …" artık firmanın ilk kişisi değil, mailin gittiği kişi(ler)in adı (`rfqHitap` → `rfqKisiAdiByMail`, tedarikçi satırında mail→ad; ek kişiler dahil). Birden çok kişi → adlar virgülle (en fazla 3), adı kayıtsız adres hitaba girmez, hiç ad yoksa "İlgili".
- RFQ hatırlatması yalnız ilk gönderimdeki kişilere (`62d8a6f`): RFQ gönderiminde `t.rfqAlicilar[firma]` (seçili mailler) ve `t.rfqUrunIdx[firma]` (sorulan kalem alt kümesi) talebe yazılır; `rfqTekrarGonder` bunları kullanır, hitap seçili kişinin adı. Kaydı olmayan eski RFQ'larda eski davranış (firmanın tüm adresleri). Manuel tedarikçilere de hatırlatma artık gidebilir.
- Onay beklerken düzenleyip tekrar gönderme (`8fb9db2`): satıcı 'bekliyor' durumundaki talepte "✏️ Düzenle ve Admine Tekrar Gönder" ile tabloyu açar, "📤 Değişiklikleri Admine Tekrar Gönder" ile `fiyatOnayTalep({guncelleme:true})` çağrılır. Düzenleme modu yalnız yerel (`_onayDuzenleAcik`); admin tekrar gönderilene kadar önceki gönderimi görür. `fiyatOnayTalep.gonderimNo/oncekiToplamStr/oncekiTarih` → admin kartı/bandı/maili "🔄 GÜNCELLENDİ · N. gönderim". Admin bu arada karar verdiyse gönderim yapılmaz.
- Teklif notu (`fd78006`): satış bölümünde "📝 Teklif notu" (çok satırlı, en fazla 600 karakter). `t.teklifNotu` olarak talepte saklanır; teklif mailinde ve hatırlatma mailinde ürün tablosunun altında "Notlar" kutusu, PDF'te koşullar tablosundaki "Notlar" satırı (en fazla 6 satır). Boşsa görünmez. İç kullanımdaki `t.not`'tan ayrıdır.
- Müşteri teklifinde alt toplamı gizleme seçeneği (`d419437`): satış bölümünde "🧮 Müşteri teklifinde alt toplamı göster" (varsayılan açık). Kapatılınca `t.altToplamGizle=true` → teklif maili, PDF (`_pdfCiz`) ve hatırlatma mailinde en alttaki TOPLAM satırı çıkmaz; satır toplamları kalır. Talep bazında saklanır.
- Talebe sonradan ürün satırı ekleme (`9bde537`): talep detayında "+ Ürün satırı ekle" (tedarikçi bir kaleme alternatif önerdiğinde veya yeni kalem gerektiğinde). Satır daima SONA eklenir (fiyat anahtarları `fiyat_<idx>` kaymasın); isteğe bağlı `alternatifIdx` → RFQ/satış tablosunda "↹ #n alternatifi" rozeti. Tek ürünlü talepte `birimFiyat` yedek maliyeti `fiyat_0`'a taşınır; yalnız son, sonradan eklenmiş, fiyatsız satır silinebilir; fiyat onayı varsa düşer.
- Firma adresi güncellendi: Yönetim Merkezi/Fatura = Sun Plaza Maslak, Depo/Lojistik = Perpa B Blok Kat:10 No:1764. Tek kaynak `EMON_ADRES_MERKEZ`/`EMON_ADRES_DEPO` + `firmaMerkezAdres()`; RFQ/teklif mail imzası, teklif PDF/HTML footer'ı iki adresi gösterir, tahsilat ve mail order yalnız merkezi. Ayarlar'da kalmış eski Perpa No:1691 adresi bayat sayılır.

### 2026-11
- Mailden gelen e-satın alma portalı davetleri otomatik **portal talebi** (`t.portalTalebi`) olarak açılır: AI `portalDavet` bayrağı + anahtar kelime yedeği (`portalDavetMi`); taslak kartında "🌐 Portal talebi" kutusu (değiştirilebilir)
- `4ec588e` İletilen (FW) portal davetleri algılanmıyordu (Aksa Oracle "Davet edildiniz… Teklif İsteği turu"): `mailGovdeKirp` FW'de alıntıyı keserek AI'ya yalnız iletenin imzasını gönderiyordu → artık iletmede alıntı korunur (4000 krk). AI prompt'u: e-satın alma portalı davetleri ürünsüz de olsa `talep` (müşteri = alıcı şirket, portal no → musteriNo, kapanış → STZ). `musteriBulByAd` Türkçe karakter katlaması + tek harf/"sanayii" atma ("San. A.S." ↔ "SANAYİİ A.Ş.")
- `9cd14c5` Gelen mail sahipliği: müşteri maili birden fazla satıcıya (To/CC) düşünce yalnız müşterinin sorumlu satıcısı (izindeyse vekili) taslak açar (`gelenMailBaskaSorumlu`); sorumlu alıcılar arasında değilse ya da müşterinin sorumlusu yoksa mail eskisi gibi herkesçe işlenir (kayıp yok). Tarama raporunda "sorumlu satıcısına bırakıldı" sayacı
- `35e9aea` Tarayıcı sekme ikonu (favicon): EMON logosundaki mavi "e", satır içi SVG (`#1C5AAA`)
- `2ced2e4` Fiyat arşiv maili daraltıldı: yalnız portal talebi (`t.portalTalebi`) veya portal müşterisi (`m.portal`) için gider; diğer talepler sadece "Fiyatınız Onaylandı" bildirimini alır
- `02e9643` 📁 Onaylanan fiyatların arşiv kopyası: her fiyat onayında (admin onayı, away oto-onay, admin revizesi) sorumlu satıcıya ayrı "[Fiyat Arşivi] NO — Müşteri" maili: onay türü/tarihi/onaylayan, ürünler ve onaylanan fiyat tablosu. Önceden yalnız portal talepleri için vardı (`portalArsivMailiGonder` → `onayArsivMailiGonder`); onaylayanın Outlook'undan gider
- `2fcc486` 🌐 Portal müşterisi (`m.portal`): müşteri formunda ve talep formundaki satır içi yeni müşteride onay kutusu. İşaretliyse yetkili ve e-posta zorunlu değil (girilen e-posta yine geçerli olmalı); "Müşteriye Gönder" mail açmaz, "portala yüklendi → gönderildi" işaretler (`onayliGonderildiIsaretle`); otomatik hatırlatma maili atlanır (`musteriHatirlatmaKapaliMi`); listede "🌐 Portal" rozeti
- `f0bd342` Satıcı yalnız kendi talep/tekliflerini görür: `talepGorunur` artık `talepBenim` ile aynı (sahipsiz eski talepler satıcıya "paylaşımlı" açık değil — admin atayana dek yalnız admin). `talepDetayAc` sahiplik kapısı (görev linki, `#talep=` derin link, eski buton dahil), Panel "🛒 Sipariş Geç" afişi/rozeti ve görev formundaki talep listesi de filtreli. Gelen mail eşleştirmesi geniş kapsamda kaldı (`talepEslesmeKapsami`) ki revize mailleri mükerrer talep açmasın. CRM istatistikleri (yalnız sayılar) değişmedi
- `652383c` AI kredisi bitti ("credit balance is too low"): hesap/servis geneli AI hataları (`kredi`, geçersiz anahtar, limit, aşırı yük, ağ — `_aiHataKodu` / `AI_SERVIS_HATALARI`) gelen mail taramasında maili 3 denemede kalıcı "işlendi" yapıyordu → kredi bitikken talep mailleri sessizce atlanıyordu. Artık tarama durur, mail işaretlenmez; kullanıcıya Türkçe kredi uyarısı. Test: `tools/ai-kredi-test.js`
- `8897206` Panel "✅ Fiyatınız Onaylandı — Müşteriye Gönderilmeyi Bekliyor" kartı şişiyordu: sahiplik filtresi yoktu (admin/satıcı herkesinkini görüyordu) + gönderim kaydı olmayan ama sipariş alınmış / elle "Müşteriye İletildi" yapılmış teklifler takılı kalıyordu. Artık yalnız kendi işin (`onayliGonderimBenim`), admin diğerlerini katlanmış "satıcılarda bekleyen" özetinde görür; satırlarda bekleme günü + sistem dışı gönderim için "✓ Gönderildi". Test: `tools/onayli-gonderim-test.js`
- `ce82af7` Sol kenar çubuğu 220→272px (`--sidebar-w`): Talepler satırı 4 rozetiyle tek satıra sığıyor; nav öğeleri kaydırmasız
- `bc27d33` Sıcak Satış AI iyileştirmesi ("az/boş sonuç, iletişim yok"): keşif effort low→medium + liste kaynaklarını (OSB/oda/dernek/fuar) hedefleyen istem + web_fetch; JSON ayrıştırıcı önde `{` geçen yanıtları okuyamıyordu (`_jsonNesneleri`), "okunamadı" artık "bulunamadı"dan ayrı. 2. adım: her öneri için firmanın sitesinden yayımlanmış iletişim (paralel 3'lü) + aday kartında "🔍 İletişim bul (AI)"
- `23c9ef1` 🔥 Sıcak Satış modülü: aday listesi + görüşme geçmişi + temas rozeti, sistemden aday bulma (kartsız talep / gelen mail / sessiz / dönüşmeyen müşteri), AI ile web araştırması, admin ataması + e-posta, müşteriye dönüştürme. CRM gibi Ayarlar'dan satıcılara aç/kapa (`AYARLAR.sicakSatisAktif`, varsayılan KAPALI; kapalıyken yalnız admin görür, atama maili gitmez). Backend `adaylar` tablosu + nginx proxy timeout 200s (deploy.yml). Test: `tools/sicak-satis-test.js`
- `366a108` Admin'in doğrudan müşteri ekleme/düzenlemesi artık sunucuda doğrulanıyor (`musteriKaydiSunucudaMi`: yazılan her alan sunucudan geri okunur); doğrulanana kadar form açık kalır, başarısızlıkta girdi formda durur ve "Kaydet" tekrar denemedir
- `d1ec0ad` Müşteri marjı: satıcının müşteri değişiklik talebi onaylanınca talep anındaki marj/satıcı ataması kopyası kartı eziyordu → admin'in arada yaptığı marj değişikliği "yansımıyordu" (Intetra). Onay artık 3-yollu (`musteriDuzenleTalebiUygula`): yalnız satıcının değiştirdiği alanlar uygulanır. + Satıcı müşteri formunda "📈 Kar marjı değişiklik talebi" (istenen baz % + gerekçe) → Onay Bekleyenler diff'i + admin'e "[Kar Marjı Talebi]" e-postası. Test: `tools/musteri-marj-talep-test.js`

### 2026-10
- Revizyonlar sayfası satıcıya da açıldı (yalnız kendi talepleri, "Fiyatla" butonu, panel kartı, rozet); revizyonu başkası işaretlerse sorumlu satıcıya e-posta
- `40b8345` Ayrı "✏️ Revizyonlar" sayfası + menü rozeti + panel kartı; revize istendiğinde admin'e "[Revizyon Talebi]" e-postası (admin revizyondan habersiz kalıyordu, TLP-00546)
- `d174bb8` Sunucu yazımları sıraya alındı (`_veriPushSirali`): fiyat düzenlemesinin arka plan kaydı sürerken "Admin Onayı İste" ikinci kaydı başlatıyor, yavaş eski kayıt sonra bitip onay isteğini full-replace ile eziyordu (uyarısız; "2.–3. denemede düşüyor", TLP-00546)
- `1b4e67d` Fiyat Onayları'na "Revize İstendi — Satıcı Fiyat Hazırlıyor" bölümü: revizyonu bekleyip henüz onaya gönderilmemiş talepler admin'e görünür (TLP-00546)
- `947fad9` Away modunda revizyon fiyat onayları artık otomatik onaylanmıyor; Fiyat Onayları'nda ayrı "✏️ Revizyon" bölümünde, mailde ayrı konuyla görünüyor
- Karışık dövizli müşteri teklifi (mail, PDF, hatırlatma maili): toplam tek sayıya toplanıp ilk satırın dövizi yazılıyordu; artık "x USD + y TL" (tek döviz seçiliyse tek toplam). Mailde satırlar da kendi döviz sembolüyle
- `48a14cd` Teklif girişinde kalem seçici: çok kalemli talepte fiyat girilecek kalemler tek tek açılır, fiyat girilmeyenler o tedarikçi için yok sayılır (karşılaştırma/kargo payı zaten fiyatsızı dışarıda tutuyordu)
- `c8e366a` "+ Teklif Ekle" satırı artık hep boş açılıyor (RFQ'daki ilk firma kendiliğinden yazılmıyordu)
- `4cdd567` "+ Teklif Ekle" manuel satırında kayıtlı tedarikçi önerisi: listeden seçilen/eşleşen firma kayıttaki ada oturur, ödeme/kargo şartları maliyete girer ve rozet olarak görünür; kayıtsız firma serbest metin kalır

### 2026-09
- `a4f8859` Tamamlanmış talebi yeniden açma + teklife girecek kalemleri seçme
- `3c43818` Kapalı talebe gelen fiyat onayı çıkmaza giriyordu (TLP-00237)
- `baa6cbf`…`1c316ea` Tedarikçi kartı ikizlenmesi + mezar taşı + guard-güvenli temizlik
- `e4db530` Satış fiyatlama tablosu tekliflerle birlikte tazelensin (TLP-00307)
- `ce8294e`, `8d70772` Manuel RFQ'da boş/mükerrer teklif satırı (TLP-00298/299)
- `c7d600f` Mükerrer müşteriler: veri-guard kilidi açıldı
- `2d84168` Şifreyle girişte MS 365 hesabı düşüyordu (mail gitmiyor/taranmıyor)
- `797d359` Onay verify-then-consume
- `60a4ceb`, `2e679c3`, `8179cba` Delta yazım + ETag (→ `0cd4337` kill-switch ile kapalı)
- `7aeaeac`, `f3cbabc` localStorage kotası → veri kaybı düzeltmesi
- `90d75bd` Away modunda hedef marj altı otomatik onaylanmıyor
- `72da14e`, `385de3b` Fiyatsız satırların gizlenmesi/katlanması

### 2026-08
- Tedarikçi sipariş modülü (`4f97bec`), manuel sipariş, alternatif ürün siparişi, son revize isteme
- Talep arşive alma (`bdc9280`), Talep karşılanamadı (`91141c7`), sıralama/arama (talep no)
- Fiyat onayı geri düşme düzeltmeleri (`a1c4a9f`…`a945936`, 413/satisTablosu)
- Hatırlatma istemeyen müşteri, sipariş sonrası fiyat revizesi, müşteri vadeli gün zorunlu
- Tedarikçi kondisyonu açık tekliflere yansıyor; RFQ alternatif düzeltmesi
- Sertifika günlük kontrol workflow'u (`7743010`); WireGuard client6/7

### 2026-07
- Finans: Mail Order genişletmeleri + **Tahsilat Takip Merkezi** (`d6dcb2c`, backend `/api/tahsilat`)
- Gelen mail taraması: sessiz yutulma, FW eşleştirme, zaman pencereli/sayfalı okuma, Excel ekleri
- Senkron sertleştirme: absence-delete clobber, MUSTERILER dedup, TALEPLER tombstone, uyarı bandı
- Talep görselleri / RFQ eki, sürüm numarası (CalVer) + hard reset, performans (defer, gzip)
- Teklif hatırlatma otomasyonu, RFQ onay snapshot, müşteri onayı kaybı düzeltmesi

### 2026-06
- Senkron: kayıt/alan bazlı merge, wipe korumaları, veri-guard + build-guard (backend)
- Mail Order modülü, İzin/Vekil, Görevler + operasyon rolü, HP sarf iskontosu
- Fiyat onayı e-posta bildirimleri + derin link, kargo/fatura + tamamlama maili
- CRM istatistik/kazanım panoları, demo müşteri tipi, açık tema
- MS 365 SSO → backend JWT, Claude API backend proxy, kullanıcı yönetimi auth tablosuna bağlandı
- Acil durum runbook'u + yedek doğrulama cron'u

### 2026-05 (25–31)
- CRM ilk sürüm, gelen maillerden otomatik talep (Faz 1–2), satıcı bazlı görünürlük
- Satıcı yetki kısıtlamaları + müşteri/tedarikçi değişikliklerinin admin onayına gitmesi
- Mobil uyum, AI maliyet optimizasyonu (Haiku-first)

## Açık / Sıradaki İşler

- [ ] Delta senkron yolunun kimlikli yazım testi → `YENI_SENKRON_YOLU` tekrar açılsın mı?
- [ ] RFQ maliyeti → müşteri `altKalemler` köprüsü (alternatif ürünler)
- [ ] Tedarikçi siparişinde kısmi sipariş açıkları
- [ ] Tedarikçi tarafında vadeli gün zorunluluğu
- [ ] `renderArsiv` / `renderTalepler` `TALEP_KAPALI_DURUMLAR` sabitini kullanmıyor
- [ ] Mail Order: tedarikçi formunun PDF/görsel olarak oto-doldurulması (kalan kısım)
