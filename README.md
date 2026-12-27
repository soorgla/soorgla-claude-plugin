# soorgla — Türk hukuku eklentileri

Claude için Türk hukuku becerileri. **Önerilen: tam eklenti `soorgla-hukuk`** (47 beceri, [`plugins/soorgla-hukuk`](plugins/soorgla-hukuk)). Konu paketleri aynı becerileri alana göre böler; ikisini birlikte kurmayın.

## Kurulum

**claude.ai, masaüstü, Cowork:** Customize → Plugins → Add → Add marketplace → `soorgla/soorgla-claude-plugin` → **soorgla-hukuk** → Ekle. Ardından eklentinin Connectors sekmesinden soorgla bağlayıcısını bağlayın (ilk kullanımda soorgla hesabıyla giriş). Becerilerin çalışması için kod yürütme (code execution) açık olmalıdır. Team/Enterprise hesaplarında kuruluş yöneticisi eklentiyi Organization settings → Plugins & skills üzerinden ekleyebilir.

**Claude Code:** `/plugin marketplace add soorgla/soorgla-claude-plugin`, ardından `/plugin install soorgla-hukuk@soorgla`.

**Diğer yapay zekâ araçları (Cursor, Codex vb.) — [skills.sh](https://skills.sh/soorgla/soorgla-claude-plugin):** `npx skills add soorgla/soorgla-claude-plugin`. Tek bir beceri için sonuna `--skill kira-hukuku` gibi ad ekleyin. Bu yol **yalnız becerileri** kurar; karar, mevzuat ve hesap araçları için soorgla'yı ayrıca bağlayın: aracınızın bağlantı ayarına `https://mcp.soorgla.com/mcp` adresini ekleyip soorgla hesabınızla giriş yapın. Claude Code'da: `claude mcp add --transport http soorgla https://mcp.soorgla.com/mcp`, ardından `/mcp` ile giriş.

Hangi yolla kurarsanız kurun, [soorgla.com](https://soorgla.com) hesabı gerekir.

## Konu paketleri

| Paket | Klasör | Kapsam |
|---|---|---|
| soorgla Kamu İhale | [`plugins/soorgla-ihale`](plugins/soorgla-ihale) | Kamu ihale hukuku (4734, 2886): ihale süreci ve kararları, şikâyet ve KİK itirazı, teminat, ihaleden yasaklama ve danışmanlık ihaleleri. |
| soorgla İhale Türleri ve Belgeleri | [`plugins/soorgla-ihale-turleri`](plugins/soorgla-ihale-turleri) | Yapım, mal ve hizmet alımı ihaleleri; idari şartname, teknik şartname, yeterlik ve ihale belgelerinin hazırlanması ve incelenmesi. |
| soorgla Kamu Sözleşmeleri ve Yönetim | [`plugins/soorgla-kamu-yonetimi`](plugins/soorgla-kamu-yonetimi) | Hakediş ve kamu sözleşmeleri (4735, fiyat farkı), Sayıştay ve kamu zararı (5018, 6085), kamu personeli (657, disiplin) ve kurumlara idari başvuru dilekçeleri. |
| soorgla İdare, İmar ve Yabancılar | [`plugins/soorgla-idare`](plugins/soorgla-idare) | İdari dava ve iptal davası (İYUK), imar ve kamulaştırma, CİMER ve bilgi edinme gibi vatandaş başvuruları, yabancılar, ikamet ve çalışma izni, vatandaşlık. |
| soorgla Ceza ve Kanun Yolları | [`plugins/soorgla-ceza`](plugins/soorgla-ceza) | Ceza hukuku (TCK, suç vasfı, ceza hesabı, HAGB, uzlaştırma), ceza ve infaz dilekçeleri, istinaf ve temyiz, AYM ve AİHM bireysel başvurusu. |
| soorgla Vergi ve Muhasebe | [`plugins/soorgla-vergi-muhasebe`](plugins/soorgla-vergi-muhasebe) | Vergi hukuku (VUK, vergi cezası, uzlaşma, ödeme emri, özelge) ve mali müşavir işleri: bordro, KDV, stopaj, damga, gecikme zammı, SGK gecikmesi, yılsonu. |
| soorgla Gümrük, Dış Ticaret ve Teşvik | [`plugins/soorgla-gumruk`](plugins/soorgla-gumruk) | Gümrük ve dış ticaret (4458, kaçakçılık, kambiyo), gümrük müşaviri uygulaması (GTİP, gümrüklenmiş maliyet), yatırım teşviki ve Ar-Ge, deniz ticareti ve taşıma (CMR, navlun). |
| soorgla Sözleşme, Şirketler ve Tüketici | [`plugins/soorgla-ticaret`](plugins/soorgla-ticaret) | Sözleşme incelemesi (TBK, TTK), şirketler ve ticaret hukuku (genel kurul, pay devri, çek, haksız rekabet, rekabet), tüketici hukuku (ayıplı mal, cayma, hakem heyeti, reklam). |
| soorgla Bilişim, Fikri Mülkiyet ve KVKK | [`plugins/soorgla-bilisim-kvkk`](plugins/soorgla-bilisim-kvkk) | Fikri mülkiyet ve bilişim hukuku (marka, patent, telif, SMK, FSEK, 5651 erişim engeli, açık kaynak) ve kişisel verilerin korunması (KVKK). |
| soorgla İş, SGK ve Tazminat | [`plugins/soorgla-is-tazminat`](plugins/soorgla-is-tazminat) | İş hukuku (fesih, işe iade, kıdem ve ihbar), sosyal güvenlik (SGK), tazminat ve haksız fiil (iş kazası, trafik kazası, destekten yoksunluk). |
| soorgla Taşınmaz, Kira, Aile ve İcra | [`plugins/soorgla-ozel-hukuk`](plugins/soorgla-ozel-hukuk) | Taşınmaz ve inşaat (tapu iptali, önalım, ortaklığın giderilmesi, kat mülkiyeti, kentsel dönüşüm), kira, aile ve miras (boşanma, nafaka), icra ve iflas, konkordato. |
| soorgla Büro İş Akışları | [`plugins/soorgla-buro`](plugins/soorgla-buro) | Hukuk bürosu iş akışları: tanışma ve büro profili, müvekkil ve dava dosyası klasörü, süre defteri ve takvim, dava kronolojisi, müvekkil mektubu ve durum özeti. |
| soorgla Araştırma, Dilekçe ve Hesap | [`plugins/soorgla-arastirma`](plugins/soorgla-arastirma) | Genel hukuk araştırması ve karar özeti, hukuk yargılaması dilekçeleri (dava, cevap, ıslah, ihtarname), mevzuat ve Resmî Gazete takibi, tablolu belge incelemesi, faiz, süre ve harç hesapları. |

> **Taslaktır.** Paketlerin ürettiği her şey avukat incelemesine sunulan bir taslaktır; hukuki görüş değildir ve avukatın yerine geçmez.

Lisans: Apache License 2.0 (`LICENSE`); uyarlama notu `NOTICE.md`.
