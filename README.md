# Nöro Atlas

Nöroanatomi ve nörobilim için etkileşimli bir 3D öğrenme uygulaması. Tek bir HTML dosyası; kurulum gerekmez.

An interactive 3D study app for neuroanatomy and neuroscience, in Turkish and English. One HTML file, nothing to install.

## Neler var

- Dönen, parlayan 3D beyin ve omurilik modeli: 13 yapı (4 lob, serebellum, beyin sapı, 6 derin yapı, omurilik)
- 4 beyin arteri (ACA, MCA, PCA, vertebrobaziler) ve tıkanma sendromları
- 5 yol: görme yolu, kortikospinal yol, Papez devresi, arka kolon – medial lemniskus, lateral spinotalamik yol
- Omurilik: ASIA anahtar kasları, spinal refleksler, Brown-Séquard, siringomiyeli, ALS
- 12 kranial sinir: çıkış yeri, görev, lezyon bulguları ve muayene; çıkış yeri modelde vurgulanır
- Klinik tablolar: inme (Bobath / NDT), Parkinson hastalığı, multipl skleroz, spastisite; tanım, bulgular, değerlendirme ölçekleri ve fizyoterapi yaklaşımı
- Her yapı için görevler, nörobilim notu, klinik bağlantı ve fizyoterapi ders notlarından özetler
- Katmanlar: korteks, derin yapılar, yollar, bölge renkleri, kesit (aksiyel / koronal / sagital)
- Sınav modu (modelde bul + çoktan seçmeli) ve Leitner kutulu bilgi kartları (kranial sinir ve klinik tablo soruları dahil)
- Türkçe / İngilizce arayüz

## Çalıştırma

`index.html` dosyasını tarayıcıda aç ya da klasörde bir yerel sunucu başlat:

```bash
python3 -m http.server 5180
```

three.js (r128) CDN'den yüklendiği için internet bağlantısı gerekir.

## Not

Model şematiktir; gerçeğe yakın oranlarla kodla üretilmiştir, gerçek bir MR ya da anatomi verisi değildir. Bilgiler ders özeti düzeyindedir.
