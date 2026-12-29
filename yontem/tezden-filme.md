# Bir tezi iki dakikalık filme çevirmek

*Turning a thesis into a two-minute film*

Bir tez yüzlerce sayfadır ve çoğu zaman tek bir fikrin etrafında döner. Film o fikri bulup bir nesneye taşımakla başlar.

## 1. Tek cümle

Metni baştan sona okuyup iddiasını tek cümleye indiriyorum. Ardından metnin kendi örneklerini, izleyicinin baştan yanlış sanacağı şeyi ve bir görsel nesne adayını çıkarıyorum. Perde'de bu nesne üzüm ve perdeydi, Hakikat Fabrikası'nda bir kuş ve gölgesi, Eros'un Kahkahası'nda bağıran bir geyik.

## 2. Nesne dönüşür

Fikri nesnenin dönüşümüyle anlatıyorum. Film iki dakika boyunca aynı nesneye bakar ve her sahnede onu başka bir ışıkta gösterir. İzleyici fikri bu dönüşümden çıkarır.

## 3. Final bir gerçeği ters çevirir

Son sahne açılıştaki görüntüye döner ve onun anlamını değiştirir. "Kuş hiç var olmadı. Ama hepimiz onu gördük." Soruyla biten finaller denendi; dönüşle biten final daha güçlü çalıştı.

## 4. Kaynağa sadakat

Senaryonun her cümlesinin yanında metindeki karşılığı sayfa numarasıyla durur. Metinde olmayan bir iddiayı yazara söyletmiyorum.

## 5. Ses

Önce kendi sesim. O yoksa İngilizce dış ses ve ekranda Türkçe yazı. O da olmazsa müzik ve ses efekti. Dış ses videoya girmeden önce ayrı bir dosya olarak dinlenir.

## 6. Görüntü

Yakın plan el ve parmak modellemesi kolayca bozuluyor. İnsan gerektiğinde siluet, gölge, kumaş altında figür ya da uzak plan kullanıyorum. Her sahnede tek bir kamera hareketi var ve en büyük andan önce bir sessizlik bırakıyorum.

## 7. Açık araçlar

Bütün akış ücretsiz ve açık kaynak araçlarla kurulabilir:

- Görüntü: Blender (Cycles, Python `bpy`), numpy, OpenCV
- İngilizce ses: Kokoro (`kokoro-onnx`)
- Müzik: VSCO 2 Community Edition (CC0)
- Konuşma kontrolü: `sherpa-onnx` ile Whisper
- Ses düzeyi: konuşma -14 LUFS, tepe -1 dBTP; müzik ve efekt konuşmanın 15-20 dB altında

Yararlanılan açık depolar (MIT):
[AustinZ21/cinematic-skills](https://github.com/AustinZ21/cinematic-skills) ·
[qualixar/brief2mp4](https://github.com/qualixar/brief2mp4) ·
[arg039/documentary-video-studio](https://github.com/arg039/documentary-video-studio) ·
[Moh4696/cinematic-skill](https://github.com/Moh4696/cinematic-skill)

---

**In English, briefly:** reduce the text to one sentence, find one visual object, let that object transform over two minutes, and end by returning to the opening image with its meaning reversed. Keep every line of the script tied to a page in the source. Prefer your own voice, then English narration with Turkish on-screen text, then music and sound alone. Avoid close-ups of hands; use silhouettes, shadows and long shots.
