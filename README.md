# Monitör Testi

Tarayıcıda çalışan, dış bağımlılığı olmayan tek dosyalık adım adım monitör kontrol aracı.

**Canlı test:** https://mcemdemirkol.github.io/monitor-testi/

## Kapsanan Kontroller

1. **Siyah ekran:** Parlak nokta (stuck pixel) kontrolü
2. **Beyaz ekran:** Ölü piksel kontrolü
3. **Kırmızı, Yeşil, Mavi:** Alt piksel kontrolleri
4. **Gri ekran:** Renk ve parlaklık düzgünlüğü
5. **Işık sızması:** Karanlık ortamda sızma ve IPS parlaması ayrımı
6. **Renk geçişi:** Siyahtan beyaza gradyan ve bantlanma (banding) kontrolü
7. **Akıcılık ve hız:** Hareketli şeritler ve `requestAnimationFrame` tabanlı yaklaşık yenileme hızı (Hz) ölçümü
8. **Hoparlör:** Web Audio API ile sol/sağ kanal ses testi
9. **Fiziksel kontrol:** Kasa, ayak, tuşlar ve kablo bağlantısı kontrol listesi

## Kullanım

- Doğrudan [canlı sayfayı](https://mcemdemirkol.github.io/monitor-testi/) açın veya `index.html` dosyasını indirip tarayıcıda çalıştırın.
- **Başla** düğmesi tam ekran moduna geçer.
- Test sırasında boş bir alana tıklayarak veya `Boşluk (Space)` tuşuna basarak bilgi kartını ve fare imlecini gizleyip geri getirebilirsiniz.
- Her adımda **Temiz**, **Sorun var** veya **Atla** seçeneğini işaretleyin; sonunda özet rapor görüntülenir.
