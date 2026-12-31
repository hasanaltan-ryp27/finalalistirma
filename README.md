# YZP105 · Akıllı Kampüs Rehberi

Bu bireysel çalışma, kampüste ziyaretçiye yol gösteren bir asistanın hangi durumlarda rota önerebileceğini ve ne zaman ek bilgi istemesi gerektiğini inceler.

| Senaryo | Seçim |
|---|---|
| Öğrenci grubu | Tek |
| Başlangıç ve hedef | Giriş (G) → Laboratuvar (L) |
| Kapalı bağlantı | Asansör ↔ Laboratuvar (A–L) |
| Kullanılan üretken yapay zekâ | ChatGPT (tarayıcıda üç ayrı sohbet) |

## Laboratuvara hangi yoldan gidilir?

![Tüm yollar açıkken G → A → L, A–L kapalıyken G → D → K → L](gorseller/rotalar.svg)

Kalın çizgiler en kısa yolu, kırmızı kesikli çizgi kapalı geçidi gösterir. Her bağlantı, çizimdeki uzunluğundan bağımsız olarak bir adımdır.

Girişten (G) Asansöre (A) giden ziyaretçi normalde doğrudan Laboratuvara (L) geçebilir. Geçit kapandığında ilk durak Danışma (D), ikinci durak Kütüphane (K) olur.

## Sonuçlar

A–L kapandığında en kısa yol 2 adımdan 3 adıma çıkar. Tabela modelinin doğruluğu ve Laboratuvar tahminlerinin kesinliği %50'dir. %80 güven eşiği, Laboratuvarın Kütüphane olarak tanındığı bir hatayı otomatik kabul eder.

## Dosyalar

1. [Rotalar ve karar kuralları](rota_ve_kurallar.md) — En kısa yolun kontrolü, BFS ve DFS karşılaştırması, iki IF–THEN kuralı.
2. [Model analizi](model_analizi.md) — Altı tahmin, hesaplamalar ve insan kontrolü.
3. [Prompt deneyleri](prompt_deneyleri.md) — Üç prompt, yedi test yanıtı ve karşılaştırma.
4. [Bireysel değerlendirme](bireysel_degerlendirme.md) — Tasarım kararları, deneydeki hatalar ve veri koruma.
5. [Ham yanıtlar](kanitlar/) — Her sohbetin değiştirilmeden kaydedilen düz metin çıktısı.

Kampüs bağlantıları ve tabela sonuçları ödevde verilen verilerdir. Yeni model eğitilmemiştir. ChatGPT çıktıları ve bunlara ilişkin değerlendirmeler ayrı bölümlerde sunulmuştur. Metinlerin hazırlanmasında yapay zekâ desteği kullanılmıştır.
