# 5 × P104-100: 40 GB ekran belleğiyle yerel yapay zeka

Merak eden çok olduğu için test edip yazdım. Kartları **tanesi 2000 TL'ye** aldık (5 kart = 10.000 TL, 40 GB).

## Sistem
| Parça | Ne var |
|---|---|
| Ekran kartı | 5 × NVIDIA P104-100 8 GB (Pascal, madencilik kartı) |
| Anakart / işlemci | Gigabyte Z390 UD, i5-9400 |
| RAM | 16 GB DDR4 3000 MHz (tek çubuk, XMP açık) |
| Güç kaynağı | 2000 W |
| Bağlantı | 3 kart doğrudan x4, 2 kart riser ile x1 |
| Soğutma | Yalnızca **6 mini fan** |
| Yazılım | Linux, NVIDIA 580 sürücü, Ollama 0.40.16 |

## Kartı almadan bilmen gerekenler
- **Görüntü çıkışı yok.** Üstünde port olsa da çalışmaz. Ekran için dahili grafik ya da ikinci kart lazım.
- En fazla **PCIe x4**. Kutudan Gen1 gelir; [p104-100-unlock-linux](https://github.com/UT8IFG/p104-100-unlock-linux) ile Gen2 açtık (model yükleme yaklaşık %30 hızlandı, üretim hızı değişmedi).
- Pascal eski nesil: 580 son sürücü serisi.
- Video kodlayıcı (NVENC) kullanılamıyor.
- **Kartlar arası doğrudan kopya bizde sessizce bozuk veri verdi** (2 kartla ölçtük). Model eğiteceksen DataParallel kullanma, veriyi CPU üzerinden taşı.

## Testler nasıl yapıldı
- LLM: Ollama, 300 token üretim, bağlam 4096, flash attention açık, KV önbellek q8.
- Ham hesap: kart başına FP32 4096×4096 matris çarpımı, sonuçlar her turda doğrulandı.
- "Güç" sütunu: **5 kartın toplamı** (boşta duranlar dahil). Duvardan çekilen daha fazladır.

## LLM sonuçları (180 W sınırında)
| Model | Kart | Üretim (token/sn) | İstem okuma (token/sn) | Güç |
|---|---|---|---|---|
| gemma3:4b | 1 | **41,5** | 356 | 222 W |
| gemma3:12b (IQ4_XS) | 1 | 16,9 | 129 | 357 W |
| gemma3:12b | 5 | 19,4 | 253 | 419 W |
| qwen3:14b | 2 (biri x1 riser) | 13,9 | 128 | 392 W |
| qwen3:14b | 2 (ikisi x4) | 14,4 | 124 | 398 W |
| qwen3:14b | 5 | 18,7 | 303 | 447 W |
| qwen3:32b (20 GB) | 5 | **8,6** | 134 | 398 W |
| 5 kartta 5 ayrı gemma3:4b | 5 | **toplam 148,6** | - | 573 W |

İlk yükleme süresi: 12-16 sn, qwen3:32b için 32 sn.

## Güç sınırı: 180 W → 90 W
| Test | 180 W | 90 W | Fark |
|---|---|---|---|
| gemma3:4b tek kart (token/sn) | 41,5 | 33,9 | -%18 |
| qwen3:14b 5 kart | 18,7 | 17,8 | **-%5** |
| qwen3:32b 5 kart | 8,6 | 8,2 | **-%5** |
| 5 paralel gemma3:4b (toplam) | 148,6 | 133,2 | -%10 |
| Ham hesap, 5 kart (TFLOPS) | 27,7 | 18,6 | -%33 |
| Ham hesapta güç | 898 W | 454 W | -%49 |
| Ham hesapta en sıcak kart (60 sn) | 82°C | 57°C | -25°C |

**Sonuç:** Model kartlara bölünüyorsa 90 W neredeyse bedava. Tek kartta çalışan küçük modelde ve ham hesapta kayıp belirgin. Biz şimdilik **110 W** kullanıyoruz (orta yol).

## Sıcaklık ve dayanıklılık (180 W)
5 kart birlikte 4 dakika tam yük: **894 W**, işlemci 75°C, hesap ve bellek hatası **0**.

| Kart | 1 | 2 (riser) | 3 (riser) | 4 | 5 |
|---|---|---|---|---|---|
| Tepe sıcaklık | 81°C | 83°C | 72°C | 66°C | 67°C |

83°C kartın yavaşlamaya başladığı sınır (93°C'de sert yavaşlar, 96°C'de kapanır). Her kartta 7 GB bellek desen testi de temiz geçti.

## Başımıza gelenler
- **Yaktığımız kart:** görüntü birimini açmaya çalışırken kartın biosunu bozduk. Kart yük altında çöktü (Xid 62), sonra bir daha başlamadı bayya denemeler yapıldı ama tekrar eklenemedi.
- 5. kart bir ara hiç görünmedi. Işığı yanıyordu. Riser'sız x16 yuvaya takınca sorunsuz çıktı ve yerler değişince 5'i birden tanındı.
- Riser'lardan biri yük altında sürekli "düzeltilebilir PCIe hatası" veriyor. Sonuç bozulmadı ama kablo kalitesi önemli.
- Riser'lı x1 bağlantı LLM'de beklediğimiz kadar zarar vermedi (yaklaşık %3).

## Kişisel görüşüm
- **Yerel LLM için fiyatına göre çok iyi.** 40 GB belleği bu paraya başka yolla bulmak zor.
- Ama belleği toplamak hızı toplamak değil: modeli 5 karta bölünce daha büyük model çalışır, **5 kat hızlanmaz**. 32B model saniyede 8-9 token; sohbet için yeter, ağır iş için yavaş.
- En verimli kullanım, her karta ayrı küçük model verip işleri paralel dağıtmak (çeviri, toplu metin işleme gibi).
- Oyun, ekran kartı ya da kolay kurulum arıyorsan **alma**. Linux'la uğraşmayı göze alıyorsan al.
- 6 mini fan kısa işlerde idare ediyor, 180 W'ta uzun süre için sınırda. Güç sınırla ya da daha iyi soğut.

Soru sormak isteyen **bana Telegram'dan yazsın.**
