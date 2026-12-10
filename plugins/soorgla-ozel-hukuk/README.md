# soorgla Taşınmaz, Kira, Aile ve İcra

Taşınmaz ve inşaat (tapu iptali, önalım, ortaklığın giderilmesi, kat mülkiyeti, kentsel dönüşüm), kira, aile ve miras (boşanma, nafaka), icra ve iflas, konkordato. soorgla Türk hukuku eklenti ailesinin bir paketidir; diğer paketler: <https://github.com/soorgla/soorgla-claude-plugin>.

> **Taslaktır.** Bu eklentinin ürettiği her şey avukat incelemesine sunulan bir taslaktır; hukuki görüş değildir
> ve avukatın yerine geçmez. Avukat olmayan kullanıcıya her çıktıda "hukuki tavsiye değildir" başlığı konur ve
> dilekçe, ihtar ya da itiraz göndermeden önce bir avukata danışması istenir. Süre ve tutarları birincil
> kaynaktan kendiniz doğrulayın.

## Başlarken

1. Eklentiyi ekleyin, ardından eklentinin **Connectors** sekmesinden soorgla bağlayıcısını bağlayın. İlk
   kullanımda soorgla hesabınızla giriş istenir (OAuth).
2. Sorunu kendi cümlenizle anlatın; beceri adı yazmanız gerekmez.

## Beceriler

- `gayrimenkul-insaat`
- `kira-hukuku`
- `aile-miras`
- `icra-iflas`

## İlgili paketler

Bu paketin becerileri yeri geldiğinde aşağıdaki becerilere yönlendirir; onlar ayrı pakettedir:

- `aym-aihm-basvuru` → **soorgla Ceza ve Kanun Yolları**
- `ceza-hukuku-suclar` → **soorgla Ceza ve Kanun Yolları**
- `ceza-ve-infaz-dilekce` → **soorgla Ceza ve Kanun Yolları**
- `hukuk-yargilamasi-dilekce` → **soorgla Araştırma, Dilekçe ve Hesap**
- `is-hukuku` → **soorgla İş, SGK ve Tazminat**
- `kanun-yollari-dilekce` → **soorgla Ceza ve Kanun Yolları**
- `sosyal-guvenlik-sgk` → **soorgla İş, SGK ve Tazminat**
- `sozlesme-incelemesi-tbk` → **soorgla Sözleşme, Şirketler ve Tüketici**
- `tanisma-ve-buro-profili` → **soorgla Büro İş Akışları**
- `tazminat-haksiz-fiil` → **soorgla İş, SGK ve Tazminat**
- `vatandas-basvurulari` → **soorgla İdare, İmar ve Yabancılar**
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
