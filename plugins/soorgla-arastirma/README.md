# soorgla Araştırma, Dilekçe ve Hesap

Genel hukuk araştırması ve karar özeti, hukuk yargılaması dilekçeleri (dava, cevap, ıslah, ihtarname), mevzuat ve Resmî Gazete takibi, tablolu belge incelemesi, faiz, süre ve harç hesapları. soorgla Türk hukuku eklenti ailesinin bir paketidir; diğer paketler: <https://github.com/soorgla/soorgla-claude-plugin>.

> **Taslaktır.** Bu eklentinin ürettiği her şey avukat incelemesine sunulan bir taslaktır; hukuki görüş değildir
> ve avukatın yerine geçmez. Avukat olmayan kullanıcıya her çıktıda "hukuki tavsiye değildir" başlığı konur ve
> dilekçe, ihtar ya da itiraz göndermeden önce bir avukata danışması istenir. Süre ve tutarları birincil
> kaynaktan kendiniz doğrulayın.

## Başlarken

1. Eklentiyi ekleyin, ardından eklentinin **Connectors** sekmesinden soorgla bağlayıcısını bağlayın. İlk
   kullanımda soorgla hesabınızla giriş istenir (OAuth).
2. Sorunu kendi cümlenizle anlatın; beceri adı yazmanız gerekmez.

## Beceriler

- `genel-hukuk-arastirmasi`
- `hukuk-yargilamasi-dilekce`
- `mevzuat-takibi`
- `tablolu-belge-incelemesi`
- `hesaplamalar`

## İlgili paketler

Bu paketin becerileri yeri geldiğinde aşağıdaki becerilere yönlendirir; onlar ayrı pakettedir:

- `aile-miras` → **soorgla Taşınmaz, Kira, Aile ve İcra**
- `aym-aihm-basvuru` → **soorgla Ceza ve Kanun Yolları**
- `ceza-hukuku-suclar` → **soorgla Ceza ve Kanun Yolları**
- `ceza-ve-infaz-dilekce` → **soorgla Ceza ve Kanun Yolları**
- `dava-kronolojisi` → **soorgla Büro İş Akışları**
- `deniz-tasima` → **soorgla Gümrük, Dış Ticaret ve Teşvik**
- `fikri-mulkiyet-bilisim` → **soorgla Bilişim, Fikri Mülkiyet ve KVKK**
- `gayrimenkul-insaat` → **soorgla Taşınmaz, Kira, Aile ve İcra**
- `gumruk-dis-ticaret` → **soorgla Gümrük, Dış Ticaret ve Teşvik**
- `gumruk-uygulama` → **soorgla Gümrük, Dış Ticaret ve Teşvik**
- `hakedis` → **soorgla Kamu Sözleşmeleri ve Yönetim**
- `icra-iflas` → **soorgla Taşınmaz, Kira, Aile ve İcra**
- `idare-davalari-imar` → **soorgla İdare, İmar ve Yabancılar**
- `idari-ve-kurum-basvurulari` → **soorgla Kamu Sözleşmeleri ve Yönetim**
- `is-hukuku` → **soorgla İş, SGK ve Tazminat**
- `kamu-ihale` → **soorgla Kamu İhale**
- `kamu-mali-denetim-sayistay` → **soorgla Kamu Sözleşmeleri ve Yönetim**
- `kamu-personeli` → **soorgla Kamu Sözleşmeleri ve Yönetim**
- `kanun-yollari-dilekce` → **soorgla Ceza ve Kanun Yolları**
- `kira-hukuku` → **soorgla Taşınmaz, Kira, Aile ve İcra**
- `kvkk` → **soorgla Bilişim, Fikri Mülkiyet ve KVKK**
- `muhasebe` → **soorgla Vergi ve Muhasebe**
- `muvekkil-iletisimi` → **soorgla Büro İş Akışları**
- `sirketler-ticaret` → **soorgla Sözleşme, Şirketler ve Tüketici**
- `sosyal-guvenlik-sgk` → **soorgla İş, SGK ve Tazminat**
- `sozlesme-incelemesi-tbk` → **soorgla Sözleşme, Şirketler ve Tüketici**
- `sure-takibi` → **soorgla Büro İş Akışları**
- `tanisma-ve-buro-profili` → **soorgla Büro İş Akışları**
- `tazminat-haksiz-fiil` → **soorgla İş, SGK ve Tazminat**
- `tesvik-yatirim` → **soorgla Gümrük, Dış Ticaret ve Teşvik**
- `tuketici` → **soorgla Sözleşme, Şirketler ve Tüketici**
- `vatandas-basvurulari` → **soorgla İdare, İmar ve Yabancılar**
- `vergi` → **soorgla Vergi ve Muhasebe**
- `yabancilar-vatandaslik` → **soorgla İdare, İmar ve Yabancılar**

## Eklenti ne çalıştırır, nereye ne gönderir

- **soorgla MCP sunucusu** (`https://mcp.soorgla.com/mcp`, HTTP, OAuth): beceriler arama terimlerini, kanun ve
  madde numaralarını, karar künyelerini, tarihleri ve hesap girdilerini (ör. tutar, tebliğ tarihi) bu sunucuya
  gönderir ve sonuçları kaynağıyla alır. Sunucu soorgla tarafından işletilir. Gizlilik politikası:
  <https://soorgla.com/gizlilik-politikasi/>. Olayın kendisini ya da yüklediğiniz belgeyi sunucuya göndermek becerilerin işi değildir;
  beceriler yalnız sorgu için gereken terimleri gönderir.
- **Ortak kurallar:** her becerinin başında kuralların kısa özeti, eklenti kökünde tam metni
  (`ORTAK-KURALLAR.md`) vardır. Eklenti hook ya da betik çalıştırmaz.
- **Yerel dosyalar (yalnız Claude Code):** büro profili, dosya klasörleri, süre defteri ve mevzuat takip listesi
  `~/.claude/plugins/config/soorgla-hukuk/` altında tutulur. Bu dosyalar meslek sırrı ve kişisel veri içerebilir;
  bulut eşitlemesi yapılan bir klasöre koymayın. claude.ai sohbetinde dosya yazılmaz; beceriler sohbette
  saklayabileceğiniz bir kopyalama bloğu verir.
- **Takvim:** süre takibi becerisi, bağlı bir takvim bağlayıcınız varsa son günleri önizleme gösterip yalnız
  onayınızla takvime yazar.
- Eklentinin kendisi telemetri toplamaz, paket indirmez, ikili dosya ya da betik çalıştırmaz.

## Lisans ve uyarlama notu

Apache License 2.0 (`LICENSE`). Biçim, korkuluk kuralları ve bazı iş akışları
[anthropics/claude-for-legal](https://github.com/anthropics/claude-for-legal) deposundan (Apache 2.0, Copyright
2026 Anthropic PBC) uyarlanmış ve değiştirilmiştir; ayrıntı `NOTICE.md` dosyasındadır. Türk hukuku içeriği
soorgla tarafından yazılmış ve soorgla MCP ile denetlenmiştir. Bu eklenti Anthropic tarafından yayımlanmamış,
onaylanmamış ya da desteklenmemiştir.
