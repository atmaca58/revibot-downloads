# Gizlilik

Son değişiklik: 19 Aralık 2026 · revibot 0.8.1

**Hakkında hiçbir bilgi toplamayız. Telemetri, kullanım ölçümü, reklam kimliği ve otomatik hata gönderimi yoktur.** Uygulama senin bilgisayarına kurulur ve orada çalışır. Bizde hesap açmazsın. Verinin geleceği bir sunucumuz da yoktur.

## Verilerin nerede durur

Konuşmalar, ajanlar, hafıza, belgeler, ayarlar ve işlem kayıtları yalnız kendi Windows kullanıcının `%LOCALAPPDATA%\revibot` klasöründedir. Bunları göremeyiz, kopyalayamayız ve geri getiremeyiz. Yedeklemek senin elindedir.

- revibot'a girdiğin API anahtarları ve belirteçler Windows Kimlik Bilgisi Yöneticisi'nde saklanır.
- Motorların (Claude, Codex ve diğerleri) parolasını revibot görmez ve saklamaz. Giriş, motorun kendi penceresinde yapılır.
- Veritabanı ayrıca şifrelenmez. Windows hesabına erişebilen biri onu da açabilir.

## Bilgisayarından ne, kime gider

Aşağıdakilerin hiçbiri bize gelmez. İstek doğrudan bilgisayarından ilgili hizmete gider ve o hizmet, her internet isteğinde olduğu gibi IP adresini görür.

| Ne zaman | Nereye | Ne gider |
|---|---|---|
| Bir ajan çalışınca | Seçtiğin motorun sağlayıcısı (Anthropic, OpenAI, Google, OpenCode, Nous Research veya bağladığın model) | Mesajın, ajanın talimatı, gereken geçmiş, eklediğin veya ajanın okuduğu dosyalar |
| Bağlantı kurduğunda | Senin eklediğin MCP sunucusu, model adresi veya ajanın açtığı site | Yapılan işin gerektirdiği bilgi |
| Kurulumda ve yeni sürüm denetiminde | GitHub | Yalnız indirme isteği. Adın, kimliğin veya içeriğin eklenmez |
| Motor kurarken ve sürümüne bakarken | npm veya motorun yapımcısı | Yalnız indirme isteği |

Yeni sürüm denetimi günde en çok bir kez kendiliğinden yapılır. **Ayarlar → Çalışma** bölümünden kapatabilirsin. GitHub bize indirme sayısını toplam olarak gösterir, kimin indirdiğini göstermez.

## Başkalarının kendi ölçümleri

- **Motorlar ayrı programlardır.** Kendi gizlilik koşulları geçerlidir. Örneğin Claude Code kendi kullanım ölçümlerini ve hata kayıtlarını Anthropic'e gönderebilir, mesajlarının model eğitiminde kullanılması da Anthropic hesabındaki ayara bağlıdır. revibot bu ayarları değiştirmez. Kapatmak için motorun kendi ayarlarına bak.
- **Windows:** Pencere, Microsoft'un WebView2 bileşeniyle çizilir. Microsoft bu bileşenin zorunlu tanı verilerini ve çökme kayıtlarını toplayabilir. İsteğe bağlı tanı verileri Windows Ayarları → Gizlilik ve güvenlik → Tanılama ve geri bildirim bölümünden kapatılır.

## Sorun bildirirsen

Hata bildirimi kendiliğinden gönderilmez. **Sorun bildir** düğmesi bilgisayarında bir metin hazırlar: sürümler, motorların durumu ve son hatalar. Konuşmaların eklenmez. Dosya yolları, adresler, e-postalar, anahtarlar, kullanıcı adın ve ajan ile kanal adları ayıklanır. Ayıklama her şeyi yakalayamayabilir, bu yüzden metni önce sen görür ve düzeltirsin.

Metin sen paylaşırsan çıkar. GitHub'daki bildirimler **herkese açıktır**. Yazdığın metni ve GitHub kullanıcı adını herkes görür. Parola, müşteri bilgisi veya gizli iş bilgisi yazma.

## Silme

Bir ajanı, konuyu veya hafıza kaydını uygulamadan silebilirsin. Hepsini silmek için:

1. Ayarlar → Modeller ve Kabiliyetler'de anahtarla kurduğun bağlantıları kaldır. Kalan olursa Windows Kimlik Bilgisi Yöneticisi'nde `revibot/` ile başlayan kayıtları sil.
2. `revibot uninstall` ile programı kaldır. Bu adım verilerini bilerek korur.
3. `%LOCALAPPDATA%\revibot` klasörünü sil.

Sağlayıcılara daha önce gönderdiğin mesajlar bu adımlarla silinmez. Onlar için sağlayıcının kendi hesabına başvur.

## Değişiklik ve iletişim

Bu metin değişirse yeni hâli güncellemeyle gelir ve sürüm notunda söylenir. Soruların için: [github.com/atmaca58/revibot-downloads/issues](https://github.com/atmaca58/revibot-downloads/issues). Bu sayfa herkese açıktır.
