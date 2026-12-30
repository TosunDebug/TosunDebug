# Muhammed Tosun · [Webboss](https://www.webboss.com.tr)

Webboss’ta **Laravel, PHP ve JavaScript ile SaaS ürünleri** geliştiriyorum. Spor teknolojileri alanındaki projelerimden [SporlaKal](https://www.sporlakal.com), ölçüm sonuçlarına göre spor dalı seçimine yardımcı oluyor. [Spor Asistan](https://www.sporasistan.com) ise kulüplerin sporcu gelişimini takip etmesini sağlıyor.

Geliştirdiğim açık kaynak araçlardan [Laravel ContractGuard](https://github.com/TosunDebug/laravel-contractguard) Blade formlarındaki hatalı rotaları bulur. [FlowProof](https://github.com/TosunDebug/flowproof) kaydedilen verinin sayfa yenilendiğinde hâlâ orada olduğunu doğrular. [Linelapse](https://github.com/TosunDebug/linelapse) Git geçmişini adım adım gösterir.

[**Linelapse demosu**](https://tosundebug.github.io/linelapse/) · [**npm’de FlowProof**](https://www.npmjs.com/package/@tosundebug/flowproof) · [English](https://github.com/TosunDebug/TosunDebug/blob/main/README.md)

## Projelere kabul edilen katkılarımdan örnekler

- [Laravel IDE Helper](https://github.com/barryvdh/laravel-ide-helper/pull/1824) veritabanının ürettiği sütunları artık salt okunur olarak işaretliyor.
- [Laravel Debugbar](https://github.com/fruitcake/laravel-debugbar/pull/2127) aynı veriyi tekrar topladığında sorguları ikinci kez saymıyor.
- [dependency-cruiser](https://github.com/sverweij/dependency-cruiser/pull/1151) komut satırı çıktısında iki parçaya bölünen UTF-8 karakterlerini koruyor.

## Kayıt gerçekten tamamlandı mı?

[FlowProof](https://github.com/TosunDebug/flowproof) ile başarılı sunucu yanıtını, onay mesajını ve sayfa yenilendikten sonra kaydın hâlâ görünmesini **aynı Playwright test denemesinde** şart koşabilirsiniz. Tek başına başarı mesajı bu koşulları karşılamaz.

Yeni bir Node.js 24 projesinde başlayın. Demo yeni bir `flowproof-demo` dizini oluşturur. Varsayılan ayarlarda 4173 numaralı port boş olmalıdır.

```sh
npm install --save-dev @tosundebug/flowproof@0.6.0 @playwright/test@1.66.1
npm exec --no -- flowproof-contracts init --demo
npm exec --no -- playwright install chromium
npm --prefix flowproof-demo test
```

[Örneği inceleyin](https://github.com/TosunDebug/flowproof#quick-start-an-isolated-synthetic-demo) · [Test kanıtını okuyun](https://github.com/TosunDebug/flowproof#reports-and-ci)

## Bu dosya nasıl değişti?

[![Linelapse ile dosya haritası üzerinde Git geçmişi](https://raw.githubusercontent.com/TosunDebug/linelapse/main/docs/demo.webp)](https://tosundebug.github.io/linelapse/)

[linelapse](https://github.com/TosunDebug/linelapse) deponun geçmişini tarayıcıda oynatır. [Tek dosya demosunda](https://tosundebug.github.io/linelapse/file.html) değişiklikleri satır satır izleyebilirsiniz. Güvendiğiniz bir yerel depoda denemek için [`npx linelapse`](https://www.npmjs.com/package/linelapse) çalıştırın.

## Diğer araçlar

| Ne yapmak istiyorsunuz? | Araç |
| --- | --- |
| JUnit veya TAP raporu üretilirken Git’in hangi durumda olduğunu kontrol etmek | [Test Evidence](https://github.com/TosunDebug/test-evidence) · [npm](https://www.npmjs.com/package/@tosundebug/test-evidence) |
| İçe aktarmadan önce CSV’de geçersiz değerleri ve yinelenen anahtarları bulmak | [Import Preflight](https://github.com/TosunDebug/import-preflight) · [npm](https://www.npmjs.com/package/@tosundebug/import-preflight) |
| Blade formlarında eksik rotaları ve yanlış HTTP yöntemlerini bulmak | [Laravel ContractGuard](https://github.com/TosunDebug/laravel-contractguard) |
| Videonun parlaklığını, ayrıntı düzeyini ve kare sıklığını yerelde ölçmek | [Vision Ready](https://github.com/TosunDebug/vision-ready) · [npm](https://www.npmjs.com/package/@tosundebug/vision-ready) · `alpha` |
| Paralel çalışan ajanlar arasında görevleri koordine etmek | [Agent Continuity](https://github.com/TosunDebug/agent-continuity) |
| Her MCP sunucusundan kaç kopya çalıştığını görmek | [MCP Carpool](https://github.com/TosunDebug/mcp-carpool) · [npm](https://www.npmjs.com/package/mcp-carpool) |

**İki dilli kurulum rehberleri** · [Codex](https://github.com/TosunDebug/gpt-6-3-astra-6-2-sol-guide) · [Claude Code](https://github.com/TosunDebug/opus-5-6-sonnet-5-6-guide)

Sorun yaşarsanız ilgili depoda küçük bir örnek, kullandığınız sürümler ve beklediğiniz sonuçla birlikte bir hata kaydı açabilirsiniz. Lütfen özel verileri çıkarın. Çalışmalarımda yapay zekâ desteği kullanıyorum.

Bu araçların rehberleri ve ücretli tamamlayıcıları [tools.webboss.com.tr](https://tools.webboss.com.tr/tr) adresinde. Satış henüz açılmadı.

[Webboss](https://www.webboss.com.tr) · [SporlaKal](https://www.sporlakal.com) · [Spor Asistan](https://www.sporasistan.com) · Instagram [@webboss](https://www.instagram.com/webboss/) / [@sporlakal_](https://www.instagram.com/sporlakal_/)
