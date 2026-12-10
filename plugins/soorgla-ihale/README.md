# soorgla Kamu İhale

Kamu ihale hukuku (4734, 2886): ihale süreci ve kararları, şikâyet ve KİK itirazı, teminat, ihaleden yasaklama ve danışmanlık ihaleleri. soorgla Türk hukuku eklenti ailesinin bir paketidir; diğer paketler: <https://github.com/soorgla/soorgla-claude-plugin>.

> **Taslaktır.** Bu eklentinin ürettiği her şey avukat incelemesine sunulan bir taslaktır; hukuki görüş değildir
> ve avukatın yerine geçmez. Avukat olmayan kullanıcıya her çıktıda "hukuki tavsiye değildir" başlığı konur ve
> dilekçe, ihtar ya da itiraz göndermeden önce bir avukata danışması istenir. Süre ve tutarları birincil
> kaynaktan kendiniz doğrulayın.

## Başlarken

1. Eklentiyi ekleyin, ardından eklentinin **Connectors** sekmesinden soorgla bağlayıcısını bağlayın. İlk
   kullanımda soorgla hesabınızla giriş istenir (OAuth).
2. Sorunu kendi cümlenizle anlatın; beceri adı yazmanız gerekmez.

## Beceriler

- `kamu-ihale`
- `ihale-sikayet`
- `ihale-teminat-yasaklama`
- `ihale-danismanlik`

## İlgili paketler

Bu paketin becerileri yeri geldiğinde aşağıdaki becerilere yönlendirir; onlar ayrı pakettedir:

- `hakedis` → **soorgla Kamu Sözleşmeleri ve Yönetim**
- `ihale-belgeleri` → **soorgla İhale Türleri ve Belgeleri**
- `ihale-hizmet` → **soorgla İhale Türleri ve Belgeleri**
- `ihale-mal` → **soorgla İhale Türleri ve Belgeleri**
- `ihale-yapim` → **soorgla İhale Türleri ve Belgeleri**
- `kamu-mali-denetim-sayistay` → **soorgla Kamu Sözleşmeleri ve Yönetim**
- `sure-takibi` → **soorgla Büro İş Akışları**
- `tanisma-ve-buro-profili` → **soorgla Büro İş Akışları**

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
