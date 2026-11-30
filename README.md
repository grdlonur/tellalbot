# TellalBot

`TellalBot/0.1 (+https://github.com/grdlonur/tellalbot)`

**Türkçe** · [English](#english)

TellalBot, Türk e-ticaret sitelerinin ürün bilgilerinin yapay zeka alışveriş asistanları (ChatGPT, Gemini, Perplexity vb.) tarafından ne kadar doğru okunabildiğini ölçen **Tellal** projesinin tarayıcısıdır.

## Ne yapar?
- Herkese açık ürün sayfalarını okur ve sayfadaki yapılandırılmış veriyi (schema.org JSON-LD, microdata, OpenGraph) inceler.
- Sitenin `robots.txt` dosyasını ve `sitemap` dosyalarını okur.

## Nasıl davranır?
- **`robots.txt`'e her zaman uyar** (RFC 9309). `robots.txt` geçici olarak erişilemezse (5xx veya 429 hatası) siteyi hiç taramaz.
- **Her alan adına (ör. `www.ornek.com.tr`) en fazla saniyede 1 istek** gönderir; `Crawl-delay` veya `Request-rate` belirtilmişse ona uyar. İstenen bekleme 60 saniyeden uzunsa siteyi taramaz.
- Çerez saklamaz, oturum açmaz; her istek bağımsızdır.
- CAPTCHA, Cloudflare doğrulaması veya benzeri bir bot korumasıyla karşılaşırsa **o siteyi atlar**; korumaları aşmaya çalışmaz, IP değiştirmez, kendini başka bir tarayıcı gibi göstermez.
- **Kişisel veri toplamaz:** yorum yazan kişilerin adları, kullanıcı profilleri veya e-posta adresleri alınmaz. Yorumlardan yalnızca toplam puan ve yorum sayısı okunur.
- Sayfaların ham içeriği yalnızca analiz için saklanır; hiçbir şekilde yayınlanmaz veya paylaşılmaz.

## Nasıl engellerim?
`robots.txt` dosyanıza şunu ekleyin:

```
User-agent: TellalBot
Disallow: /
```

Belirli bölümleri engellemek için `Disallow: /hesabim/` gibi yollar kullanabilirsiniz. Değişiklik en geç 24 saat içinde dikkate alınır.

## İletişim
Soru, şikâyet veya taleplerinizi bu depoda bir [issue açarak](https://github.com/grdlonur/tellalbot/issues) iletebilirsiniz.

---

## English

TellalBot is the crawler of **Tellal**, a project that measures how well Turkish e-commerce product data can be read by AI shopping assistants (ChatGPT, Gemini, Perplexity, etc.).

**What it does:** reads publicly available product pages and their structured data (schema.org JSON-LD, microdata, OpenGraph), plus `robots.txt` and sitemaps.

**How it behaves:**
- Always obeys `robots.txt` (RFC 9309); if `robots.txt` is temporarily unreachable (5xx or 429), the site is not crawled at all.
- At most **1 request per second per host name** (e.g. `www.example.com.tr`); `Crawl-delay` and `Request-rate` are honoured. If the requested delay is longer than 60 seconds, the site is not crawled.
- Stores no cookies and never logs in; every request is independent.
- Skips sites that show a CAPTCHA, Cloudflare challenge or similar bot protection — it never tries to bypass them, rotate IPs or disguise itself.
- Collects **no personal data** (no reviewer names, profiles or e-mail addresses; only aggregate rating and review count).
- Raw page content is stored for analysis only and is never published or shared.

**To block TellalBot**, add to your `robots.txt`:

```
User-agent: TellalBot
Disallow: /
```

Changes are picked up within 24 hours.

**Contact:** please [open an issue](https://github.com/grdlonur/tellalbot/issues) in this repository.
