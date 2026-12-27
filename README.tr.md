# Muhammed Tosun · [Webboss](https://www.webboss.com.tr)

Webboss’ta **Laravel, PHP ve JavaScript ile SaaS ürünleri** geliştiriyorum. Spor teknolojileri alanındaki projelerimden [SporlaKal](https://www.sporlakal.com), ölçüm sonuçlarına göre spor dalı seçimine yardımcı oluyor. [Spor Asistan](https://www.sporasistan.com) ise kulüplerin sporcu gelişimini takip etmesini sağlıyor.

Geliştiriciler için açık kaynak araçlar da yayımlıyorum. [Laravel ContractGuard](https://github.com/TosunDebug/laravel-contractguard), Blade formlarını uygulamanızın rotalarıyla karşılaştırır. Aşağıda FlowProof ve linelapse’i de deneyebilirsiniz.

[**Linelapse demosu**](https://tosundebug.github.io/linelapse/) · [**npm’de FlowProof**](https://www.npmjs.com/package/@tosundebug/flowproof) · [English](https://github.com/TosunDebug/TosunDebug/blob/main/README.md)

## Kayıt gerçekten tamamlandı mı?

[FlowProof](https://github.com/TosunDebug/flowproof) ile başarılı sunucu yanıtını, onay mesajını ve sayfa yenilendikten sonra kaydın hâlâ görünmesini **aynı Playwright test denemesinde** şart koşabilirsiniz. Tek başına başarı mesajı bu koşulları karşılamaz.

Yeni bir Node.js 24 projesinde başlayın. Demo yeni bir `flowproof-demo` dizini oluşturur. Varsayılan ayarlarda 4173 numaralı port boş olmalıdır.

```sh
npm install --save-dev @tosundebug/flowproof@0.5.0 @playwright/test@1.66.1
npm exec --no -- flowproof-contracts init --demo
npm exec --no -- playwright install chromium
npm --prefix flowproof-demo test
```

[Örneği inceleyin](https://github.com/TosunDebug/flowproof#quick-start-an-isolated-synthetic-demo) · [Test kanıtını okuyun](https://github.com/TosunDebug/flowproof#reports-and-ci)

## Bu dosya nasıl değişti?

[![Linelapse ile dosya haritası üzerinde Git geçmişi](https://raw.githubusercontent.com/TosunDebug/linelapse/main/docs/demo.webp)](https://tosundebug.github.io/linelapse/)

[linelapse](https://github.com/TosunDebug/linelapse) deponun geçmişini tarayıcıda oynatır. [Tek dosya demosunda](https://tosundebug.github.io/linelapse/file.html) değişiklikleri satır satır izleyebilirsiniz. Güvendiğiniz bir yerel depoda denemek için `npx github:TosunDebug/linelapse` çalıştırın.

## Diğer araçlar

| Ne yapmak istiyorsunuz? | Araç |
| --- | --- |
| JUnit veya TAP raporu üretilirken Git’in hangi durumda olduğunu kontrol etmek | [Test Evidence](https://github.com/TosunDebug/test-evidence) |
| İçe aktarmadan önce CSV’de geçersiz değerleri ve yinelenen anahtarları bulmak | [Import Preflight](https://github.com/TosunDebug/import-preflight) |
| Blade formlarında eksik rotaları ve yanlış HTTP yöntemlerini bulmak | [Laravel ContractGuard](https://github.com/TosunDebug/laravel-contractguard) |
| Videonun parlaklığını, ayrıntı düzeyini ve kare sıklığını yerelde ölçmek | [Vision Ready](https://github.com/TosunDebug/vision-ready) · alfa |
| Paralel çalışan ajanlar arasında görevleri koordine etmek | [Agent Continuity](https://github.com/TosunDebug/agent-continuity) |
| Her MCP sunucusundan kaç kopya çalıştığını görmek | [MCP Carpool](https://github.com/TosunDebug/mcp-carpool) · kaynak kod önizlemesi |

**İki dilli kurulum rehberleri** · [Codex](https://github.com/TosunDebug/gpt-6-3-astra-6-2-sol-guide) · [Claude Code](https://github.com/TosunDebug/opus-5-6-sonnet-5-6-guide)

Sorun yaşarsanız ilgili depoda küçük bir örnek, kullandığınız sürümler ve beklediğiniz sonuçla birlikte bir hata kaydı açabilirsiniz. Lütfen özel verileri çıkarın. Çalışmalarımda yapay zekâ desteği kullanıyorum.

[Webboss](https://www.webboss.com.tr) · [SporlaKal](https://www.sporlakal.com) · [Spor Asistan](https://www.sporasistan.com) · Instagram [@webboss](https://www.instagram.com/webboss/) / [@sporlakal_](https://www.instagram.com/sporlakal_/)
